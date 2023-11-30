# Pitch Shifting Algorithms

Pitch shifting is a fundamental aspect of audio processing that involves altering the pitch of a sound without affecting its duration. This technique finds applications in various fields, including music production, film scoring, and sound design. I explored how to change the pitch of audio in both real-time and offline.
## Pitch Shifters (Types)

### 1. **Frequency Domain Algorithms:**
   - **FFT-Based Pitch Shifters:** These algorithms operate in the frequency domain, utilizing Fast Fourier Transform (FFT) to decompose and manipulate audio signals. Common techniques include phase vocoder-based methods.

### 2. **Time Domain Algorithms:**
   - **Granular Synthesis:** This approach divides the audio signal into small, overlapping grains, which can be independently pitch-shifted. Granular synthesis offers creative control over pitch while maintaining real-time feasibility.

### 3. **Hybrid Approaches:**
   - **Wavetable Synthesis:** Combining aspects of frequency and time domain methods, wavetable synthesis involves the use of pre-recorded waveforms to achieve pitch shifts. This technique often strikes a balance between sound quality and processing efficiency.

## Real-Time and Offline Pitch Shifting

### Real-Time Pitch Shifting:
Real-time pitch shifting is a challenging domain due to the stringent latency constraints. Achieving high-quality pitch shifting in real-time demands efficient algorithms and low-latency processing. While advancements have been made, perfect real-time pitch shifting remains an elusive goal.

### Offline Pitch Shifting:
Offline pitch shifting, on the other hand, allows for more extensive processing time, facilitating the use of computationally intensive algorithms. This approach is commonly employed in scenarios where the emphasis is on achieving the highest possible audio quality without the constraints of real-time processing.


***


In this exploration, I've investigated various pitch-shifting algorithms, categorizing them into frequency domain, time domain, and hybrid approaches. While real-time pitch shifting is a bit challenging, I have implemented offline pitch shifting using the FFT method, the Wavelet method, and an approach together with the Pytorch pitch shifting library.

## Results
Find the Input audio sample used from here <br>
<a href="https://github.com/vanowarna/audEng/blob/main/Activity%205/cropped_perfect_vocal.wav"><img alt="Static Badge" src="https://img.shields.io/badge/AUDIO_SAMPLE-blue?style=for-the-badge"></a>

### Phase Vocoder method using Fast Fourier Transform (FFT)
View Script here <br>
<a href="https://github.com/vanowarna/audEng/blob/main/Activity%205/pitch_shifting_fft.ipynb"><img alt="Static Badge" src="https://img.shields.io/badge/VIEW_SCRIPT-blue?style=for-the-badge"></a>

Output Audio<br>
<a href="xxx"><img alt="Static Badge" src="https://img.shields.io/badge/Output_Audio-blue?style=for-the-badge"></a>

<p align="center"><img src="https://github.com/vanowarna/audEng/blob/main/images/activity_5_1.png" width="65%"></p>
<p align="center"><img src="https://github.com/vanowarna/audEng/blob/main/images/activity_5_2.png" width="65%"></p>

### Pytorch pitch shifting
- This method also employs the FFT Transform.

View Script here <br>
<a href="https://github.com/vanowarna/audEng/blob/main/Activity%205/pitch_shifting_torch.ipynb"><img alt="Static Badge" src="https://img.shields.io/badge/VIEW_SCRIPT-blue?style=for-the-badge"></a>

Output Audio 1<br>
<a href="https://github.com/vanowarna/audEng/blob/main/Activity%205/output_pitch_shifted_wavelet.wavshifted_octave_%2B1.wav"><img alt="Static Badge" src="https://img.shields.io/badge/Output_Audio-blue?style=for-the-badge"></a>

Output Audio 2<br>
<a href="https://github.com/vanowarna/audEng/blob/main/Activity%205/output_pitch_shifted_wavelet.wavshifted_octave_-1.wav"><img alt="Static Badge" src="https://img.shields.io/badge/Output_Audio-blue?style=for-the-badge"></a>

### Wavelet Transform
⚠️ **Unfortunately, the output of the wavelet transform was distorted and currently working on fine-tuning**

View Script here <br>
<a href="https://github.com/vanowarna/audEng/blob/main/Activity%205/pitch_shifting_wavelet.ipynb"><img alt="Static Badge" src="https://img.shields.io/badge/VIEW_SCRIPT-blue?style=for-the-badge"></a>

Output Audio<br>
<a href="https://github.com/vanowarna/audEng/blob/main/Activity%205/output_pitch_shifted_wavelet.wav"><img alt="Static Badge" src="https://img.shields.io/badge/Output_Audio-blue?style=for-the-badge"></a>

## Discussion

The results from the PyTorch pitch-shifting method outperformed the Phase Vocoder method implemented using the Fast Fourier Transform (FFT). This superior performance may be attributed to PyTorch's potential utilization of more advanced error correction techniques. Additionally, the handling of arrays as tensors in the PyTorch method could contribute to its enhanced output. In contrast, the personally developed vocoder method appears to be at a more basic stage, potentially lacking the sophisticated error correction mechanisms employed by PyTorch. Notably, an issue leading to output deformation was identified in the Wavelet transformation script, indicating a need for further refinement and debugging in that particular component of the implementation. This comparison highlights the importance of considering both algorithmic sophistication and implementation details when assessing the performance of pitch-shifting methods.