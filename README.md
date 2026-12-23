<p align="center"><img src="docs/store/graphics/feature-en.png" width="720" alt="AnyWeather: several forecasts, one clear answer for your day"></p>

<h1 align="center">AnyWeather</h1>

<p align="center"><b>Several forecasts, one clear answer for your day.</b><br>A free weather app for Android and the web, in English and Hebrew.</p>

<p align="center">
  <a href="https://github.com/solvaris-studio/anyweather/releases/latest"><img src="https://img.shields.io/badge/Download-Android_APK-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download the Android APK"></a>
</p>

<p align="center">
  <a href="https://github.com/solvaris-studio/anyweather/releases"><img src="https://img.shields.io/github/v/release/solvaris-studio/anyweather?label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Kotlin-Multiplatform-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin Multiplatform">
  <img src="https://img.shields.io/badge/languages-English%20%7C%20Hebrew-4C8DF6" alt="English and Hebrew">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="Apache 2.0 license"></a>
</p>

<p align="center"><b>English</b> · <a href="README.he.md">עברית</a></p>

<p align="center">
  <img src="docs/store/screenshots/en-1-home.png" width="23%" alt="Home screen: the weather now and advice for the day">
  <img src="docs/store/screenshots/en-2-day.png" width="23%" alt="The next 48 hours and how much the models agree">
  <img src="docs/store/screenshots/en-3-compare.png" width="23%" alt="Four weather models on one chart">
  <img src="docs/store/screenshots/en-4-week.png" width="23%" alt="The next 10 days">
</p>

## What it does

- **Answers, not only numbers.** What to wear, whether to take an umbrella, a good hour for a walk or a run, and whether laundry will dry outside.
- **Four weather models side by side** (ECMWF, ICON, GFS and UKMO), with a plain line on how much they agree. When they do not, you see it.
- **Now, 48 hours and 10 days**, for the places you save.
- **Air quality, dust and UV.**
- **Shabbat and holiday times** in Israel.
- **Works offline** with the last forecast it loaded.
- **English and Hebrew**, with a full right-to-left layout.

> **Still in development.** Official warnings of the Israel Meteorological Service are built but not switched on yet, so this app shows no warnings. For warnings, use the official service.

## Install

Download the APK from the [latest release](https://github.com/solvaris-studio/anyweather/releases/latest) and open it on an Android phone. Android asks you to allow an installation from outside a store. `SHA256SUMS.txt` next to it lets you check the file.

## Build

You need JDK 21 and the Android SDK with platform 37.

```bash
./gradlew :shared:testAndroidHostTest :androidApp:assembleDebug :webApp:wasmJsBrowserDistribution
```

The web build is written to `webApp/build/dist/wasmJs/productionExecutable`.

- What comes next: [ROADMAP.md](ROADMAP.md). What changed: [CHANGELOG.md](CHANGELOG.md).
- Pictures, fonts and their licenses: [ASSETS.md](ASSETS.md).

AnyWeather is built with the help of AI and reviewed by the developer.

## License

[Apache License 2.0](LICENSE). The fonts have their own licenses, listed in [ASSETS.md](ASSETS.md).

<!-- solvaris-links:start -->

---

<p align="center">
  <b>Made by Solvaris</b><br>
  <a href="https://solvaris-website.pages.dev/projects/anyweather/">Project page</a> · <a href="https://solvaris-website.pages.dev/">More apps, games and extensions</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/@solvaris-studio"><img src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&amp;logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/sol.varis/"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&amp;logoColor=white" alt="Instagram"></a>
  <a href="https://www.tiktok.com/@solvaris1"><img src="https://img.shields.io/badge/TikTok-000000?logo=tiktok&amp;logoColor=white" alt="TikTok"></a>
</p>

<p align="center">
  This project is free. If it helps you, you can support its development:
</p>

<p align="center">
  <a href="https://ko-fi.com/solvaris1"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://buymeacoffee.com/solvaris"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&amp;logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://www.patreon.com/c/Solvaris"><img src="https://img.shields.io/badge/Patreon-FF424D?logo=patreon&amp;logoColor=white" alt="Patreon"></a>
</p>

<!-- solvaris-links:end -->
