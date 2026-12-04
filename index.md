---
title: Marker privacy note
---

_For friends trying Marker through TestFlight · updated 2026-12-04 · a fuller policy comes before any App Store release_

Marker is a small, personal app run by the friend who invited you. This page says, in plain words, what it keeps, where, and who can see it.

## What Marker keeps
- **Your recordings** (the audio), when you press record. It never listens otherwise.
- **The transcript**: the words from each recording. Your iPhone transcribes them itself.
- **Where and when** you recorded: the time, your time zone, and your location at that moment, if you allowed location, plus the name of the place nearby, which Apple Maps looks up.
- **What Marker works out from each note**: a summary, reminders, places, people and things you mentioned, and the occasional question it asks you to confirm.
- **Your questions in Ask**, with the answers and which notes they cited, so problems can be fixed.
- **Your email address**, to sign you in. No password.

Marker itself has no ads, no tracking and no analytics, and it never sells or shares your data for marketing.

## Where it lives
- **On your iPhone:** everything, so Marker works offline.
- **In Marker's cloud (Supabase, hosted on Amazon Web Services):** your notes, transcripts and what Marker works out from them. Also your recordings, unless you turn on **Settings → Keep audio on this iPhone only**.
- **Anthropic (the company behind Claude):** Marker sends the **text** of each note to Claude to organize it, and sends your questions with matching notes to answer them. It never sends audio. Under Anthropic's commercial terms, this data isn't used to train its models and is kept only for a limited time (see [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy)).
- **Apple Maps:** to name the place you're at, your iPhone sends your location to Apple Maps, along with anything you type when you correct a place. See [Apple's privacy policy](https://www.apple.com/legal/privacy/).
- **TestFlight (Apple):** you install Marker through Apple's TestFlight app. Apple shares with the friend who runs Marker your name and email if you were invited by email, how many times you installed and opened Marker, crash reports, and anything you send with TestFlight's feedback (screenshots, comments, your iPhone model and iOS version). See [Apple's TestFlight terms](https://www.apple.com/legal/internet-services/itunes/testflight/).
- **Sign-in emails** with your code go out through an email service (the friend's Gmail today), which sees your email address.
- **Backups:** an encrypted copy of the cloud database, made weekly and kept for 90 days, so a mistake can be undone.

## Who can see it
- **You.** The app and the cloud check every request, so other people using Marker can never see your notes, even by mistake. This is tested automatically.
- **The friend who runs Marker** has administrator access to the cloud database, as anyone running an app does. They won't read your notes. If that doesn't sit right, keep audio on your iPhone only, or don't use Marker for anything sensitive.
- Supabase and Anthropic process the data only to run the service.

## Limits
Each person can have up to 50 notes organized and ask 30 questions a day. This keeps costs in check. Recording is never limited.

## Deleting everything
**Settings → Delete my account** deletes everything in one go:
- your notes, recordings, reminders and questions, on your iPhone and in Marker's cloud
- your sign-in

It can't be undone. Copies inside the encrypted backups are erased as those backups expire, within 90 days. To delete a single note, open it and choose **Delete note**.

## Questions
Ask the friend who invited you. They can also delete your account for you.
