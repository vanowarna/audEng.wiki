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


In this exploration, I've investigated various pitch shifting algorithms, categorizing them into frequency domain, time domain, and hybrid approaches. While real-time pitch shifting remains a challenge, offline pitch shifting provides a promising avenue for achieving optimal results. The findings presented in this portfolio reflect my dedication to understanding and advancing audio processing techniques.
