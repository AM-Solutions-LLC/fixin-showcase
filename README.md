<p align="center">
  <img src=".github/assets/banner.svg" width="100%" alt="fixin by AM Solutions. Repair diagnosis from a photo, for cars, boats and homes. On iPhone, iPad, Android, Windows and the web, with on-device ML.">
</p>

<p align="center">
  <a href="https://apps.apple.com/us/app/fixin/id6755448308"><img alt="App Store" src="https://img.shields.io/badge/App_Store-iPhone_%26_iPad-3E48DA?style=flat-square&logo=apple&logoColor=white"></a>
  <a href="https://play.google.com/store/apps/details?id=com.fixin.android"><img alt="Google Play" src="https://img.shields.io/badge/Google_Play-Android-3E48DA?style=flat-square&logo=googleplay&logoColor=white"></a>
  <a href="https://apps.microsoft.com/detail/9P90SG7DLFPH"><img alt="Microsoft Store" src="https://img.shields.io/badge/Microsoft_Store-Windows-3E48DA?style=flat-square"></a>
  <a href="https://ams-fixin.com"><img alt="fixin Web, open beta" src="https://img.shields.io/badge/fixin_Web-open_beta-3E48DA?style=flat-square"></a>
  <a href="https://amsolutions-sea.com/fixin"><img alt="amsolutions-sea.com/fixin" src="https://img.shields.io/badge/website-amsolutions--sea.com-24292F?style=flat-square"></a>
</p>

**fixin** is a repair app for cars, homes and boats. Point it at the problem, or describe it in a few words, and fixin tells you what it's looking at, how sure it is and how serious it is, then walks you through the repair step by step. On phones and computers the diagnosis runs on the device itself, so it works without a connection.

fixin is made in Seattle by [AM Solutions, LLC](https://amsolutions-sea.com). We want repair knowledge to be easier to get for everyone, from experienced DIYers to first-time homeowners.

> [!NOTE]
> This is a presentation repo. fixin's source code is private. This page and the showcases it links to describe what fixin does and how it's built.

## How it works

<p align="center">
  <img src=".github/assets/how-it-works.svg" width="100%" alt="How fixin works. Step 1, snap: point it at the problem, or describe it in a few words. Step 2, see: what it is looking at, how sure it is, and how serious it is. Step 3, fix: a step-by-step repair guide you work through as a checklist.">
</p>

In the phone apps:

- **See how sure it is.** Results say *Strong*, *Possible* or *Low match* instead of a raw percentage, and show the alternatives when the top answer is close to the next one.
- **Know when to stop.** If a fault can be dangerous, the result opens with a safety warning.
- **Keep track.** History, projects and repair worksheets keep a job together from the first photo to the finished repair.

## One product, four apps

| App | Runs on | Get it | Showcase |
| --- | --- | --- | --- |
| **fixin** | iPhone and iPad | [App Store](https://apps.apple.com/us/app/fixin/id6755448308) | [fixin-ios-showcase](https://github.com/AM-Solutions-LLC/fixin-ios-showcase) |
| **fixin** | Android | [Google Play](https://play.google.com/store/apps/details?id=com.fixin.android) | [fixin-android-showcase](https://github.com/AM-Solutions-LLC/fixin-android-showcase) |
| **fixin Core** | Windows 10 and 11 | [Microsoft Store](https://apps.microsoft.com/detail/9P90SG7DLFPH), free early release | [fixin-core-showcase](https://github.com/AM-Solutions-LLC/fixin-core-showcase) |
| **fixin Web** | Any modern browser | [ams-fixin.com](https://ams-fixin.com), open beta | [fixin-web-showcase](https://github.com/AM-Solutions-LLC/fixin-web-showcase) |

Each app is written for its platform: Swift and SwiftUI on iPhone and iPad, Flutter on Android, React in the browser. The iPhone and Android apps share no code, and features are ported between them by hand. fixin Core for Windows builds on the Android app's Dart code with a desktop shell of its own.

## How it fits together

<p align="center">
  <img src=".github/assets/architecture.svg" width="100%" alt="Architecture diagram. On your device: a photo or description goes to the diagnosis engine, which runs on the device on iPhone, iPad, Android and Windows, and on fixin's server for fixin Web. The result gives a match strength, safety warnings and a repair guide. fixin's services: engine updates deliver new engines between app releases from a signed catalog, and the fixin API handles accounts, plans, backups and fixbot. Behind the scenes, the admin tools publish engines and manage plans.">
</p>

## The engines

<p align="center">
  <img src=".github/assets/engines.svg" width="100%" alt="fixin diagnosis engines, oldest to newest: Ruby 3.9, Sapphire 4.3 and 4.8, Emerald 5.0 and 5.3, and Amethyst 6.0, the engine shipping now.">
</p>

fixin's diagnosis comes from its own engines, and each generation is named after a gem. The number is the release. **Amethyst 6.0** is the newest. More in [fixin-engines-showcase](https://github.com/AM-Solutions-LLC/fixin-engines-showcase).

## Engineering highlights

- **The diagnosis runs on the device.** Core ML on iPhone and iPad and TensorFlow Lite on Android and Windows, so a diagnosis needs no connection.
- **One network replaced 118 models.** fixin's first engine was a cascade of 118 small classifiers. The next generation replaced it with a single MobileViTv2 network with 117 output heads, which beat the cascade at every level and cut the download from about 330 MB to about 42 MB.
- **Confidence that means something.** Each output head has its own temperature, fitted on held-out photos, so the match strength a result shows reflects how often results like it are right.
- **Engines ship between app releases.** New engines are listed in a signed catalog with a SHA-256 for every file, so they can reach devices without a store update. The public catalogs live in [fixin-model-updates](https://github.com/MatthewMcLellan/fixin-model-updates).
- **An App Clip under 15 MB.** On iPhone, an App Clip runs the full on-device engine in 11.4 MB: one photo, no account, nothing uploaded.

## Behind the scenes

| | |
| --- | --- |
| [fixin-admin-showcase](https://github.com/AM-Solutions-LLC/fixin-admin-showcase) | The internal tools for engines, repair guides, accounts and messages |
| [fixin-simulators-showcase](https://github.com/AM-Solutions-LLC/fixin-simulators-showcase) | A software car for testing fixin's OBD-II support at a desk |
| [fixin-releases](https://github.com/MatthewMcLellan/fixin-releases) and [fixin-Android-Release](https://github.com/AM-Solutions-LLC/fixin-Android-Release) | Signed Android APKs, for phones without Google Play |

## Tech stack

<p align="center">
  <img src=".github/assets/stack.svg" width="100%" alt="Tech stack: Swift, Flutter, Dart, TypeScript, React, Next.js, Python, PyTorch, TensorFlow, NumPy, PostgreSQL, AWS, Netlify, Cloudflare, Nginx">
</p>

## About AM Solutions

AM Solutions, LLC is a software company in Seattle, founded by [Matt McLellan](https://github.com/MatthewMcLellan). It builds fixin end to end: the apps, the engines, the server they share and the website.

- Website: [amsolutions-sea.com](https://amsolutions-sea.com)
- Support: [help@fixin-support.com](mailto:help@fixin-support.com)

---

<sub><b>Stop guessing. Start fixin.</b> © 2026 AM Solutions, LLC, Seattle, WA. All rights reserved. fixin's source code is not public, and the text and images in this repository may not be reused without permission; see <a href="LICENSE">LICENSE</a>.</sub>
