---
layout: default
title: "What's new"
permalink: /changelog/
---

# What's new

## 0.1.0-beta.5

- **Summaries and answers on any phone**: if your phone doesn't have Gemini Nano, the Summary and Ask tabs now offer **Use the cloud…**. You can then have them written by Google's Gemini in the cloud. It's off unless you turn it on: **⋮ → Settings → Summaries and answers**.
- With the cloud on, the session's transcript (including what others said) and your question are sent to Google to write the summary or answer. Google doesn't train on them and deletes them after 55 days; we never see them. The summary says "Written by Gemini in the cloud". It needs an internet connection and works on the Google Play version of Aside.
- You can also choose **Always in the cloud**: summaries take a few seconds instead of half a minute.
- **Settings** and **Send feedback** are now in the **⋮** menu at the top right.
- The privacy policy is updated for the cloud option.
- Install it over the previous build as before; your transcripts and summaries stay.

## 0.1.0-beta.4

- **Ask about a conversation**: open a session in History and use the new **Ask** tab, for example "What did we decide?" or "When is the trip?". The phone answers from the transcript in a few seconds and shows the times it's based on: tap one to see the line. If the transcript doesn't answer the question, it says so instead of guessing. Questions are forgotten when you close the app.
- **Search History**: type in the box at the top of History to find any word in your transcripts or summary titles. Open a result to go straight to that line.
- **Next steps to your calendar or task app**: tap **Add…** under a next step in a summary.
- **Write a new summary** at the bottom of a summary, if the first one missed something.
- **Gemini Nano download**: on phones that support Gemini Nano but don't have it yet, Aside now starts the download itself and writes the summary when it's done. Keep Aside open on Wi-Fi.
- Install it over the previous build as before; your transcripts and summaries stay.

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
