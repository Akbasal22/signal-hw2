# PRD: BLG354E Signals & Systems — Homework 2
**Target executor:** Claude Code  
**Deadline:** 15 May 2026  
**Deliverables:** `hw2.ipynb` (Jupyter Notebook) + `hw2_report.pdf`

---

## Role Split — What Claude Code Does vs. What the Student Does

| Responsibility | Owner |
|---|---|
| Function signatures, docstrings, `raise NotImplementedError` stubs | **Claude Code** |
| All plotting cells (matplotlib) | **Claude Code** |
| Main orchestration script (calling functions in correct order) | **Claude Code** |
| All parameter initialisation and file loading boilerplate | **Claude Code** |
| Discussion / markdown explanation cells | **Claude Code** |
| **Actual function bodies** (signal processing logic) | **Student** |

Claude Code must **never fill in the body of a student function**. Every student function must end with `raise NotImplementedError("Student TODO")` until the student implements it. Claude Code may only write code inside functions it owns (plotting helpers, `main`, loaders).

---

## Required Input Files

Place all of the following in the working directory before running:

| File | Used in |
|---|---|
| `mixed_jammed_q1.wav` | Question 1 |
| `room_ir.wav` | Question 2 |
| `mystery_sequence_q3.wav` | Question 3 |
| `sine.wav` | Question 3 |
| `square.wav` | Question 3 |
| `triangle.wav` | Question 3 |

---

## Tech Stack

```
python >= 3.10
numpy
scipy          # scipy.io.wavfile, scipy.signal
matplotlib
jupyterlab
soundfile      # fallback wav reader
```

Install with:
```bash
pip install numpy scipy matplotlib jupyterlab soundfile
```

---

## Notebook Structure

Generate `hw2.ipynb` with cells in this exact order:

1. **Imports & configuration cell** (Claude Code writes fully)
2. **File loading cell** (Claude Code writes fully)
3. **Parameter initialisation cell** (Claude Code writes fully)
4. For each question: markdown header → student function stubs → plotting cell → main call cell

---

## Cell 1 — Imports & Configuration (Claude Code writes)

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.io import wavfile
from scipy import signal as sig
import os, warnings
warnings.filterwarnings('ignore')
%matplotlib inline
plt.rcParams['figure.dpi'] = 120
```

---

## Cell 2 — File Loading (Claude Code writes)

Claude Code writes a helper that loads a WAV, converts to mono float32 normalised to [-1, 1], and returns `(sample_rate, data)`:

```python
def load_wav(path: str) -> tuple[int, np.ndarray]:
    """Load a WAV file and return (fs, normalised float32 mono array)."""
    # Claude Code implements this fully — it is infrastructure, not homework
```

Then load all files:
```python
fs_q1, signal_jammed   = load_wav("mixed_jammed_q1.wav")
fs_ir, room_ir          = load_wav("room_ir.wav")
fs_q3, mystery          = load_wav("mystery_sequence_q3.wav")
fs_sine,  proto_sine    = load_wav("sine.wav")
fs_sq,    proto_square  = load_wav("square.wav")
fs_tri,   proto_tri     = load_wav("triangle.wav")
```

---

## Cell 3 — Parameter Initialisation (Claude Code writes)

```python
# ── Question 1 parameters ──────────────────────────────────────
VOICE_BAND       = (100, 250)     # Hz
INSTRUMENT_BAND  = (600, 900)     # Hz
FILTER_ORDER     = 5
NOTCH_Q          = 30

# ── Question 3 parameters ──────────────────────────────────────
WINDOW_SIZE  = 1024   # samples
HOP_SIZE     = 512    # samples
N_HARMONICS  = 8      # harmonics to compare per prototype
```

---

## Question 1 — Student Function Stubs

Claude Code must generate the following stubs **exactly** (signature, docstring, `raise NotImplementedError`). No implementation.

### Stub 1 — `find_jamming_frequency`
```python
def find_jamming_frequency(signal: np.ndarray, fs: int, above_hz: float = 900.0) -> float:
    """
    Compute the single-sided magnitude spectrum of `signal` and return the
    frequency (in Hz) of the highest-magnitude bin that lies above `above_hz`.

    Parameters
    ----------
    signal   : float32 array, time-domain audio
    fs       : sample rate in Hz
    above_hz : only consider bins strictly above this frequency

    Returns
    -------
    float : jamming frequency in Hz
    """
    raise NotImplementedError("Student TODO")
```

### Stub 2 — `apply_notch_filter`
```python
def apply_notch_filter(signal: np.ndarray, fs: int, f0: float, Q: float = 30.0) -> np.ndarray:
    """
    Design an IIR notch filter centred at f0 Hz with quality factor Q,
    then apply it to `signal` using zero-phase filtering.

    Parameters
    ----------
    signal : float32 array
    fs     : sample rate in Hz
    f0     : centre frequency to notch out (Hz)
    Q      : quality factor (sharpness); higher = narrower notch

    Returns
    -------
    np.ndarray : filtered signal, same length as input
    """
    raise NotImplementedError("Student TODO")
```

### Stub 3 — `bandpass_filter`
```python
def bandpass_filter(signal: np.ndarray, fs: int,
                    low_hz: float, high_hz: float,
                    order: int = 5) -> np.ndarray:
    """
    Design a Butterworth bandpass filter and apply it to `signal`
    using zero-phase filtering.

    Parameters
    ----------
    signal  : float32 array
    fs      : sample rate in Hz
    low_hz  : lower cutoff frequency (Hz)
    high_hz : upper cutoff frequency (Hz)
    order   : filter order

    Returns
    -------
    np.ndarray : bandpass-filtered signal, same length as input
    """
    raise NotImplementedError("Student TODO")
```

### Stub 4 — `compute_snr_db`
```python
def compute_snr_db(signal: np.ndarray, fs: int,
                   signal_band: tuple[float, float]) -> float:
    """
    Compute the Signal-to-Noise Ratio (dB) of `signal` where the
    'signal' power is defined as the mean power of frequency bins
    inside `signal_band`, and 'noise' is everything outside it.

    SNR = 10 * log10(signal_power / noise_power)

    Parameters
    ----------
    signal      : float32 array
    fs          : sample rate in Hz
    signal_band : (low_hz, high_hz) defining the band of interest

    Returns
    -------
    float : SNR in dB
    """
    raise NotImplementedError("Student TODO")
```

### Stub 5 — `compute_magnitude_spectrum`
```python
def compute_magnitude_spectrum(signal: np.ndarray, fs: int) -> tuple[np.ndarray, np.ndarray]:
    """
    Compute the single-sided magnitude spectrum of `signal`.

    Parameters
    ----------
    signal : float32 array
    fs     : sample rate in Hz

    Returns
    -------
    freqs : np.ndarray of frequency values in Hz (length N//2 + 1)
    mags  : np.ndarray of corresponding magnitude values
    """
    raise NotImplementedError("Student TODO")
```

---

## Question 1 — Plotting Cell (Claude Code writes fully)

After the stubs, Claude Code writes a complete plotting cell that:
- Calls `compute_magnitude_spectrum` on the 4 signals (jammed, clean, voice, instrument).
- Produces a figure with 4 vertically stacked subplots, shared x-axis, x limited to 0–5000 Hz.
- Draws a vertical red dashed line at `jam_freq` on subplots 1 and 2, labelled "Jamming tone".
- Each subplot has a descriptive title, x-label "Frequency (Hz)", y-label "Magnitude".
- `plt.tight_layout()` at the end.

---

## Question 1 — Main Orchestration Cell (Claude Code writes fully)

```python
# ── Q1 Main ───────────────────────────────────────────────────
jam_freq     = find_jamming_frequency(signal_jammed, fs_q1)
print(f"Jamming tone detected at: {jam_freq:.1f} Hz")

signal_clean = apply_notch_filter(signal_jammed, fs_q1, jam_freq, NOTCH_Q)

voice_signal      = bandpass_filter(signal_clean, fs_q1, *VOICE_BAND,      FILTER_ORDER)
instrument_signal = bandpass_filter(signal_clean, fs_q1, *INSTRUMENT_BAND, FILTER_ORDER)

# Save outputs
def save_wav(path, fs, data):
    normed = data / np.max(np.abs(data) + 1e-9)
    wavfile.write(path, fs, (normed * 32767).astype(np.int16))

save_wav("voice_isolated.wav",      fs_q1, voice_signal)
save_wav("instrument_isolated.wav", fs_q1, instrument_signal)

snr_before = compute_snr_db(signal_jammed, fs_q1, VOICE_BAND)
snr_after  = compute_snr_db(signal_clean,  fs_q1, VOICE_BAND)
print(f"SNR before: {snr_before:.2f} dB")
print(f"SNR after:  {snr_after:.2f} dB")
print(f"Improvement: {snr_after - snr_before:.2f} dB")
```

---

## Question 2 — Student Function Stubs

### Stub 6 — `linear_convolve`
```python
def linear_convolve(x: np.ndarray, h: np.ndarray) -> np.ndarray:
    """
    Perform linear (non-circular) convolution of signal x with impulse
    response h. Output length will be len(x) + len(h) - 1.

    Hint: use scipy.signal.fftconvolve with mode='full'.

    Parameters
    ----------
    x : input signal (float32 array)
    h : impulse response (float32 array)

    Returns
    -------
    np.ndarray : convolved signal, normalised to [-1, 1]
    """
    raise NotImplementedError("Student TODO")
```

### Stub 7 — `mix_signals`
```python
def mix_signals(a: np.ndarray, b: np.ndarray) -> np.ndarray:
    """
    Overlay two signals by zero-padding the shorter one to match the
    longer, then summing them. Normalise the result to [-1, 1].

    Parameters
    ----------
    a, b : float32 arrays (may have different lengths)

    Returns
    -------
    np.ndarray : mixed signal at the length of the longer input
    """
    raise NotImplementedError("Student TODO")
```

---

## Question 2 — Plotting Cell (Claude Code writes fully)

- Overlay `compute_magnitude_spectrum` results for original voice vs. reverberant voice on one figure.
- x-axis limited to 0–2000 Hz.
- Two lines with distinct colours, legend ("Original Voice", "Reverberant Voice").
- Title: "Voice: Original vs Reverberant — Magnitude Spectrum"
- x-label "Frequency (Hz)", y-label "Magnitude".

---

## Question 2 — Main Orchestration Cell (Claude Code writes fully)

```python
# ── Q2 Main ───────────────────────────────────────────────────
# Resample IR to voice sample rate if needed
if fs_ir != fs_q1:
    n_target = int(len(room_ir) * fs_q1 / fs_ir)
    room_ir_resampled = sig.resample(room_ir, n_target)
else:
    room_ir_resampled = room_ir

voice_reverberant = linear_convolve(voice_signal, room_ir_resampled)
save_wav("voice_reverberant.wav", fs_q1, voice_reverberant)

hybrid = mix_signals(voice_reverberant, instrument_signal)
save_wav("hybrid_signal.wav", fs_q1, hybrid)
```

---

## Question 2 — Discussion Markdown Cell (Claude Code writes)

Claude Code writes a 150-word markdown cell explaining:
- Periodic nulls in the reverberant spectrum as comb filtering artefacts.
- Their relationship to time-domain echoes in the impulse response.
- Reference `|H(f)| = |1 + a·e^{-j2πfτ}|` where τ is the echo delay.

---

## Question 3 — Student Function Stubs

### Stub 8 — `compute_stft`
```python
def compute_stft(signal: np.ndarray, fs: int,
                 window_size: int = 1024,
                 hop_size: int = 512) -> tuple[np.ndarray, np.ndarray, np.ndarray]:
    """
    Compute the Short-Time Fourier Transform using a sliding Hanning window.
    Do NOT use scipy.signal.spectrogram — implement the sliding window loop manually.
    Use np.fft.rfft inside the loop.

    Parameters
    ----------
    signal      : float32 array
    fs          : sample rate in Hz
    window_size : number of samples per frame
    hop_size    : number of samples to advance between frames

    Returns
    -------
    freqs  : np.ndarray of shape (window_size//2 + 1,)  — frequency axis in Hz
    times  : np.ndarray of shape (n_frames,)             — time axis in seconds
    S      : np.ndarray of shape (window_size//2 + 1, n_frames) — magnitude matrix
    """
    raise NotImplementedError("Student TODO")
```

### Stub 9 — `find_transitions`
```python
def find_transitions(S: np.ndarray, times: np.ndarray, n: int = 2) -> list[float]:
    """
    Given the STFT magnitude matrix S, detect the `n` most prominent
    transition timestamps (in seconds) where the spectral content changes.

    Suggested approach:
      1. Compute the spectral centroid for each time frame.
      2. Take the absolute gradient of the centroid over time.
      3. Return the times corresponding to the `n` largest gradient peaks.

    Parameters
    ----------
    S     : magnitude matrix, shape (freq_bins, n_frames)
    times : time axis in seconds, shape (n_frames,)
    n     : number of transitions to find

    Returns
    -------
    list[float] : sorted list of `n` transition times in seconds
    """
    raise NotImplementedError("Student TODO")
```

### Stub 10 — `extract_harmonic_fingerprint`
```python
def extract_harmonic_fingerprint(signal: np.ndarray, fs: int,
                                  n_harmonics: int = 8) -> np.ndarray:
    """
    Compute the FFT of `signal`, detect the fundamental frequency (peak
    below 2000 Hz), then extract the magnitudes at the first `n_harmonics`
    integer multiples of that fundamental. Normalise so the vector sums to 1.

    Parameters
    ----------
    signal     : float32 array
    fs         : sample rate in Hz
    n_harmonics: how many harmonics to include (starting from fundamental)

    Returns
    -------
    np.ndarray : normalised harmonic magnitude vector of length n_harmonics
    """
    raise NotImplementedError("Student TODO")
```

### Stub 11 — `classify_segments`
```python
def classify_segments(mystery: np.ndarray, fs: int,
                       transitions: list[float],
                       prototypes: dict[str, np.ndarray],
                       n_harmonics: int = 8) -> list[str]:
    """
    Split `mystery` into segments using `transitions`, compute the harmonic
    fingerprint of each segment, and match it to the closest prototype by
    L2 distance between fingerprint vectors.

    Parameters
    ----------
    mystery     : the full mystery signal (float32 array)
    fs          : sample rate in Hz
    transitions : list of transition times in seconds (length n_segments - 1)
    prototypes  : dict mapping name → float32 array, e.g.
                  {"Sine": proto_sine, "Square": proto_square, "Triangle": proto_tri}
    n_harmonics : passed through to extract_harmonic_fingerprint

    Returns
    -------
    list[str] : predicted waveform name for each segment, in order
    """
    raise NotImplementedError("Student TODO")
```

---

## Question 3 — Plotting Cells (Claude Code writes fully)

**Plot A — Global DFT:**
- Call `compute_magnitude_spectrum` on `mystery`.
- Single plot, x limited to 0–5000 Hz.
- Title: "Global DFT of mystery_sequence_q3.wav (misleading — no time info)"

**Plot B — Spectrogram:**
- Call `compute_stft` on `mystery`.
- Display with `plt.pcolormesh(times, freqs, 20*np.log10(S + 1e-6))`.
- Colourbar labelled "dB". x-label "Time (s)", y-label "Frequency (Hz)".
- Draw vertical dashed white lines at each detected transition time.
- Title: "Spectrogram of mystery_sequence_q3.wav"

---

## Question 3 — Main Orchestration Cell (Claude Code writes fully)

```python
# ── Q3 Main ───────────────────────────────────────────────────
freqs_stft, times_stft, S = compute_stft(mystery, fs_q3, WINDOW_SIZE, HOP_SIZE)

transitions = find_transitions(S, times_stft, n=2)
for i, t in enumerate(transitions, 1):
    print(f"Transition {i}: {t:.2f} s")

prototypes = {"Sine": proto_sine, "Square": proto_square, "Triangle": proto_tri}
labels = classify_segments(mystery, fs_q3, transitions, prototypes, N_HARMONICS)

# Print results
boundaries = [0.0] + transitions + [len(mystery) / fs_q3]
for i, label in enumerate(labels):
    print(f"Segment {boundaries[i]:.2f}–{boundaries[i+1]:.2f} s  →  {label}")
```

---

## Question 3 — Discussion Markdown Cells (Claude Code writes)

**After global DFT plot:** 2–4 sentences explaining why global DFT loses time information and cannot reveal segment order.

**After classification:** 150-word cell explaining:
- Square wave: odd harmonics decaying as 1/n (Gibbs-related square Fourier series).
- Triangle wave: odd harmonics decaying as 1/n².
- Sine wave: single frequency, no harmonics.
- How these rates appear in the spectrogram (bright vs. dim upper harmonics).

---

## Notebook Cell Order Summary

```
[markdown]  # Question 1
[code]      imports & config                   ← Claude Code
[code]      load_wav + load all files          ← Claude Code
[code]      parameter init                     ← Claude Code
[code]      stub: compute_magnitude_spectrum   ← Student
[code]      stub: find_jamming_frequency       ← Student
[code]      stub: apply_notch_filter           ← Student
[code]      stub: bandpass_filter              ← Student
[code]      stub: compute_snr_db               ← Student
[code]      Q1 main orchestration              ← Claude Code
[code]      Q1 plotting                        ← Claude Code

[markdown]  # Question 2
[code]      stub: linear_convolve              ← Student
[code]      stub: mix_signals                  ← Student
[code]      Q2 main orchestration              ← Claude Code
[code]      Q2 plotting                        ← Claude Code
[markdown]  Q2 discussion                      ← Claude Code

[markdown]  # Question 3
[code]      stub: compute_stft                 ← Student
[code]      stub: find_transitions             ← Student
[code]      stub: extract_harmonic_fingerprint ← Student
[code]      stub: classify_segments            ← Student
[code]      Q3 main orchestration              ← Claude Code
[code]      Q3 plot A (global DFT)             ← Claude Code
[markdown]  global DFT limitation note         ← Claude Code
[code]      Q3 plot B (spectrogram)            ← Claude Code
[markdown]  Q3 harmonic decay discussion       ← Claude Code
```

---

## Code Quality Rules

- Student stub cells must have a prominent comment at the top: `# ── STUDENT IMPLEMENTATION REQUIRED ──`.
- Claude Code–owned cells must have: `# ── Claude Code (do not modify) ──`.
- All plot cells call `plt.tight_layout()` and `plt.show()`.
- `save_wav` normalises to prevent clipping before writing int16.
- The notebook must survive `Kernel → Restart & Run All` **once all stubs are filled in**; it is acceptable for it to raise `NotImplementedError` before that.

---

## Final Deliverables

| File | How to produce |
|---|---|
| `hw2.ipynb` | Completed by student, scaffolded by Claude Code |
| `hw2_report.pdf` | `jupyter nbconvert --to pdf hw2.ipynb` |
| `voice_isolated.wav` | Q1 output |
| `instrument_isolated.wav` | Q1 output |
| `voice_reverberant.wav` | Q2 output |
| `hybrid_signal.wav` | Q2 output |

---

## Claude Code Checklist

- [ ] All 11 student stubs present with correct signatures and `raise NotImplementedError`
- [ ] No student stub body contains actual implementation logic
- [ ] All plotting cells complete and self-contained
- [ ] All orchestration / main cells complete and call functions in correct order
- [ ] Parameter init cell covers all constants used in Q1, Q2, Q3
- [ ] File loading cell covers all 6 WAV files
- [ ] Discussion markdown cells present for Q2 and Q3
- [ ] Cell ownership comments present in every code cell
