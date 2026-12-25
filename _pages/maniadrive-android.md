---
layout: single
title: "ManiaDrive for Android: the Acrobatic Racing Game"
seo_title: "ManiaDrive for Android: Free 3D Stunt Racing Game APK"
description: "ManiaDrive for Android is a free port of the open-source 2006 racing game. APK for Android 8.0+ with loops, jumps, story mode, touch and gamepad."
permalink: /maniadrive-android/
author_profile: true
---

ManiaDrive for Android is a port of ManiaDrive 1.2, the free acrobatic racing game released in 2006 by CQFD Corp. Its authors describe it as a clone of Trackmania: short, quick tracks with loops, jumps and turbo pads. The original C source code and game data run on Android with as few changes as possible.

[Download the APK](https://github.com/richardyusan/maniadrive-android/releases/latest){: .btn} [Source code on GitHub](https://github.com/richardyusan/maniadrive-android){: .btn}

![ManiaDrive on Android: a red car drives through a checkpoint on a Pro track](/images/maniadrive-android/driving.jpg){: width="1200" height="540"}

## Features

- Story mode with 17 tracks: 5 for beginners and 12 Pro tracks.
- Your own tracks in the `.mni` format, under **Other tracks**.
- LAN multiplayer, by joining a ManiaDrive server that runs on a PC.
- Touch controls with large areas for steering and pedals.
- Gamepads and hardware keyboards.
- Full screen at the resolution of your phone, up to 1080p, with a lower setting for slow phones.
- The original soundtrack.

![Story mode of ManiaDrive for Android, with the list of beginner and Pro tracks](/images/maniadrive-android/story-mode.jpg){: width="1200" height="540"}

## Install the APK

You need Android 8.0 or newer, on an arm64-v8a, armeabi-v7a or x86_64 device. The APK is about 47 MB.

1. Download the APK from the [latest release](https://github.com/richardyusan/maniadrive-android/releases/latest).
2. Open it and allow the installation from this source. Play Protect may warn about an app it does not know.
3. Start the game. The first start takes a few seconds, because about 56 MB of game data is copied to the storage of the app.

## Controls

| Action | Touch | Gamepad |
|---|---|---|
| Steer | Arrows on the left | Left stick or D-pad |
| Gas | Up arrow on the right | RT or A |
| Brake and reverse | Down arrow on the right | LT or B |
| Restart the track | RESET | X |
| Change the camera | CAM | Y |
| Menu | MENU | Start or Select |

![Touch controls of ManiaDrive for Android: steering on the left, brake and gas on the right](/images/maniadrive-android/touch-controls.jpg){: width="1200" height="540"}

The screenshots were rendered in software on a PC, so their FPS counter does not show the speed on a phone.

## Known limits

- Internet tracks and online high scores are gone, because the original servers were shut down years ago.
- The app cannot host a LAN game. The server has to run on a PC.
- The track editor of the PC version is not included.

Found a bug? Please [report it on GitHub](https://github.com/richardyusan/maniadrive-android/issues).

## Credits and license

ManiaDrive and the Raydium 3D engine were made by Xfennec and the CQFD Corp. / Raydium team. The game, its art and this Android port are free software under the GNU GPL, version 2 or later. The music is under Creative Commons licenses, and the [original README](https://github.com/richardyusan/maniadrive-android/blob/main/docs/ORIGINAL_README.txt) lists the artists.

This port is not affiliated with Trackmania or its makers.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": ["VideoGame", "MobileApplication"],
  "name": "ManiaDrive for Android",
  "description": "Android port of ManiaDrive 1.2, the free acrobatic 3D racing game released in 2006 by CQFD Corp.",
  "applicationCategory": "GameApplication",
  "genre": "Racing",
  "gamePlatform": "Android",
  "operatingSystem": "Android 8.0 or later",
  "playMode": ["SinglePlayer", "MultiPlayer"],
  "url": "https://richardyusan.github.io/maniadrive-android/",
  "downloadUrl": "https://github.com/richardyusan/maniadrive-android/releases/latest",
  "screenshot": "https://richardyusan.github.io/images/maniadrive-android/driving.jpg",
  "license": "https://www.gnu.org/licenses/old-licenses/gpl-2.0.html",
  "isAccessibleForFree": true,
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "USD" }
}
</script>
