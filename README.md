# Audio_analysis
Takes audio files to display in a spectrogram and calculate SPL data.

Streamed, memory-light analysis of large WAV collections on a laptop: audio is
read in fixed-size blocks, so multi-GB files never load fully into RAM.

## Contents

- `wav_analysis_workflow.ipynb` — Jupyter notebook: list the WAVs in a folder,
  render an overview spectrogram per file, compute A-weighted SPL (Leq,A per
  second, overall Leq,A and Lmax), and export PNGs + `summary.csv`.
- `audio_analysis.py` — the analysis functions (also usable standalone).

## Install

```bash
pip install numpy scipy soundfile matplotlib
```

## Quick start

Open the notebook, set `AUDIO_DIR` to your WAV folder and run the cells.
Programmatic use:

```python
import audio_analysis as aa

result = aa.analyze_file("recording.wav", sensitivity=1.0, show=True)
results = aa.analyze_folder("my_recordings/")
```

## Calibration (true dB SPL)

WAV files store digital counts, not pascals. With `sensitivity=1.0` levels are
in dBFS (relative). For absolute dB SPL, calibrate against a reference tone of
known level `L` dB SPL whose recorded full-scale RMS is `r`:

```python
sensitivity = 20e-6 * 10**(L/20) / r
```

(20e-6 Pa is the reference sound pressure in air.) Pass that value as
`sensitivity` and all outputs become calibrated dBA SPL.
