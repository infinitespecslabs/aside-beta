---
layout: default
title: "What's new"
permalink: /changelog/
---

# What's new

## 0.1.0-beta.3

- **Summaries**: open a session in History and the phone writes a summary of it: a title, an overview, highlights and the main points by topic. It takes about half a minute for a half-hour conversation. Keep Aside open while it works.
- Tap a point in the summary to jump to where it was said in the **Transcript** tab. Transcript lines now show their time.
- The summary's title replaces the date in History, and **Share as text** includes the summary.
- Summaries are written on your phone by Google's Gemini Nano; nothing is uploaded. They can be wrong, so check before relying on one. On phones without Gemini Nano, the app says so and the transcript works as before.
- Install it over the previous build as before; your transcripts stay, and older sessions get a summary when you open them.

## 0.1.0-beta.2

- **Feedback** button at the top of the app: write a few lines and send them by Messages, email or any app. Leave **Attach diagnostics** ticked to include timings and counts from recent sessions (when lines arrived, glasses on and off, Bluetooth drops), never what was said.
- **Crash reports**: if the app crashes, it sends a report to Google (Firebase Crashlytics) so we can fix it: where the code failed and your phone model, never anything that was said. Your conversations still stay on your phone.
- **Privacy policy**: https://infinitespecslabs.github.io/aside-beta/privacy/.
- Install it over the previous build as before; your transcripts stay. This build is also the first on Google Play's testing track.

## 0.1.0-beta.1

First tester build (end of M1): live transcription from your glasses' microphone, on your phone.

- **Start with no setup**: tap Start session, choose Glasses, confirm everyone agrees.
- Keeps transcribing with the phone **locked** and in your pocket.
- **Pauses when you take the glasses off** and resumes when you put them back on (Android 16); shows **Reconnecting** if Bluetooth drops, and carries on when the glasses are back.
- Transcript follows the newest line; scroll back to read, then **Jump to latest**. Lines the recogniser wasn't sure of are greyed and underlined.
- **History**: every session is saved on the phone; open one to read it, **Share as text**, or **Delete**. **Delete all** clears everything.
- Everything stays on the phone: no audio is saved, nothing is uploaded.

Known limits: English only; everyone is labelled "Speaker"; in very noisy rooms lines can arrive a few seconds late.
