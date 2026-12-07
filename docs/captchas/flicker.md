# Flicker CAPTCHA (Temporal Noise)

A **flicker CAPTCHA** hides a short numeric code inside an image that is nothing but random black-and-white noise. Any **single frame** is pure static — there is no shape for OCR to grab. The code only appears **over time**: the pixels that belong to the digits are lit more often than the background, so the human eye, which naturally integrates what it sees over a fraction of a second, "sees" the digits shimmering out of the noise.

This design is popular in **browser games and MMOs** as an in-game anti-bot ("security check") window, because it is cheap to render on a canvas, trivially defeats screenshot-based OCR, and still reads well for a human.

> **Key idea:** the information is not in any one frame — it is in the **statistics across frames**. Average enough frames and the digits come out on their own. After that, it is just an ordinary text CAPTCHA.

---

## 📸 What it looks like

The example below was captured from a game's "security check" dialog (Turkish UI: *"Güvenlik kontrolü — Titreşen resimde beliren 4 rakamı yaz"*, i.e. *"Type the 4 digits that appear in the flickering image"*). It gives **3 attempts** and a **~120 s timer**.

<img src="../../assets/images/captchas/flicker-captcha-noise.gif" alt="Animated flicker CAPTCHA: a box of rapidly changing black and cream pixel noise with no visible digits in any single frame." height="137">

What you see in the dialog:

- **A rectangle of coarse black / cream pixel noise** that changes every frame (≈30 fps).
- **A prompt** telling you to type the digits that "appear" in the flickering image.
- **A 4-digit input**, a confirm button, a remaining-attempts counter and a countdown.

No single frame contains the answer:

| Single frame | ~8 frames averaged | Whole clip averaged (≈5 s) |
|:---:|:---:|:---:|
| pure noise | digits start to emerge | `3198` clearly visible |

<img src="../../assets/images/captchas/flicker-captcha-averaging.png" alt="Three panels: a single noisy frame, a short-window average where the digits 3198 begin to appear, and a long average where 3198 is clearly visible." height="137">

---

## 🕵️ How it works

Each frame, every cell of the grid is drawn white or black at random — but with **two different probabilities**:

| Cell type | Probability of being lit | What one frame shows | Average over many frames |
|-----------|--------------------------|----------------------|--------------------------|
| Background | `p_bg` (e.g. ~40–50 %) | random | flat mid-grey |
| Digit stroke | `p_digit` (higher, e.g. ~65–80 %) | random | **brighter** grey |

In any single frame the two kinds of cells are indistinguishable. Over *N* frames, the per-pixel mean converges to `p_bg` or `p_digit`, and the noise around it shrinks roughly as `1 / √N`. That is exactly what **temporal averaging** exploits — and what your visual system does for free.

Some implementations invert the trick (digits are *dimmer*, or digit pixels stay **static** while the background flickers). The same family of methods handles all of them: look at the **mean**, and if that is flat, look at the **per-pixel variance** or the **number of value changes** over time.

### Why it is hard for naïve bots

- **Screenshot + OCR fails.** One capture is pure noise.
- **No DOM text, no image URL to download.** The challenge is usually drawn directly on a `<canvas>` (or inside a game client), so there is nothing to scrape.
- **Short timer and few attempts.** You need a pipeline that works on the first or second try.

### Why it is weak against a real solver

- **The digits are a fixed, high-contrast pixel font.** Once averaged, they are as easy as a 2005-era text CAPTCHA.
- **There is no distortion, rotation or overlapping** — just noise, and noise averages away.
- **The answer is short and numeric** (4 digits), so even a weak OCR can be constrained to `0–9` and length 4.

---

## 🧠 Solving strategy

```
[ Record the CAPTCHA area ]     screen capture / canvas frames / video, 1–5 s
            │
            ▼
[ Crop to the noise box ]       fixed (x1, y1, x2, y2) on the frame
            │
            ▼
[ Temporal average ]            mean of all frames (float accumulator)
            │                   → digits appear as brighter regions
            ▼
[ Pre-process ]                 grayscale → upscale ×3 → median blur → Otsu threshold
            │
            ▼
[ Clean up ]                    drop small connected components (leftover noise), crop to content
            │
            ▼
[ OCR ]                         ddddocr / Tesseract (digits only), both polarities
            │
            ▼
[ Vote & validate ]             keep results with exactly 4 digits, majority vote
```

### 1. Collect frames

Anything that gives you a sequence of frames works:

- **Screen recording** of the dialog (the example uses a 1920×1080, 30 fps `mp4`, ~5 s).
- **Repeated screenshots** with Playwright / Selenium / `mss` — 30–100 captures are usually enough.
- **Canvas readback** if the challenge is a web page: call `canvas.toDataURL()` or `getImageData()` in a loop.

More frames = cleaner result. A few seconds of footage is plenty.

### 2. Average the frames

Accumulate frames as `float64` and divide by the count. Do **not** average `uint8` arrays directly (they overflow).

### 3. Pre-process for OCR

| Step | Why |
|------|-----|
| Grayscale | Colour carries no information here |
| Upscale ×3 (`INTER_CUBIC`) | OCR models prefer larger glyphs; smooths blocky pixels |
| Median blur 3×3 | Removes leftover salt-and-pepper speckle |
| Otsu threshold | Picks the split between "background grey" and "digit grey" automatically |
| Remove small blobs | Connected components with tiny area are residual noise, not strokes |
| Crop to bounding box + resize to ~64 px height | Normalises input size for the OCR model |

### 4. Recognise and vote

OCR engines disagree about polarity, so run **both** white-on-black and black-on-white, ideally with more than one model, keep only answers that contain **exactly 4 digits**, and take the **majority vote**. Pad the image with a border before OCR — glyphs touching the edge are a common source of misreads.

---

## 💻 Reference implementation (Python)

Requirements: `pip install opencv-python numpy ddddocr`

```python
#!/usr/bin/env python3
"""Solve a flicker (temporal-noise) digit CAPTCHA from a screen recording."""
import sys
from collections import Counter

import cv2
import numpy as np
import ddddocr

VIDEO = "capca.mp4"
CROP = (779, 537, 1143, 674)   # CAPTCHA box on a 1920x1080 frame: x1, y1, x2, y2
STEP = 0.01                    # seconds between sampled frames (0.01 → every frame at 30 fps)
UPSCALE = 3
MIN_BLOB_AREA = 800            # smaller white blobs are treated as noise
OCR_HEIGHT = 64


def average_frames(path):
    cap = cv2.VideoCapture(path)
    if not cap.isOpened():
        sys.exit(f"Could not open video: {path}")
    fps = cap.get(cv2.CAP_PROP_FPS) or 25.0
    step = max(1, round(STEP * fps))
    x1, y1, x2, y2 = CROP

    acc, used, idx = None, 0, 0
    while True:
        ok, frame = cap.read()
        if not ok:
            break
        if idx % step == 0:
            roi = frame[y1:y2, x1:x2].astype(np.float64)
            acc = roi if acc is None else acc + roi
            used += 1
        idx += 1
    cap.release()
    if not used:
        sys.exit("No frames used. Check CROP / STEP.")
    return (acc / used).astype(np.uint8)


def preprocess(img):
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    gray = cv2.resize(gray, None, fx=UPSCALE, fy=UPSCALE, interpolation=cv2.INTER_CUBIC)
    gray = cv2.medianBlur(gray, 3)
    _, binary = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)

    n, labels, stats, _ = cv2.connectedComponentsWithStats(binary, connectivity=8)
    clean = np.zeros_like(binary)
    for i in range(1, n):
        if stats[i, cv2.CC_STAT_AREA] > MIN_BLOB_AREA:
            clean[labels == i] = 255

    ys, xs = np.where(clean > 0)
    if not len(ys):
        sys.exit("Nothing left after cleaning. Lower MIN_BLOB_AREA.")
    clean = clean[ys.min():ys.max() + 1, xs.min():xs.max() + 1]
    w = int(clean.shape[1] * OCR_HEIGHT / clean.shape[0])
    return cv2.resize(clean, (w, OCR_HEIGHT), interpolation=cv2.INTER_AREA)


def recognize(small):
    ocrs = [ddddocr.DdddOcr(old=old, show_ad=False) for old in (False, True)]
    votes = Counter()
    for im in (small, 255 - small):              # both polarities
        im = cv2.copyMakeBorder(im, 10, 10, 20, 20, cv2.BORDER_CONSTANT, value=int(im[0, 0]))
        png = cv2.imencode(".png", im)[1].tobytes()
        for ocr in ocrs:
            digits = "".join(c for c in ocr.classification(png) if c.isdigit())
            if len(digits) == 4:
                votes[digits] += 1
    return votes.most_common(1)[0][0] if votes else None


if __name__ == "__main__":
    code = recognize(preprocess(average_frames(VIDEO)))
    print(f"Code: {code}" if code else "Not recognized")
```

On the sample recording (5.4 s at 30 fps) this averages ~163 frames and the averaged image reads **`3198`**.

### Live capture instead of a video file

For a live page, replace `average_frames()` with a loop that grabs the box directly:

```python
import mss

def average_live(box, n=80):
    x1, y1, x2, y2 = box
    acc = None
    with mss.mss() as sct:
        for _ in range(n):
            shot = np.asarray(sct.grab({"left": x1, "top": y1,
                                        "width": x2 - x1, "height": y2 - y1}))[:, :, :3]
            acc = shot.astype(np.float64) if acc is None else acc + shot
    return (acc / n).astype(np.uint8)
```

For a `<canvas>` challenge in Playwright, collect frames with `page.evaluate("c => c.toDataURL()", canvas_handle)` and decode them the same way.

---

## 🛠️ Tuning & troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Averaged image is still noisy | Too few frames | Record longer or sample every frame (`STEP` ≤ 1/fps) |
| Averaged image is flat grey, no digits | Digits are encoded in *stability*, not brightness | Use per-pixel **standard deviation** (`np.std` over frames) or count of value flips instead of the mean |
| Digits smeared / doubled | The dialog moved, or the crop includes the border | Fix the crop; align frames (e.g. `cv2.phaseCorrelate`) before averaging |
| "Nothing left after cleaning" | `MIN_BLOB_AREA` too large for this resolution | Lower it (it scales with `UPSCALE²`) |
| A digit disappears | Stroke broken into small blobs that got removed | Lower `MIN_BLOB_AREA` or apply `cv2.morphologyEx(..., MORPH_CLOSE)` before filtering |
| OCR returns letters (`O`, `l`, `B`) | General-purpose charset | Map look-alikes (`O→0`, `l/I→1`, `B→8`, `S→5`) or use Tesseract with `tessedit_char_whitelist=0123456789` |
| Results disagree between runs | Borderline glyphs | Add more OCR variants (Tesseract `--psm 7`, EasyOCR) and keep the majority vote |
| Different resolution / UI scale | Hard-coded `CROP` | Locate the dialog by template matching on its title bar, then crop relative to it |

### Going further: template matching instead of OCR

Because the font is a **fixed pixel font**, you can skip OCR entirely: binarise the averaged image, split it into 4 equal columns (or by connected components), and compare each against 10 stored digit templates with `cv2.matchTemplate`. Building the templates once from a few solved samples gives near-100 % accuracy and runs in milliseconds.

---

## 🛡️ For developers: making it stronger

If you deploy this kind of challenge, know that plain temporal averaging breaks it. Things that actually raise the bar:

- **Move or jitter the digits** between frames so a fixed-pixel average blurs them out (humans track motion; naive averaging does not).
- **Vary the digit/background probabilities over time**, or switch polarity mid-stream.
- **Use a variable-width, distorted font** rather than a block pixel font, so averaged glyphs still need a robust OCR.
- **Pair it with behavioural signals** (input timing, focus, mouse movement) — the image alone will never stop a determined bot.
- **Rate-limit and rotate** challenges server-side; never accept the same code twice.

---

## 📂 Tools & references

| Topic | Source |
|-------|--------|
| Fast CAPTCHA OCR used above | [sml2h3/ddddocr](https://github.com/sml2h3/ddddocr) |
| Image processing (averaging, Otsu, connected components) | [OpenCV docs](https://docs.opencv.org/) |
| Classic OCR with digit whitelist | [tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract) |
| Fast cross-platform screen capture | [BoboTiG/python-mss](https://github.com/BoboTiG/python-mss) |
| Why averaging works (signal averaging, √N noise reduction) | [Wikipedia — Signal averaging](https://en.wikipedia.org/wiki/Signal_averaging) |
| Related: plain distorted-text CAPTCHAs | [Text-based CAPTCHA](normal.md) |

---

## ⚠️ Notes & operational recommendations

- **Only automate where you are allowed to.** In online games, solving anti-bot checks automatically usually violates the Terms of Service and can get the account banned. Use this for research, accessibility, or your own systems.
- **Keep the pipeline local.** Everything here runs offline in well under a second once the frames are captured — no third-party solving service is needed.
- **Validate before submitting.** With only 3 attempts, submit only when the vote is unanimous or clearly in the majority; otherwise capture more frames and retry.
