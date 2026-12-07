---
title: Marker privacy note
---

_For friends trying Marker through TestFlight · updated 2026-12-06 · a fuller policy comes before any App Store release_

Marker is a small, personal app run by the friend who invited you. This page says, in plain words, what it keeps, where, and who can see it.

## What Marker keeps
- **Your recordings** (the audio), when you press record. It never listens otherwise.
- **The transcript**: the words from each recording. Your iPhone transcribes them itself.
- **Where and when** you recorded: the time, your time zone, and your location at that moment, if you allowed location, plus the name of the place nearby, which Apple Maps looks up.
- **What Marker works out from each note**: a summary, reminders, places, people and things you mentioned, and the occasional question it asks you to confirm.
- **Suggestions**: up to 3 a week, picked from places in your notes, and what you did with them (Remind me, Later, Not interested), so Marker doesn't repeat itself. Turn them off in **Settings → Suggestions**; Marker then stops making them.
- **Your questions in Ask**, with the answers and which notes they cited, so problems can be fixed.
- **Your email address**, to sign you in with an emailed code. Nobody sets or knows a password for your account (one review account for Apple has one).
- **Your answer to "Marker uses Claude"**, on your iPhone, for your account, so it isn't asked again (someone else signing in on the same iPhone is asked for theirs).

Marker itself has no ads, no tracking and no analytics, and it never sells or shares your data for marketing.

## Where it lives
- **On your iPhone:** everything, so Marker works offline.
- **In Marker's cloud (Supabase, hosted on Amazon Web Services):** your notes, transcripts and what Marker works out from them. Also your recordings, unless you turn on **Settings → Keep audio on this iPhone only**.
- **Anthropic (the company behind Claude), only once you allow it:** after you sign in, Marker asks before anything goes to Claude. If you tap **Turn on Claude**, Marker sends Claude:
  - to organize each note: its words (the transcript), when you recorded it and in which time zone, and where you were: a rough area name, nearby places with their addresses and positions, and how far you were from each;
  - to answer a question in Ask: your question, the date and time, and the notes that match it (their words, and what Marker has worked out from them: summaries, places, reminders);
  - once a week, to pick suggestions: excerpts of up to 15 notes that name places, roughly where they were, and how you felt about earlier suggestions and what you did with them.

  Turning it on also keeps your notes, and your recordings unless **Keep audio on this iPhone only** is on, in Marker's cloud (Supabase, above).

  It never sends audio. Under Anthropic's commercial terms, this data isn't used to train its models and is kept only for a limited time (see [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy)).
  If you tap **Not now**, or later turn it off in **Settings → Claude**, your notes stay on your iPhone: you can still record and read them, but they aren't organized and Ask is off. Nothing new is uploaded until you turn it on. Turning it off also turns off suggestions. What's already in Marker's cloud stays there until you delete it or your account. Notes that reached the cloud before you said no may still be organized there (a note waiting to be organized, or one Marker reprocesses), and after a reinstall or on a new iPhone, Not now can't turn off suggestions until you turn Claude on and off again or delete your account. Playing a recording that's only in the cloud still downloads it.
- **Apple Maps:** to name the place you're at, your iPhone sends your location to Apple Maps, along with anything you type when you correct a place. To show a suggestion's **Open in Maps**, **Call** and **Website**, it sends Apple Maps the place's name and where that note was recorded. See [Apple's privacy policy](https://www.apple.com/legal/privacy/).
- **TestFlight (Apple):** you install Marker through Apple's TestFlight app. Apple shares with the friend who runs Marker your name and email if you were invited by email, how many times you installed and opened Marker, crash reports, and anything you send with TestFlight's feedback (screenshots, comments, your iPhone model and iOS version). See [Apple's TestFlight terms](https://www.apple.com/legal/internet-services/itunes/testflight/).
- **Sign-in emails** with your code go out through an email service (the friend's Gmail today), which sees your email address.
- **Backups:** an encrypted copy of the cloud database, made weekly and kept for 90 days, so a mistake can be undone.

## Who can see it
- **You.** The app and the cloud check every request, so other people using Marker can never see your notes, even by mistake. This is tested automatically.
- **The friend who runs Marker** has administrator access to the cloud database, as anyone running an app does. They won't read your notes. If that doesn't sit right, keep audio on your iPhone only, or don't use Marker for anything sensitive.
- Supabase and Anthropic process the data only to run the service (Anthropic only if you turned on Claude).

## Limits
Each person can have up to 50 notes organized and ask 30 questions a day. This keeps costs in check. Recording is never limited.

## Deleting everything
**Settings → Delete my account** deletes everything in one go:
- your notes, recordings, reminders, suggestions and questions, on your iPhone and in Marker's cloud
- your sign-in

It can't be undone. Copies inside the encrypted backups are erased as those backups expire, within 90 days. To delete a single note, open it and choose **Delete note**.

## Questions
Ask the friend who invited you. They can also delete your account for you.
