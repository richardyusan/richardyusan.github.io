---
layout: single
title: "MultiHero for Android: the 2D Platform Fighter"
seo_title: "MultiHero for Android: 2D Fighting Game APK, Online Play"
description: "MultiHero for Android is a free port of the Blitz3D 2D platform fighting game MultiHero 0.96. APK for Android 8.0+ with touch, gamepad and online play."
permalink: /multihero-android/
author_profile: true
---

MultiHero for Android is a port of MultiHero 0.96, a 2D multiplayer platform fighting game made in Blitz3D by mhman. It runs the original Blitz BASIC source code, translated to C++, on a small native runtime. No game engine is needed.

[Download the APK](https://github.com/richardyusan/multihero-android/releases/latest){: .btn} [Source code on GitHub](https://github.com/richardyusan/multihero-android){: .btn} [Play in the browser](https://richardyusan.github.io/multihero-web/){: .btn}

![MultiHero on Android: a fight on top of a train in Adventure mode, with touch controls beside the picture](/images/multihero-android/gameplay.png){: width="1067" height="480"}

## Features

- Adventure mode, VS mode and Capture the Flag, with CPU opponents, items, unlocks and saves.
- Online VS matches for up to 4 players, in public rooms or private rooms with a code.
- Rollback netcode, so your own buttons respond at once in online matches.
- Touch controls for phones and tablets, with adjustable button size.
- Up to 4 Bluetooth or USB gamepads for local matches. Hardware keyboards work too.
- 12 enemy fighters you can play as, and Bayu, a wind fighter made for this port.

![Online match in MultiHero for Android, with the connection of both players shown below the fight](/images/multihero-android/online-match.png){: width="1067" height="480"}

## Install the APK

You need Android 8.0 or newer, on an arm64-v8a, armeabi-v7a or x86_64 device.

1. Download the APK from the [latest release](https://github.com/richardyusan/multihero-android/releases/latest).
2. Open it and allow the installation from this source.

Install updates the same way. Your saves are kept.

## Play online

Choose **MULTIPLAYER ONLINE** in the main menu, pick one of the 4 servers (Southeast Asia, East Asia, US or Europe), then join a public room or create one with a code. The rooms are shared with the [web version](https://richardyusan.github.io/multihero-web/) and with [MultiHero Online](https://github.com/richardyusan/multihero-online) for Windows and Linux.

![Online lobby of MultiHero for Android with public rooms, room code and server choice](/images/multihero-android/lobby.png){: width="1067" height="480"}

## Known limits

- Online play is VS mode only, and you cannot rejoin a match after leaving it.
- The app must stay in the foreground during an online match.
- The level editor of the original game is not included.

Found a bug? Please [report it on GitHub](https://github.com/richardyusan/multihero-android/issues).

## Credits and license

MultiHero is a game by mhman, who shared the source code of version 0.96. The Android port code is released under the MIT License, and the original game source remains under its author's terms.

This is a non-commercial fan project. Characters, sprites and sounds in the game belong to their respective owners, who are not affiliated with it and do not endorse it.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": ["VideoGame", "MobileApplication"],
  "name": "MultiHero for Android",
  "description": "Android port of MultiHero 0.96, a 2D multiplayer platform fighting game made in Blitz3D by mhman.",
  "applicationCategory": "GameApplication",
  "genre": ["Fighting", "Platform"],
  "gamePlatform": "Android",
  "operatingSystem": "Android 8.0 or later",
  "playMode": ["SinglePlayer", "MultiPlayer"],
  "url": "https://richardyusan.github.io/multihero-android/",
  "downloadUrl": "https://github.com/richardyusan/multihero-android/releases/latest",
  "screenshot": "https://richardyusan.github.io/images/multihero-android/gameplay.png",
  "isAccessibleForFree": true,
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "USD" }
}
</script>
