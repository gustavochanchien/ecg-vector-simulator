# ECG & Vectorcardiogram Simulator

Interactive, browser-based visualizer for a synthetic 12-lead ECG, single-beat morphology, and vectorcardiogram (VCG).  
Designed for teaching, demos, and intuition-building — **not** for clinical diagnosis. LLM Assisted Build.

---

![Vectorcardiogram](vector.png)

## Live Overview

The page is completely self-contained:

- Pure **HTML + CSS + JavaScript**
- Works offline once loaded

Open `index.html` in any modern browser to start the simulator or visit https://gustavochanchien.github.io/ecg-vector-simulator/

---

## Features

- **12-Lead ECG Panel**
  - Simulated I, II, III, aVR, aVL, aVF, V1–V6
  - All leads derived from a shared synthetic 3D cardiac vector
  - Rolling waveform with subtle noise for realism

- **Single-Beat Morphology Panel**
  - Highlights ECG segments as the cycle progresses:
    - P, PR, QRS, ST, T, TP
  - Morphology adapts to the selected preset (e.g. AFib, LBBB, PVC, etc.)

- **Vectorcardiogram Panel**
  - X–Y projection of the instantaneous cardiac vector
  - Trailing loop with fading history to show trajectory

- **Rhythm & Morphology Presets**
  - Toggled via pill buttons (top-right strip)
  - Includes examples such as:
    - 1° AVB, LBBB, LVH
    - AFib, AFlutter
    - PVC, Bigeminy, VT run
    - Tachy burst
    - ST elevation, STEMI, ischemia, T inversion
    - Long QT, Hyperkalemia-like pattern
    - Noise / artifact
  - Presets are **approximate teaching shapes**, not diagnostic reproductions.

- **Global Controls**
  - **Heart Rate slider (40–160 bpm)**: adjusts cycle timing
  - **Pause**: freezes animation state while keeping display visible
  - **Reset**: clears active preset and returns to baseline sinus-like morphology

- **Visual Design**
  - Automatic light/dark adaptation via `prefers-color-scheme`

---

## How It Works (Technical Summary)

- Uses `requestAnimationFrame` to:
  - Compute a synthetic 3D heart vector over time
  - Project that vector into each lead via predefined coefficients
  - Maintain rolling buffers for ECG waveforms and VCG trail
- Morphologies:
  - Built from combinations of Gaussian components
  - Presets modify timing, amplitude, shape, and noise

---

## Usage Notes

- Intended for:
  - Explaining the vectorcardiogram
  - Anything non-diagnostic, mostly introductory
- If embedding in another app or LMS:
  - You can inline this file in an `<iframe>` or integrate the script and styles directly.

---

## Customization

To tweak behavior or appearance:

- **Colors & theme**: edit the CSS variables in the `:root` block.
- **Scaling**: adjust:
  - `config.ecgScale` for ECG amplitude
  - `config.vcgScale` and `config.vcgTrail` for VCG loop
- **Lead geometry**: update `leadDefs` to experiment with different projection models.
- **Presets**: extend the `modeLabels` map and `switch (mode)` blocks in `computeSignals` / `drawPhaseECG`.

---

## License (MIT)

Copyright (c) 2025 \<TapTiger\>

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
