# Observation of task 1
### Clean Audio - 
- The speech patterns are clearly visible.
- The contrast between speech and silence is high
- The overall spectrogram looks cleaner and more structured
- Noise is very low (background stays dark)

### Noisy Audio -
- The spectrogram contains extra scattered energy due to background noise
- The contrast is lower since noise is present throughout the recording
- The spectrogram looks denser and more irregular because of unwanted frequencies
- Bright background noise obscures speech patterns
- Silent regions also contain energy because of background noise

**The clean audio spectrograms showed clear and well-defined speech patterns with minimal energy during silent regions. In contrast, the noisy audio spectrograms exhibited additional energy across a wider range of frequencies due to background noise.**

# Observation of task 2

- **After filtering noisy Audio its appear cleaner than the original. Background noise is reduced, especially in regions where no speech is present Log_Mel Spectrogram Become more dark showing presence of less energy. The speech patterns become more distinct, and the unwanted scattered energy across different frequencies is reduced. The speech is  easier to distinguish from the background noise**
- **The clean audio already contained very little background noise, so filtering produced only minor visual changes. The speech structure remanins largely unchanged, indicating that filter prevent the most of the useful information. Applying the filter to an already clean recording slightly reduced some speech energy and fine frequency details.**

# Observation of task 3
- **The processed (filtered and denoised) noisy audio resulted in a more accurate transcription compared to the original noisy audio, and background noise had less influence on the results.**
- **By applying differents parameters on a raw audio transcription doesn't make any such major differnce in transcribe text. For the noisy audio files, parameter tuning slightly improved the transcription.**
- **After filtering, the noisy audio became easier for Whisper to transcribe accurately, so changing parameters had a smaller impact compared to the unprocessed audio.**
