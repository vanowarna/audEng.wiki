# Introduction

Audio equalization is a pivotal process in audio engineering, used to alter the frequency response of an audio signal. It allows engineers to highlight or diminish specific frequencies, making it a crucial tool for optimizing sound quality in various environments and recording settings. By employing equalization, engineers can enhance particular aspects of a recording, mitigate room modes, and manage problematic frequencies that may cause feedback or muddiness in the mix.

# Methodology

The MATLAB code developed for this portfolio piece is designed to apply a three-band parametric equalizer to an audio signal. The code reads an audio file, 'Laa Sanda Aaye.mp3', and allows the user to select from a set of predefined equalization presets—Jazz, Pop, and Rock. Each preset consists of filters with specific center frequencies, bandwidths, and gain values to shape the audio signal's spectrum according to the genre's typical sound profile. The equalization process involves the application of these filters, adjusting the frequency content of the audio, and visualizing the frequency response both before and after equalization. Finally, the equalized audio is played back and saved as a new audio file.

# Script

Please find the MATLAB script from the below link <br><a href="https://github.com/vanowarna/audEng/blob/main/Activity%206/equalizer_v1.m"><img alt="Static Badge" src="https://img.shields.io/badge/MATLAB_Script-blue?style=for-the-badge"></a>


# Results

The equalization process has been carried out using three different genre-specific presets: Jazz, Pop, and Rock. The resulting frequency response plots for each preset provide a visual representation of the audio spectrum before and after the application of equalization. For the Jazz configuration, the plot illustrates slight alterations in the frequency bands that are characteristic of the genre, with particular emphasis on enhancing the warm and resonant tones typically found in Jazz music. Similarly, the frequency response plots for Pop and Rock presets show tailored changes to the audio signal that align with the expected sonic profiles of these genres. These plots serve to objectively demonstrate the effect of the applied equalization settings.

## Results for the Jazz Preset
<p align="center"><img src="https://github.com/vanowarna/audEng/blob/main/Activity%206/equalizer_response_jazz.png" width="50%"></p>

## Results for the Pop Preset
<p align="center"><img src="https://github.com/vanowarna/audEng/blob/main/Activity%206/equalizer_response_pop.png" width="50%"></p>

## Results for the Rock Preset
<p align="center"><img src="https://github.com/vanowarna/audEng/blob/main/Activity%206/equalizer_response_rock.png" width="50%"></p>

# Conclusion

The equalization technique applied to the audio recording has demonstrated its ability to tailor the sound to fit genre-specific expectations. While the alterations made are subtle and preserve the natural quality of the recording, they effectively enhance the desired frequencies and attenuate others as per the chosen preset. The MATLAB implementation showcases the practical application of digital signal processing in audio engineering and underscores the importance of equalization in producing high-fidelity audio suited for different music genres. The smoothness of the frequency response curve post-equalization suggests that the filters were successfully applied to achieve the intended acoustic effect.
