# Audio_analysis
Takes audio files to display in a spectrogram and calculate SPL data.

Streamed, memory-light analysis of large WAV collections on a laptop: audio is
read in fixed-size blocks, so multi-GB files never load fully into RAM.

## Contents

- `wav_analysis_workflow.ipynb` — Jupyter notebook: list the WAVs in a folder,
  render an interactive overview spectrogram per file, compute A-weighted SPL
  (Leq,A per second, overall Leq,A and Lmax), play back the zoomed span
  (time-cropped and bandpass-filtered to the shown frequency span), and export
  PNGs + `summary.csv`. When `anywidget` is installed, playback runs in a
  fully synced player: the mini SPL overview, the red span band and the red
  position dot are drawn in the browser, driven by the audio element's own
  clock, so the dot follows pause and seeking exactly and the kernel stays
  free while audio plays.
- `audio_analysis.py` — the analysis functions (also usable standalone).

The spectrogram and SPL graphs share the same x-axis with equal widths: the
colour legend sits beside the spectrogram only, and an invisible spacer of the
same size is reserved beside the SPL graph.

## Install

```bash
pip install numpy scipy soundfile matplotlib ipympl anywidget
```

## Quick start

Open the notebook, set `AUDIO_DIR` to your WAV folder and run the cells.
Plots use real clock time parsed from the file name's trailing
`_YYYYMMDD_HHMMSS` stamp (e.g. `2MA14300_1_20261204_231453.wav` starts
2026-12-04 23:14:53); files without a stamp fall back to playback seconds.

Programmatic use:

```python
import audio_analysis as aa

result = aa.analyze_file("recording.wav", sensitivity=0.562, show=True)
results = aa.analyze_folder("my_recordings/")
```

`analyze_file(..., show=True)` renders an interactive figure (`ipympl`);
`show=False` saves a PNG per file instead.

Without `anywidget`, playback falls back to a plain audio widget without the
overview.

## Calibration (true dB SPL)

WAV files store digital counts, not pascals. `sensitivity` (Pa per full-scale
unit) converts them; a wrong sensitivity `s` shifts all levels by
`20*log10(s)` dB. The current value `0.562 = 10**(-5/20)` is an *estimate*
that lowers raw dBFS readings by ~5 dB, matching observations. For absolute
dB SPL, calibrate against a reference tone of known level `L` dB SPL whose
recorded full-scale RMS is `r`:

```python
sensitivity = 20e-6 * 10**(L/20) / r
```

(20e-6 Pa is the reference sound pressure in air.) Pass that value as
`sensitivity` and all outputs become calibrated dBA SPL.

## Low-frequency compensation

The measurement chain under-reads low frequencies. A correction table
(`LF_COMP_FREQS` / `LF_COMP_DB` in `audio_analysis.py`, 25-500 Hz) is applied
to the SPL calculations when `LF_COMP = True` in the notebook: each Welch
frequency bin is weighted by `10^(corr(f)/10)` in addition to A-weighting.
Corrections are interpolated linearly in log-frequency and held constant
below 25 Hz (+36.32 dB) and above 500 Hz (+2.07 dB). A custom table can be
passed as `lf_comp=(freqs, corr_db)`. The spectrogram display and the audio
playback are not compensated - only the SPL series, Leq and Lmax are.
