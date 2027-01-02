---
layout: default
---

# Aside beta: tester guide

<div class="download">
  <a class="button" href="https://github.com/infinitespecslabs/aside-beta/releases/latest/download/aside.apk">Download Aside 0.1.0-beta.5</a>
  <small>Android 12 or newer · <a href="changelog/">what's new</a></small>
</div>

Thanks for trying Aside. It turns the conversation around you into live text on your phone, using the microphone in your glasses, or your phone's own microphone if you don't have glasses. It's an early beta, so things will break: that's what we want to find out.

## What you need
- Android phone with **Android 12 or newer**; **Android 16** for the app to notice when you take your glasses off. Phones with an unlocked bootloader aren't supported (Google's speech recognition refuses to run there).
- Optional: glasses (tested with the Warby Parker Reid), already paired with the phone and working for calls. Without glasses, choose **Phone** when you start a session and put the phone on the table between you.
- Wi-Fi or mobile data **the first time** you start a session: the phone may download Google's on-device speech model. After that everything works offline.

## Install
If you were invited to test through Google Play, open the invitation link on your phone and install Aside from the Play Store; Play updates it for you. Otherwise:

1. On your phone, tap **Download** at the top of this page. Your browser saves `aside.apk`; open it from the download notification (or the Files app).
2. If Android asks, allow your browser (or Files) to **install unknown apps**, then go back and open the file again.
3. Google Play Protect may warn that the app is from an unknown developer. Tap **More details → Install anyway**. (It's unknown because it isn't on the Play Store yet.)
4. Open **Aside** from your app list.

Updates: come back to this page; **Download** always gets the newest build. Install it the same way, over the top: your saved transcripts stay. [What's new](changelog/) says what changed.

## Your first session
1. Put the glasses on (or skip this and use the phone's microphone).
2. Tap **Start session**. Allow the **microphone** and **notifications** when asked.
3. On *Start transcribing?*, choose **Glasses** (or **Phone**), tick **Everyone here knows and agrees**, and tap **Start**.
4. **Say it out loud** before you start, every time, for example: *"I've got live captions running on my glasses; is that OK?"* (or "on my phone") Only record people who agree.
5. Talk normally. Lines appear on the phone a moment after each sentence. You can lock the phone and put it in your pocket: transcription carries on.
6. Tap **End session** when you're done. The transcript is saved under **History**.
7. Open it in History: with Aside open, the phone writes a **Summary** in about half a minute. Tap a point to see where it was said in the **Transcript**.
8. Use the **Ask** tab to ask about the conversation ("What did we decide?"). Answers show the times they're based on; tap one to check the line.

## Good to know
- **Your conversations stay on your phone.** Audio is never saved; only the text is kept, on this phone. If the app crashes, it sends a crash report to Google (Firebase Crashlytics) so we can fix it: what went wrong in the code and your phone model, never anything that was said. Delete a transcript in History (open it → Delete), or everything with **Delete all**.
- Take the glasses off and the session **pauses**; put them back on and it **resumes** (Android 16). If Bluetooth drops, you'll see **Reconnecting** until the glasses are back.
- Greyed, underlined lines are ones the recogniser wasn't sure of.
- Everyone is labelled "Speaker" for now: telling voices apart comes later. English only.
- In a noisy room (music, games, clatter) lines can arrive a few seconds late. Tell us when it happens.
- If you scroll back to read, the transcript stops following; tap **Jump to latest** to catch up.
- **Search** at the top of History finds words in all your transcripts. **Add…** under a next step sends it to your calendar or a task app; nothing leaves the phone unless you choose an app.
- **Summaries and answers** are written on your phone by Google's Gemini Nano, only while Aside is open. If your phone doesn't have Gemini Nano, you can choose Gemini in the cloud instead (see below). They can miss things or get them wrong: check before relying on one, and tell us when one is off. The first time, your phone may need to download Gemini Nano: keep Aside open on Wi-Fi until the summary appears.

## If your phone doesn't offer Gemini Nano
The Summary tab says "This phone doesn't offer Gemini Nano", and the **Ask** tab says the same.

**Use Gemini in the cloud.** Tap **Use the cloud…** (or open **⋮ → Settings**) and choose **In the cloud when this phone can't**. Aside asks first, because the session's transcript, including what others said, is then sent to Google's Gemini to write the summary or answer. Google doesn't train on it and deletes it after 55 days; we never see it. The summary says "Written by Gemini in the cloud". It needs an internet connection and works on the Play Store version of Aside (the version from this site may not be allowed to use it). You can switch back to **On this phone only** any time.

**Or check whether your phone can get Gemini Nano.** It's part of Android on recent phones (for example Pixel 9 and later, Galaxy S25 and later, recent foldables, and recent OnePlus, Xiaomi, OPPO, vivo and Honor flagships). It isn't an app you can install. Google keeps the full list on its [ML Kit page](https://developers.google.com/ml-kit/genai), under "Custom generation and agent device support". If your phone is on that list:
1. In the Play Store, search for **Android AICore** and **Private Compute Services**, and update both if offered.
2. Install any **Google Play system update** (Settings → Security & privacy → System & updates).
3. Restart the phone, leave it on Wi-Fi for a while, then open the session in History again.

If your phone isn't on the list, it won't get Gemini Nano; use the cloud option above, or carry on without summaries (transcription is unaffected). Either way, tell us your phone model.

## What we'd love to try
Over a week or so, about **five real conversations** (a meal, a call on speaker, a walk with a friend, a noisy place), and at least once:
- take the glasses off for half a minute in the middle, then put them back on;
- leave the phone locked in your pocket for the whole conversation;
- read a summary right after a conversation and tell us what it got right and what it missed;
- ask a few questions about a conversation, including one it can't answer, and tell us how the answers did.

## What to send back
Tap **⋮ → Send feedback** at the top right of the app, write a few lines, and tap **Send…** to send it by Messages, email or any app you like. Leave **Attach diagnostics** ticked: it adds timings and counts from your recent sessions (when lines arrived, glasses on and off, Bluetooth drops), never what was said, and it shows us what went wrong much faster.

A few lines after each conversation is perfect:
1. Where it was and roughly how long.
2. How much of the conversation ended up in the transcript (all, most, about half, little).
3. Anything wrong: missing lines, long delays, the app stopping, a pause that didn't resume.
4. How it felt to use socially: did saying the consent line work? Did anyone mind?

Please **don't send transcripts** of other people's conversations. Describe the problem instead ("it missed everything my friend said after the waiter came").

## Removing the app
Long-press Aside → **Uninstall**. This deletes all its transcripts.
