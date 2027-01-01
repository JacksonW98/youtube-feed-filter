# Privacy policy

**Recommendation Frequency Blocker for YouTube™**
Last updated: 30 December 2026

This extension stores its data only in your browser. It does not send any data
to the developer or anyone else, makes no network requests of its own, and
contains no analytics, advertising or tracking.

## What it reads

On the YouTube home feed, the extension reads the video IDs, video titles,
channel IDs and channel names of the recommendations shown. It needs these to
count repeat recommendations and to show its controls. The extension's script
loads on every YouTube page so that it can tell when you return to the home
feed, but it does not count or hide videos anywhere else.

## What it stores

The following is kept in Chrome's local extension storage on your device:

- For each video counted: its ID, how many times it has appeared in your home
  feed, and when that count was last updated.
- The IDs and names of videos and channels you add to the allowlist.
- Your settings: hide threshold, decay period, and pause switches.

## How it is used

This data is used only to hide repeated recommendations, show how often you
have seen a video, and remember your choices. It is never sold, transferred or
shared, and the developer has no access to it.

The use of information received from Google APIs will adhere to the Chrome Web
Store User Data Policy, including the Limited Use requirements.

## Your control over it

- **Clear video counts** in the popup deletes all recorded counts.
- The allowlist page removes individual entries or resets each list.
- **Export data** saves a copy to a file on your device, only when you choose
  it. That file is yours to manage; the extension does not upload it.
- Uninstalling the extension deletes everything it stored in Chrome. Any
  backup files you exported stay where you saved them.

Otherwise, stored data is kept until you delete it. If you turn on decay,
counts also reduce over time.

## Changes and contact

Changes to this policy will be published on this page with a new date.
For questions, open an issue at
<https://github.com/JacksonW98/youtube-feed-filter/issues>. Issues are public,
so please don't include personal information.

YouTube is a trademark of Google LLC. This extension is not affiliated with or
endorsed by Google.
