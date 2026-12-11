<div align="center">

# 🎙️ Virtual News Anchor

**Turn one face image and a news script into a talking news anchor video.**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Shivamani761/Virtual-News-Anchor/blob/main/Virtual_News_Anchor_.ipynb)
![Python](https://img.shields.io/badge/Python-3-blue)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-orange)
![Lip Sync](https://img.shields.io/badge/Lip--sync-Wav2Lip-green)

<a href="demo/result_voice.mp4">
  <img src="assets/demo-preview.png" alt="Demo preview of the virtual news anchor" width="560">
</a>

▶️ *Click the image to watch the sample output (2 min 13 s, 25 FPS)*

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [How It Works](#-how-it-works)
- [Features](#-features)
- [Quick Start](#-quick-start)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)
- [Known Limitations](#-known-limitations)
- [Responsible Use](#-responsible-use)
- [License and Credits](#-license-and-credits)

---

## 📌 Overview

Virtual News Anchor converts your text to speech in the language you choose, then animates a still face image so the lips match the audio. The result is a news-style video, generated entirely inside Google Colab with no code changes needed.

## ⚙️ How It Works

```mermaid
flowchart LR
    A[Anchor image] --> D
    B[News script] --> C[Text-to-Speech<br/>gTTS]
    L[Language] --> C
    C --> D[Wav2Lip<br/>lip-sync on GPU]
    D --> E[result_voice.mp4]
```

1. **Text to speech:** gTTS generates the spoken audio from your script.
2. **Lip sync:** Wav2Lip animates the mouth region of the face to match the audio.
3. **Output:** FFmpeg encodes the final MP4, and the notebook downloads it automatically.

## ✨ Features

- Works from a single still image
- Narration in English, French, Spanish, Telugu and Hindi
- Interactive prompts, with no code changes needed
- Audio preview before the video is rendered
- Input validation (image size, checkpoint integrity) with a manual-upload fallback if a model download fails

## 🚀 Quick Start

1. Click the **Open in Colab** badge above.
2. Select a GPU: **Runtime → Change runtime type → T4 GPU**.
3. Run **Cell 1** (setup). It installs FFmpeg, clones Wav2Lip and downloads the model files. When it finishes, choose **Runtime → Restart session**.
4. Run **Cell 2** and answer the prompts in order:

| Step | Prompt | Notes |
|:----:|--------|-------|
| 1 | Upload the anchor image | JPG or PNG, at least 256×256, clear front-facing face |
| 2 | Enter the news script | Around 100 words recommended |
| 3 | Choose the language | `en`, `fr`, `es`, `te`, `hi` (default `en`) |
| 4 | Choose the voice | `male` or `female` (see [Known Limitations](#-known-limitations)) |

5. The notebook plays the audio, renders the video and downloads `result_voice.mp4`.

## 🧰 Tech Stack

| Component | Purpose |
|-----------|---------|
| [Wav2Lip](https://github.com/Rudrabha/Wav2Lip) | Lip-sync video generation |
| [gTTS](https://pypi.org/project/gTTS/) | Text-to-speech |
| FFmpeg | Audio and video encoding |
| librosa, NumPy, OpenCV | Audio and image processing |
| Pillow | Image validation |
| Google Colab (T4 GPU) | Runtime environment |

## 📂 Repository Structure

```text
Virtual-News-Anchor/
├── Virtual_News_Anchor_.ipynb   # Main notebook
├── demo/
│   └── result_voice.mp4         # Sample output
├── assets/
│   └── demo-preview.png         # README preview image
└── README.md
```

## ⚠️ Known Limitations

- **Voice gender:** gTTS offers one voice per language, so the male/female choice does not change the voice. True selectable voices would need another TTS engine, such as `edge-tts`.
- **Internet required:** gTTS and the model downloads need an active connection.
- **Image quality:** Front-facing, well-lit faces work best. Side angles or obstructed faces may fail face detection.
- **Runtime:** A GPU is strongly recommended, as CPU rendering is very slow.
- **Resolution:** Wav2Lip can leave the mouth region slightly blurry on high-resolution images.

## 🛡️ Responsible Use

- Only use images you have the right to use: AI-generated, properly licensed, or of people who have given consent.
- Do not use this project to impersonate real people or spread misleading content.
- Label generated videos as AI-generated when sharing them.

## 📄 License and Credits

- Wav2Lip is released for **personal, research and non-commercial use**. Review [its license](https://github.com/Rudrabha/Wav2Lip#license-and-citation) before any commercial use.
- Based on: K R Prajwal, Rudrabha Mukhopadhyay, Vinay Namboodiri and C V Jawahar, *"A Lip Sync Expert Is All You Need for Speech to Lip Generation In The Wild"*, ACM Multimedia 2020.

---

<div align="center">

**Made by [Shivamani](https://github.com/Shivamani761)**

</div>
