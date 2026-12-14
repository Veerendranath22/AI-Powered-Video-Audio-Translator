# AI-Powered Video Audio Translator

A Google Colab prototype that converts spoken content in a video into translated speech and produces a translated video.

## Pipeline

1. Extract audio from the input video.
2. Convert speech to text with SpeechRecognition.
3. Translate the text into a selected target language.
4. Generate translated speech with gTTS.
5. Merge the new audio with the original video using MoviePy.
6. Download the generated `translated_video.mp4`.

## Current repository contents

- `AI-Powered-Video-Audio-To-Audio-Translator-.ipynb` — Google Colab notebook containing the end-to-end workflow.
- `README.md` — project documentation.
- `requirements.txt` — Python dependencies used by the notebook.

## Run in Google Colab

1. Open the notebook in Google Colab.
2. Run the dependency-installation cell.
3. Upload an input video when prompted.
4. Select the target language and voice option.
5. Run the final pipeline cell.
6. Download `translated_video.mp4`.

The notebook currently uses Colab-specific upload and download helpers, so it is intended to run in Google Colab.

## Dependencies

The notebook uses MoviePy, SpeechRecognition, googletrans, gTTS, pydub and FFmpeg. See `requirements.txt`.

## Limitations

- Translation quality depends on speech recognition and the translation service.
- The workflow requires an internet connection for translation and text-to-speech services.
- Processing can fail for damaged videos or unsupported audio formats.
- The current notebook contains saved Colab output from an earlier run and should be rerun from a clean session before presenting final results.
