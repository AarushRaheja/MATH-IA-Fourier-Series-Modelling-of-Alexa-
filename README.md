# Fourier Voice Reconstruction

Modeling human voice signals as sums of sinusoids using the discrete Fourier transform, and looking at how many harmonic components you actually need before a reconstruction still sounds like a voice.

Originally written up as a research investigation on the maths behind Alexa-style speech signals. This repo is the cleaned notebook plus a short writeup.

## What's in here

- Load a voice sample (WAV or short clip)
- Compute the DFT with numpy
- Reconstruct the signal from the top-N frequency components
- Plot the original vs the reconstruction and report MSE as N varies

## Concepts I ended up needing

- Sampling theorem and the Nyquist limit
- Discrete Fourier transform and spectral leakage
- Windowing (Hann / Hamming) to reduce leakage
- How perceptual quality decouples from raw MSE past a certain N

## Run it

```bash
git clone https://github.com/AarushRaheja/fourier-voice-reconstruction
cd fourier-voice-reconstruction
pip install numpy scipy matplotlib
jupyter lab fourier_voice_analysis.ipynb
```

## Next

- Extend to STFT for time-varying spectra
- Compare against MFCCs (the basis speech models actually use)
- Wavelet transform comparison for transient sounds like plosives
