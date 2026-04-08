# Speech-to-Text with Python 🎙️
### Real-time Speech Recognition using SpeechRecognition API

A GenAI audio project that converts spoken language into text using Python's SpeechRecognition library — supporting both **live microphone input** and **audio file transcription**.

---

## Overview

Speech Recognition is one of the fastest-growing areas in GenAI — powering voice assistants, meeting transcription tools, and accessibility applications. This project demonstrates how to build a real-world speech-to-text pipeline using Python, capable of processing audio from a microphone or any `.wav` / `.mp3` / `.flac` file.

---

## Features

- 🎤 **Live microphone input** — real-time speech capture and transcription
- 📁 **Audio file transcription** — convert `.wav`, `.mp3`, `.flac` files to text
- 🌐 **Multiple recognition backends** — Google Speech API support
- 🔄 **Multiple audio format support** — via pydub conversion
- ✅ **Error handling** — graceful fallback for unclear audio

---

## How it works

```
Audio Source (Mic / File) → SpeechRecognizer object
→ Audio Capture & Noise Adjustment → Google Speech API
→ Transcribed Text Output
```

1. **Install libraries** — SpeechRecognition, PyAudio, pydub
2. **Create Recognizer** — initialize `sr.Recognizer()` object
3. **Load audio source** — microphone or audio file (`.wav`)
4. **Adjust for noise** — ambient noise calibration
5. **Transcribe** — send audio to Google Speech Recognition API
6. **Output text** — print or store the transcribed result

---

## Sample output

```
Input:  harvard.wav (audio file)
Output: "the stale smell of old beer lingers it takes heat
         to bring out the odor a cold dip restores health
         and zest a salt pickle tastes fine with ham"

Input:  Microphone (live)
Output: "hello my name is Atageldi and I am testing speech recognition"
```

---

## Tech stack

| Tool | Purpose |
|------|---------|
| SpeechRecognition | Core speech-to-text library |
| PyAudio | Microphone access and audio streaming |
| pydub | Audio format conversion (mp3, flac, wav) |
| Google Speech API | Cloud-based transcription backend |
| IPython.display | Audio playback in Jupyter notebook |
| Python | Core language |

---

## How to run

```bash
# Install dependencies
pip install SpeechRecognition PyAudio pydub

# Run the notebook
jupyter notebook Speech_To_Text.ipynb
```

> **Note:** Microphone input requires a local environment. For Google Colab, use audio file input instead.

---

## Key concepts demonstrated

- **Speech Recognition pipeline** — end-to-end audio-to-text conversion
- **Microphone streaming** — real-time audio capture with noise adjustment
- **Audio file processing** — loading and transcribing pre-recorded audio
- **API integration** — connecting to Google Speech Recognition backend
- **Multi-format support** — handling different audio formats with pydub

---

## Related project

🔗 [Text-to-Speech](https://github.com/Atash22/text-to-speech-python) — the reverse pipeline: converting text back into spoken audio

---

## Author

**Atageldi Kakabayev** — AI/ML Developer | GenAI · Speech AI · NLP  
[LinkedIn](https://linkedin.com/in/atageldi-kakabayev) · [GitHub](https://github.com/Atash22)
