---
permalink: /privacy/
title: Privacy Policy
---

# One Player: Privacy Policy

Last updated: 17 December 2026

One Player is a video player for iPhone, Mac and LG TVs. It plays live TV, movies and series from a TV service
that you already have, using the server address, username and password that your service gave you.
This policy explains what happens to your information when you use the app.

## The short version

- **We do not collect any data.** The developer of One Player has no servers, no accounts, no analytics
  and no tracking. Nothing you do in the app is sent to the developer.
- **Your sign-in details stay on your device.** Your server address, username and password are stored on
  the device (in the Keychain on iPhone and Mac, in the app's own storage on an LG TV) and are sent only to
  the server you entered, to sign in and to play its content.
- **Ratings are optional.** If you add your own OMDb key, the app sends the titles of the films and series
  you view or search for to OMDb, to show ratings and the original-language label. Without a key, nothing is
  sent to OMDb.
- **Purchases are handled by Apple.** We never see your payment details. The LG TV app is free and has no
  purchases.

## Information stored on your device

| What | Where | Why |
|---|---|---|
| Server address, username, password | Keychain (iPhone, Mac) or app storage (LG TV), on this device | To sign in to your TV service |
| Your OMDb key (if you add one) | Keychain (iPhone, Mac) or app storage (LG TV), on this device | To look up ratings and original language |
| Favorites, resume points, Continue Watching, settings | App storage, on this device | So the app remembers where you were |
| Resume points for video files you open (file name and size only; iPhone and Mac) | App storage, on this device | To continue where you stopped |

This information never leaves your device except as described below. Deleting the app removes your favorites,
resume points and settings. The Keychain keeps your sign-in details and OMDb key even after the app is deleted
(so they come back if you reinstall): signing out removes your sign-in details, and removing your key in
Settings removes the OMDb key. On an LG TV, deleting the app removes everything it stored, sign-in details included.

## Information sent to other services

- **Your TV service.** To show channels, films and series and to play them, the app connects to the server
  address you entered, and to the image addresses your service lists (channel logos and posters, which can be
  on other hosts), and sends the server your username and password, as your service requires. What your service
  does with that information is covered by its own terms and privacy policy, not this one.
- **OMDb (omdbapi.com), only if you add your own key.** The app sends the title (and, where known, the year)
  of the films and series you view or search for, together with your key, to show ratings and the
  original-language label. OMDb is a separate service
  with its own privacy policy. You can remove your key at any time in Settings.
- **Apple.** The one-time unlock is bought through the App Store. Apple handles the payment and tells the app
  only whether the unlock has been bought. See Apple's privacy policy.
- **The demo.** "Try the demo" plays a few openly licensed films and published test streams from the sites
  that host them (for example the Blender Foundation and Apple's streaming examples). As with any web
  request, those sites can see your device's IP address. The demo never contacts any TV service.

## Fill in from phone (LG TV)

Typing on a TV remote is slow, so on an LG TV you can choose **Fill in from phone** and scan the QR code with
your phone instead. While that screen is open, the app on the TV runs a small web page on your home network
(on a port between 8790 and 8799). The QR code holds that page's address with a one-time code, so only a phone
that scanned it can send anything. What you type on the phone goes straight to your TV over your home network,
never through the internet or the developer. The page stops when you finish, when you close the screen, or
after 10 minutes. Nothing is logged.

## Your own video files

On iPhone and Mac, when you open a video file from the Files app or Finder, One Player reads it only to play it. The file is
never uploaded or copied anywhere.

## What we do not do

- No advertising, no tracking, no analytics, no crash reporting to the developer.
- No accounts with the developer.
- No selling or sharing of data, because we have none.

## Debug log

Settings → Help → Debug log (on an LG TV: Settings → Diagnostics → Debug log) keeps a short record of recent connection steps on your device, to help if
something goes wrong. Your password is never written to it. It is kept in memory only and is not sent anywhere
unless you choose to copy it and send it to us yourself. On an LG TV it is only shown on the screen.

## Children

One Player does not collect information from anyone, including children.

## Changes

If this policy changes, the new version will be posted on this page with a new date.

## Contact

Questions about privacy: see the support page, https://kmdee8.github.io/oneplayer-site/support/ (also linked in the
app under Settings → About → Support).
