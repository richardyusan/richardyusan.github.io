---
layout: single
title: "Binance Price Viewer: Live Prices on Windows and Android"
seo_title: "Binance Price Viewer for Windows and Android: Live Prices"
description: "Binance Price Viewer shows live Binance spot and perpetual futures prices on Windows and Android, with favorites and candlestick charts. No account or API key."
permalink: /py-binance-price/
author_profile: true
---

Binance Price Viewer is a small app that shows live Binance spot and perpetual futures prices, with candlestick charts and indicators. It is written in Python and runs on Windows and Android. It only reads public market data, so you need no account or API key, and it never places orders.

[Download for Windows or Android](https://github.com/richardyusan/py-binance-price/releases/latest){: .btn} [Source code on GitHub](https://github.com/richardyusan/py-binance-price){: .btn}

![Binance Price Viewer on Windows, with the last price, 24-hour change, high, low and volume of six coins](/images/py-binance-price/windows-prices.png){: width="932" height="303"}

## Features

- Live prices for your favorite coins: last price, 24-hour change, high, low and volume.
- Spot and perpetual futures in one list. Futures are marked with `PERP:`.
- Candlestick or line charts, from 1 minute to 1 week.
- Indicators: Bollinger Bands, MA, EMA, volume, RSI and MACD.
- Encrypted DNS (DoH and DoT), and HTTP or SOCKS5 proxy settings.
- No network traffic while the app is hidden or paused.

![Chart in Binance Price Viewer for Windows, with Bollinger Bands, moving averages, volume, RSI and MACD](/images/py-binance-price/windows-chart.png){: width="920" height="900"}

## Install on Windows

For Windows 10 and 11. You do not need to install Python.

1. Download `BinancePriceViewer.exe` from the [latest release](https://github.com/richardyusan/py-binance-price/releases/latest).
2. Put it in any folder and run it. Your settings are saved next to it.

The file is not code-signed, so Windows SmartScreen may show a warning. Choose **More info**, then **Run anyway**, or run the app from its source code.

## Install on Android

For Android 7 or newer, on a 64-bit ARM phone.

1. Download the APK, `BinancePrice-<version>-arm64.apk`, from the [latest release](https://github.com/richardyusan/py-binance-price/releases/latest).
2. Open it and allow the installation from this source.

The only permission the app asks for is internet access.

![Watchlist in the Android app, with live prices and small charts](/images/py-binance-price/android-watchlist.png){: width="270" height="585"} ![Candlestick chart in the Android app, with Bollinger Bands and volume](/images/py-binance-price/android-chart.png){: width="270" height="585"}

## Run from source

With Python 3.9 or newer and Tk, the desktop version also runs on macOS and Linux. It uses only the Python standard library, so there is nothing to install with `pip`.

```sh
git clone https://github.com/richardyusan/py-binance-price.git
cd py-binance-price
python3 binance_viewer.py
```

Found a bug? Please [report it on GitHub](https://github.com/richardyusan/py-binance-price/issues).

## Good to know

Prices come from the public Binance API. This is an unofficial app, not made or supported by Binance, and nothing in it is financial advice.

The app is free to download. Its source code is public, but it is not under an open-source license: © 2026 Richard Yusan, all rights reserved.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Binance Price Viewer",
  "description": "Unofficial app that shows live Binance spot and perpetual futures prices with candlestick charts and indicators.",
  "applicationCategory": "FinanceApplication",
  "operatingSystem": "Windows 10, Windows 11, Android 7.0 or later",
  "url": "https://richardyusan.github.io/py-binance-price/",
  "downloadUrl": "https://github.com/richardyusan/py-binance-price/releases/latest",
  "screenshot": "https://richardyusan.github.io/images/py-binance-price/windows-chart.png",
  "author": { "@type": "Person", "name": "Richard Yusan", "url": "https://richardyusan.github.io" },
  "isAccessibleForFree": true,
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "USD" }
}
</script>
