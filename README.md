# AI-Powered Video Audio Translator

A Google Colab prototype that converts spoken content in a video into translated speech and produces a translated video.

## Pipeline

1. Extract audio from an uploaded video.
2. Convert speech to text with SpeechRecognition.
3. Translate the text into a selected target language.
4. Generate translated speech with gTTS.
5. Merge the new audio with the original video using MoviePy.
6. Download `translated_video.mp4`.

## Repository contents

- `video_audio_translator.ipynb` — cleaned Colab notebook with the end-to-end workflow.
- `README.md` — setup and usage documentation.
- `requirements.txt` — Python dependencies.
- `LICENSE` — MIT license.

## Run in Google Colab

1. Open `video_audio_translator.ipynb` in Google Colab.
2. Run the installation cell once.
3. Upload an input `.mp4` video when prompted.
4. Enter a target language code such as `hi`, `te`, `ta`, or `es`.
5. Run the pipeline cells in order.
6. Download `translated_video.mp4`.

The notebook requires an internet connection for speech recognition, translation, and text-to-speech. The TTS gender option is not exposed because gTTS does not provide reliable male/female voice selection; a future TTS engine with voice IDs can add that capability.

## Dependencies

The notebook uses MoviePy, SpeechRecognition, deep-translator, gTTS, pydub, and FFmpeg.