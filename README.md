# Reactive Notch

**English** · [한국어](README.ko.md)

An Android app that turns the camera notch of a **tablet** into an interactive island. It was designed around the Galaxy Tab S9 Ultra and works on other Android 12+ tablets too. On tablets without a notch, a small island appears at the top center.

### [Download the APK](https://github.com/Yunhyeok07/reactive-notch-app/releases/latest) · [Watch the video](media/reactive-notch.mp4)

[![Reactive Notch in motion](media/preview.gif)](media/reactive-notch.mp4)

> **This is an early test version.** It works in landscape only. Phones are not supported.

## What it does

- **Today**: date, weather, your next event and tasks. Pick any place on a globe for its forecast.
- **Music**: cover art and a live waveform next to the notch, with playback and volume controls.
- **Timer, notes, calendar and tasks**: the timer still ends on time with the screen off.
- **Clipboard**: text copied with Ctrl + C and your screen captures, kept for 7 days.
- **Capture and read text**: Shift + Alt + S copies part of the screen. Shift + Alt + T picks text out of it.
- **Shelf**: drop files on the notch, then drag them into another app.
- **LocalSend**: exchange files over Wi-Fi with computers and phones running [LocalSend](https://localsend.org).
- **Earbuds**: battery and volume. Noise control for some Sony and Galaxy Buds models is experimental and off by default.
- **AI (optional)**: with your own Gemini API key, ask it to find or edit notes, set a timer, or change the app's settings.

Available in English, Korean, Simplified Chinese, Japanese and Spanish.

![Weather, music, timer and AI pages](media/screens-en.png)

## Install

1. On your tablet, download `ReactiveNotch-….apk` from [Releases](https://github.com/Yunhyeok07/reactive-notch-app/releases/latest) and open it. Allow your browser to install apps if asked.
2. Open the app and follow the permission steps. The accessibility service draws the island and detects the shortcuts. The app explains what it reads before asking.
3. If the accessibility switch is gray, go to **App info → ⋮ → Allow restricted settings**, then try again.

Updates install over the existing version and keep your data.

## Using the AI

The AI is off until you enter a key. Create one at [Google AI Studio](https://aistudio.google.com/apikey) and paste it on the AI page.

- Your question, the app content needed to answer it, and your screen while you share it are sent to Google.
- With a free key, Google uses what you send to improve its products, and people may read it. Leave out anything sensitive.
- You must be 18 or older. [Google's terms](https://ai.google.dev/gemini-api/terms) apply, including a paid-service requirement for apps offered to users in the EEA, Switzerland and the UK.

## Privacy

No account, no ads, no tracking, and no server of ours. Read the [privacy policy](privacy/en.md).

## Feedback

Please [open an issue](https://github.com/Yunhyeok07/reactive-notch-app/issues) with your tablet model, Android version and what happened, or write to yunhyeook@gmail.com. Issues are public, so leave out personal information.

## Credits

Weather data by [MET Norway](https://api.met.no/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), summarized by the app. File sharing uses the [LocalSend](https://github.com/localsend/localsend) core (Apache 2.0). Map data from [Natural Earth](https://www.naturalearthdata.com/) and [GeoNames](https://www.geonames.org/) (CC BY 4.0). Typeface: IBM Plex Sans KR (OFL 1.1). Reactive Notch is not affiliated with or endorsed by Google, Samsung, Sony or LocalSend.

This repository holds the app, its introduction and its privacy policy. It does not contain the source code.
