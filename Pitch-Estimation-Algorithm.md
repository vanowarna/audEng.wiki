# Table of Contents

- [Autocorrelation](#autocorrelation)
- [FFT for Pitch Estimation](#fft-for-pitch-estimation)
- [Linear Predictive Coding (LPC)](#linear-predictive-coding-lpc)
- [YIN (YIN is Not) Algorithm](#yin-yin-is-not-algorithm)

***

# Autocorrelation

Autocorrelation is a pitch estimation method that involves calculating the similarity between a signal and its delayed versions. The algorithm computes the autocorrelation function, which is the sum of products of signal samples at different time lags. Peaks in this function correspond to the periodicity in the signal. By identifying the first prominent peak, excluding the trivial peak at lag 0, the algorithm extracts the fundamental frequency or pitch period of the signal.

---

# FFT for Pitch Estimation

The Fast Fourier Transform (FFT) is a widely used method for pitch estimation. It starts by dividing the signal into overlapping frames and applying the FFT to each frame to obtain its frequency representation. The magnitude spectrum is then computed from the complex FFT output. By identifying peaks in the magnitude spectrum and analyzing the distances between harmonically related peaks, the algorithm extracts the fundamental frequency or pitch of the signal.

## Methodology

1. Input Audio Signal: You start with an input audio signal. This signal is a wave that represents sound, like 
music or speech.
2. Dividing into Time Segments: To analyze the signal, you first break it into small segments over time. 
These segments are like snapshots of the audio at different moments.
3. Frequency Domain: Each of these segments is then transformed into the frequency domain using the 
FFT. This transformation tells us which frequencies are present in that segment.
4. Magnitude Information: The FFT gives us information about how much of each frequency is present. We 
get a magnitude value for each frequency component.
5. Frequency Bins: The FFT divides the frequency range into bins. Each bin represents a specific range of 
frequencies. The magnitude value tells us how much energy there is in each bin.
6. Peak Frequency: We often look for the bin with the highest magnitude. This represents the dominant 
frequency in that segment.
7. Time vs. Frequency: By repeating this process for each time segment, we can create a map that shows 
how the dominant frequency changes over time. This map is called a spectrogram.
8. Pitch Estimation: The dominant frequency at a given time is often related to the pitch of the sound at 
that moment. So, by finding the dominant frequency over time, we can estimate the pitch variation in the 
audio.

## Script

Please find the MATLAB live script from the below link <br><a href="https://github.com/vanowarna/audEng/blob/main/Activity%201/activity_1_pitch_estimation_e17372.mlx"><img alt="Static Badge" src="https://img.shields.io/badge/MATLAB_Script-blue?style=for-the-badge"></a>⠀⠀<br><br>
PDF version with the script and results <br>
<a href="https://github.com/vanowarna/audEng/blob/main/Activity%201/activity_1_pitch_estimation_e17372.pdf"><img alt="Static Badge" src="https://img.shields.io/badge/PDF_version-blue?style=for-the-badge"></a>⠀⠀

## Results

### Pitch estimation for the given Audio file
<table width="100%" border="0">
  <tr>    
  <td><img src="https://github.com/vanowarna/audEng/blob/main/images/1_1.png" alt="Original Audio" align="center" /></td>
  <td><img src="https://github.com/vanowarna/audEng/blob/main/images/1_2.png" alt="Pitch Estimation" align="center" /></td>
  </tr>
</table>
<br>

### Pitch estimation for a Selected Song
<table width="100%" border="0">
  <tr>    
  <td><img src="https://github.com/vanowarna/audEng/blob/main/images/1_3.png" alt="Original Audio" align="center" /></td>
  <td><img src="https://github.com/vanowarna/audEng/blob/main/images/1_4.png" alt="Pitch Estimation" align="center" /></td>
  </tr>
</table>


---

# Linear Predictive Coding (LPC)

Linear Predictive Coding (LPC) is employed for modeling the spectral envelope of a signal. The algorithm begins by dividing the signal into overlapping frames. LPC coefficients are then calculated, minimizing the prediction error. Filtering the input signal with the LPC filter produces a residual signal, which is analyzed for pitch estimation. The periodicity in the residual signal is examined, often using autocorrelation, to estimate the pitch of the original signal.

---

# YIN (YIN is Not) Algorithm

The YIN algorithm is tailored for musical pitch detection and is known for its robustness to noise and partials. It starts by computing a difference function, measuring the squared difference between the signal and its delayed versions at different lags. A Cumulative Mean Normalized Difference Function (CMND) is then derived. The algorithm identifies the first local minimum in the CMND curve, and the corresponding lag represents the pitch period of the musical signal. YIN incorporates a threshold mechanism to filter out false positives, enhancing accuracy.


