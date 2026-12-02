# Speak and Improve

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Speak and Improve helps people practise speaking or singing and get honest feedback.

## How it works

- Sign in with Pollinations Pay in the app. Speaking requests use your own Pollinations balance.
- Speaking: pick a practice sentence or type your own, record in the browser. The recording is transcribed **blind** — the transcriber is never given your target line, so mistakes stay visible. The page then compares the transcript with the target word by word (correct, missing, wrong, extra) and shows a score, plus coach notes and a drill from a Pollinations text model.
- Singing: pick an exercise (C major scale, Twinkle twinkle, or a five-note warm-up), play the target melody, and sing it back. Pitch is detected locally with WebAudio autocorrelation and compared per note (on-key, sharp, flat, with cents), with a pitch-trace graph. Singing audio is never uploaded.
- Optional model reading uses a Pollinations text-to-speech voice.

## Run locally

Open `index.html` in a browser, or serve the folder with any static file server.

![Speak and Improve screenshot](screenshot.jpg)
