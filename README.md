# AI Vision Lab

A simple, educational demo of computer vision in the browser. Turn on your camera and show an object, make a face, or use a hand gesture. The AI tells you what it sees and explains how it works.

**Live demo:** https://arnmxe.github.io/ai-vision-lab/

## What it detects
- **Objects:** phone, laptop, keyboard, mouse, monitor, remote, book, cup, bottle and more
- **Face:** smiling, surprised, winking, eyes closed, frowning, eyebrows raised
- **Hands:** thumbs up, fist, open hand, pointing, peace sign

## How it works
Built with [MediaPipe Tasks Vision](https://developers.google.com/mediapipe). It uses three models: an object detector (EfficientDet-Lite0), a hand landmarker, and a face landmarker. Everything runs locally in your browser, so no video is uploaded anywhere.

## Run it
Open `index.html` in Chrome, Edge or Safari over `https://` or `localhost` and allow camera access. An internet connection is needed to download the models.
