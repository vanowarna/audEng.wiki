

# Table of Contents

- [Autocorrelation](#autocorrelation)
- [FFT for Pitch Estimation](#fft-for-pitch-estimation)
- [Linear Predictive Coding (LPC)](#linear-predictive-coding-lpc)
- [YIN (YIN is Not) Algorithm](#yin-yin-is-not-algorithm)

⚠️ Here the pitch estimation was done on a slice of a sample audio provided (from 0.4 sec to 1.2 sec in the Original clip). <br>
<p align="center"><img src="https://github.com/vanowarna/audEng/raw/main/images/1_1.png" alt="Original Audio" width="30%"></p>

***

# Autocorrelation

Autocorrelation is a pitch estimation method that involves calculating the similarity between a signal and its delayed versions. The algorithm computes the autocorrelation function, which is the sum of products of signal samples at different time lags. Peaks in this function correspond to the periodicity in the signal. By identifying the first prominent peak, excluding the trivial peak at lag 0, the algorithm extracts the fundamental frequency or pitch period of the signal.

## Script

Please find the MATLAB script from the below link <br><a href="https://github.com/vanowarna/audEng/blob/main/Activity%201/autocorrelation_algorithm.m"><img alt="Static Badge" src="https://img.shields.io/badge/MATLAB_Script-blue?style=for-the-badge"></a>
⠀
## Results
<img src="https://github.com/vanowarna/audEng/blob/main/images/activity_1_autocorrelation.jpg" width="35%">

---

# FFT for Pitch Estimation

The Fast Fourier Transform (FFT) is a widely used method for pitch estimation. It starts by dividing the signal into overlapping frames and applying the FFT to each frame to obtain its frequency representation. The magnitude spectrum is then computed from the complex FFT output. By identifying peaks in the magnitude spectrum and analyzing the distances between harmonically related peaks, the algorithm extracts the fundamental frequency or pitch of the signal.

## Script

Please find the MATLAB script from the below link <br><a href="https://github.com/vanowarna/audEng/blob/main/Activity%201/fft_algorithm.m"><img alt="Static Badge" src="https://img.shields.io/badge/MATLAB_Script-blue?style=for-the-badge"></a>
⠀
## Results
<img src="https://github.com/vanowarna/audEng/blob/main/images/activity_1_fft_algorithm.jpg" width="35%">
<img src="https://github.com/vanowarna/audEng/blob/main/images/activity_1_fft_algorithm_3d.jpg" width="35%">


---

# Linear Predictive Coding (LPC)

Linear Predictive Coding (LPC) is employed for modeling the spectral envelope of a signal. The algorithm begins by dividing the signal into overlapping frames. LPC coefficients are then calculated, minimizing the prediction error. Filtering the input signal with the LPC filter produces a residual signal, which is analyzed for pitch estimation. The periodicity in the residual signal is examined, often using autocorrelation, to estimate the pitch of the original signal.

## Script

Please find the MATLAB script from the below link <br><a href="https://github.com/vanowarna/audEng/blob/main/Activity%201/lpc_algorithm.m"><img alt="Static Badge" src="https://img.shields.io/badge/MATLAB_Script-blue?style=for-the-badge"></a>
⠀
## Results
<img src="https://github.com/vanowarna/audEng/blob/main/images/activity_1_lpc_algorithm.jpg" width="35%">


---

# YIN (YIN is Not) Algorithm

The YIN algorithm is tailored for musical pitch detection and is known for its robustness to noise and partials. It starts by computing a difference function, measuring the squared difference between the signal and its delayed versions at different lags. A Cumulative Mean Normalized Difference Function (CMND) is then derived. The algorithm identifies the first local minimum in the CMND curve, and the corresponding lag represents the pitch period of the musical signal. YIN incorporates a threshold mechanism to filter out false positives, enhancing accuracy.

## Script

Please find the MATLAB script from the below link <br><a href="https://github.com/vanowarna/audEng/blob/main/Activity%201/yin_algorithm.m"><img alt="Static Badge" src="https://img.shields.io/badge/MATLAB_Script-blue?style=for-the-badge"></a>
⠀
## Results
<img src="https://github.com/vanowarna/audEng/blob/main/images/activity_1_yin_algorithm.jpg" width="35%">

# Discussion


