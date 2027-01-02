---
layout: default
title: Privacy policy
permalink: /privacy/
---

# Aside privacy policy

*Effective 2 January 2027.* This policy covers the Aside Android app, made by Infinite Specs ("we").

**In short:** Aside turns the conversation around you into text on your phone. The audio never leaves your phone and is never saved. Transcripts are kept only on your phone. Summaries and answers are written on your phone too, unless you choose to have them written by Google's Gemini in the cloud. The only data that comes to us automatically is a crash report when the app crashes, and it never contains anything that was said.

## What Aside does with your conversations
- **Audio** from your glasses' or phone's microphone is turned into text on your phone, using Google's on-device speech recognition (ML Kit). Audio is held in memory only while it's being transcribed. It's never saved, and never sent to us or to anyone else.
- **Summaries** of your sessions are written on your phone by Google's on-device model (Gemini Nano), from the saved transcript. They're stored and deleted with the transcript, and never sent to us.
- **Questions you ask about a session** are answered on your phone by Gemini Nano, from the transcript. They're kept only while the app is open, and never sent to us.
- **Gemini in the cloud, only if you choose it.** Some phones don't offer Gemini Nano. In **Settings → Summaries and answers** you can choose to have summaries and answers written by Google's Gemini in the cloud instead, either only when your phone can't or always. The default is **On this phone only**. See "What leaves your phone" below.
- **Next steps** go to your calendar or another app only when you tap **Add…** and choose where.
- **Transcripts** are saved only on your phone, in the app's private storage. They aren't backed up or uploaded. Delete one from History, delete them all with **Delete all**, or uninstall the app to remove everything.
- **Sharing** a transcript happens only when you tap **Share as text**, and goes wherever you choose.

## What leaves your phone
- **Crash reports.** If the app crashes or freezes, it sends a report to Google's Firebase Crashlytics so we can fix the bug: where in the code it failed, your phone model, Android and app versions, and a random ID for this installation (not linked to you or your Google account). Crash reports never include transcripts, audio, names or anything that was said. Google keeps them for 90 days. See [Google's privacy policy](https://policies.google.com/privacy) and [Firebase's privacy information](https://firebase.google.com/support/privacy).
- **Transcripts and questions, only if you turn on Gemini in the cloud.** Then, when a summary is written or you ask a question, that session's transcript (including what other people said) and your question are sent over an encrypted connection to Google's Gemini API, through Firebase, to write the summary or answer. We use Google's paid service: Google doesn't use this data to train its models, and keeps it for 55 days only to detect misuse, then deletes it ([Gemini API terms](https://ai.google.dev/gemini-api/terms)). We never receive it, and Aside has no server of its own. The summary or answer comes back to your phone and is stored there as usual; it says when it was written in the cloud. Turn it off any time in Settings. What was already sent can't be recalled, but Google deletes it after 55 days.
- **Feedback, only when you send it.** **Feedback** in the app opens your phone's share menu with your note, the app and phone versions, and, if you leave **Attach diagnostics** ticked, a small log of timings and counts from recent sessions (when lines arrived, glasses on and off, Bluetooth drops; never what was said). You choose the app and the recipient; Aside doesn't send it itself. The log is kept on your phone for the last few hours of use and erased by **Delete all**.
- **Google system components.** The first time you start a session, your phone may download Google's speech model, and Gemini Nano may be downloaded or updated by your phone's system. Google's on-device components may report technical information, such as whether a feature worked, under [Google's terms](https://policies.google.com/privacy).

We don't use advertising, analytics or tracking. We don't ask you to create an account. We don't sell or share data with anyone. Google processes crash reports and, if you turn it on, Gemini in the cloud, only as our service provider.

## Joining the beta
To join the test you fill in a Google Form with your Google account's email address, your phone model and whether you use glasses. We use it only to add you to the Google Play test, to contact you about the beta, and to know which phones Aside is tested on. The answers are kept in our Google account (Google Forms and Sheets) until the beta ends or you ask us to remove you, and they're never shared or used for anything else. To leave the test, use **Leave the program** on the test link in Google Play and email us to delete your form answers.

## Permissions
- **Microphone:** to transcribe while a session is running, from your phone or your glasses (over Bluetooth). A notification shows whenever it's in use, and the glasses' privacy light comes on.
- **Notifications:** for that notification, and to keep transcribing with the phone locked.

## Other people in the conversation
Aside is for conversations where everyone knows and agrees. The app asks you to confirm that before each session. If you turn on Gemini in the cloud, what others said is sent to Google with the transcript: only use it where they'd be comfortable with that. Recording laws differ by place, and following them is your responsibility.

## Children
Aside isn't directed at children under 13.

## Changes
If this policy changes, we'll update this page and its effective date. Big changes will also be mentioned in [What's new](../changelog/).

## Contact
Questions or requests: [infinitespecs@gmail.com](mailto:infinitespecs@gmail.com)
