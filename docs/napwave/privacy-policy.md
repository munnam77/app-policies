---
layout: default
title: Napwave privacy policy
permalink: /napwave/privacy-policy/
---

# Napwave privacy policy

Effective 30 November 2026. Applies to the Napwave app for Android (package `app.napwave`).

**Short version:** Napwave has no account, analytics or advertising. Your mixes and settings stay on your phone. You can save your own copy as a file you choose. Google Play handles Napwave Plus payments, purchase records and billing diagnostics.

## What Napwave stores, and where

Everything Napwave keeps is stored only on your device:

- your saved mixes (their names, the sounds in them and each sound's level),
- your settings (the look you chose, your fade-out length, whether a shared card carries the "Made with Napwave" line, and the last mix you played),
- a small record of your Napwave Plus subscription, if you have one (see Purchases).

There is no Napwave account, no sign-in and no Napwave server. We cannot see, read or recover your data. To remove it, delete a mix in the app, clear Napwave's storage in Android settings, or uninstall Napwave.

## What Napwave collects and shares

Napwave does not track how you use the app for its own analytics, advertising or attribution, and it has no crash-reporting service. Its own code sends nothing about you to us or to anyone else, and your mixes and settings leave the phone only when you share a card, save a backup file or set up a new phone (see Sharing and Backup). The Play Billing integration collects Napwave Plus purchase history to support your subscription, including the order ID and purchase token. Napwave does not share purchase data with third parties or send it to any server of ours.

## Network use

Napwave's own code does not use the network. Sound plays fully offline. The Google Play Billing library that Napwave includes contacts Google Play to check for existing Napwave Plus purchases when Napwave opens or resumes, even if you use the free app, and to load prices and to process or restore a purchase. If the billing connection fails, the library may send Google information about the failure, along with your device model, Android version and network details. Google uses these diagnostics to understand and improve how billing works. We do not receive this information. This is why the app carries the Android network permissions the library brings with it.

## Permissions

- **Notifications** (Android 13 and later): to show the playback controls and the time left in the notification. Napwave asks once, after you first play a sound. Sound plays without it.
- **Foreground service for media playback**: so sound keeps playing with the screen off.
- **Wake lock**: held only while sound is playing, so playback keeps its schedule with the screen off. Released when you pause or stop.

Napwave does not use the microphone, location, contacts, photos or camera. Napwave requests no broad storage access and uses Android's file picker to access only the backup file you select.

## Backup and moving to a new phone

Napwave does not use Android's automatic cloud backup: your mixes and settings are not uploaded. In Settings, **Back up & restore** lets you save a file with your saved mixes (their names, creation dates, sounds and each sound's level), your fade-out length and your choice about the "Made with Napwave" line. The file holds no purchase data, no look and nothing else from the phone. You choose where it goes with Android's file picker, and Napwave writes directly to it without asking for storage permission. The service you choose may store the file online. Anyone with access to the file can read your mixes. To restore, select the file with the picker; it replaces your saved mixes and those settings. If you set up a new phone with Android's device-to-device transfer, only the database holding your mixes and settings can move across. The cached Plus record and any queued billing diagnostics stay behind. A new phone asks Google Play for your Plus status again.

## Sharing

When you share a mix card, Napwave makes an image of the card and a link, and hands them to the Android share sheet; you choose where they go. Napwave does not send them anywhere itself. What you share goes to the app you pick, which receives the card image, the mix's name and the link; that app's own policy applies from then on. The card image is written to Napwave's private cache, which keeps the latest eight cards until Android or you clear it. The link contains the sounds, their levels and the timer length of the mix, and nothing else.

## Purchases

Napwave Plus is an optional subscription sold through Google Play Billing. Google Play handles payment, billing, renewal and the purchase record under its own terms and privacy policy. Napwave never sees your card or payment details. For a Plus purchase, Google Play Billing returns the product, order ID, purchase token, purchase time and state to Napwave. Napwave passes the token back to the Billing library to acknowledge the purchase when needed, and keeps those details in a private file on your phone so Plus keeps working offline. Napwave never sends them to a server of ours, and the file is not included in any backup or transfer: a new phone asks Google Play again. You can manage or cancel the subscription in Google Play; Napwave's Settings has a shortcut. Clearing Napwave's storage or uninstalling removes the file on your phone; Google keeps its own purchase record under its policy.

## Crash reports

Napwave does not send crash reports. Any crash information stays on your phone. If you have chosen to share usage and diagnostics data with Google in your Android settings, Android and Google Play may collect crash information about apps under Google's own policies; Napwave does not receive or control it.

## Children

Napwave does not knowingly collect personal information from children.

## Not a medical device

Napwave plays sound. It does not diagnose, treat or cure any condition and does not track your sleep. If sleep problems continue, see a professional.

## Changes

If this policy changes, the new version will be published at this address with a new effective date.

## Contact

Questions about this policy: roktimjovan@gmail.com
