<p align="center">
  <img src="https://github.com/lambiengcode/waterbus/blob/main/assets/images/img_app_logo.png?raw=true" width="180px" height=auto alt="Computador"/>
</p>

<h1 align="center"><a href="https://docs.waterbus.tech">Waterbus</a></h1>
<h3 align="center">Online Meeting App using Flutter and WebRTC SFU (Selective Forwarding Unit)</h3>
<p align="center">
  🤙 This is an Online Meeting App that utilizes Flutter and WebRTC technologies to provide users with a platform to conduct virtual meetings, conferences, and webinars. The app is built to provide seamless audio and video communication, as well as screen sharing, chat functionality, and file sharing.
</p>
<div class="badges" align="center">
<p><a href="https://codecov.io/gh/lambiengcode/waterbus"><img src="https://codecov.io/gh/lambiengcode/waterbus/branch/main/graph/badge.svg?token=7KEMH26LHZ" alt="codecov"></a><a href="https://www.codefactor.io/repository/github/lambiengcode/waterbus"><img src="https://www.codefactor.io/repository/github/lambiengcode/waterbus/badge" alt="CodeFactor"></a><a href="https://sonarcloud.io/summary/new_code?id=lambiengcode_waterbus"><img src="https://sonarcloud.io/api/project_badges/measure?project=lambiengcode_waterbus&amp;metric=alert_status" alt="Quality Gate Status"></a><img src="https://img.shields.io/github/actions/workflow/status/lambiengcode/waterbus/ci.yml" alt="GitHub Workflow Status (with event)"><img src="https://img.shields.io/github/issues/lambiengcode/waterbus" alt="GitHub issues"><a href="https://chromium.googlesource.com/external/webrtc/+/branch-heads/6099"><img src="https://img.shields.io/badge/libwebrtc-122.6261.01-yellow.svg" alt="libwebrtc"></a><img src="https://img.shields.io/cocoapods/v/KaiRTC" alt="Cocoapods Version">
<a href="https://twitter.com/lambiengcode"><img src="https://img.shields.io/twitter/follow/waterbus.tech?style=social" alt="Twitter Follow"></a><a href="https://github.com/lambiengcode"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat&amp;logo=github" alt="PRs Welcome"></a></p>
</div>

<p align="center">
  <a href="https://docs.waterbus.tech">Website</a> &bull;
  <a href="https://github.com/lambiengcode/waterbus/wiki">Wiki</a> &bull;
  <a href="https://github.com/lambiengcode/waterbus/blob/main/LICENSE">License</a>
</p>

<picture>
   <source width="100%" alt="lambiengcode" media="(prefers-color-scheme: dark)" srcset="https://github.com/lambiengcode/waterbus/blob/main/screenshots/banner-dark.png">
   <img width="100%" alt="lambiengcode" src="https://github.com/lambiengcode/waterbus/blob/main/screenshots/banner.png">
</picture>

<h3 align="center">👉 The Virtual Background feature supports both Android and iOS</h3>
<br/>
<div align="center">
<p><a href="https://youtube.com/shorts/Ms4avix05uY"><img src="https://ytcards.demolab.com/?id=Ms4avix05uY&amp;title=Virtual%20Background%20on%20iOS%20%28VisionKit%20for%20Person%20segment%29&amp;lang=en&amp;timestamp=1709774408&amp;background_color=%230d1117&amp;title_color=%23ffffff&amp;stats_color=%23dedede&amp;max_title_lines=2&amp;width=250&amp;border_radius=10&amp;duration=21" alt="Virtual Background on iOS (VisionKit for Person segment)" title="Virtual Background on iOS (VisionKit for Person segment"></a>
<a href="https://youtube.com/shorts/PDIDbVoHT5o"><img src="https://ytcards.demolab.com/?id=PDIDbVoHT5o&amp;title=Virtual%20Background%20on%20Android%20%28Mediapipe%20for%20Image%20segment%29&amp;lang=en&amp;timestamp=1709774408&amp;background_color=%230d1117&amp;title_color=%23ffffff&amp;stats_color=%23dedede&amp;max_title_lines=2&amp;width=250&amp;border_radius=10&amp;duration=27" alt="Virtual Background on Android (Mediapipe for Image segment)" title="Virtual Background on Android (Mediapipe for Image segment"></a></p>
</div>

### ⚡ Current supported features

| Feature | Subscribe/Publish | Screen Sharing | Picture in Picture | Virtual Background | End to End Encryption | Record Media |
| :-----: | :---------------: | :------------: | :----------------: | :----------------: | :-------------------: | :----------: |
|   iOS   |        🟢         |       🟢       |         🟢         |         🟢         |          🟢           |      🟡      |
| Android |        🟢         |       🟢       |         🟢         |         🟢         |          🟢           |      🟡      |

### 💥 Codec supported
| Codec | VP8 | VP9 | H264 | H265 | AV1 |
| :-----: | :---------------: | :------------: | :------------: | :----------------: | :--------------------------------: |
|   iOS   |        🟢         |       🟢       |       🟢       |         🟢         |         🟢         |
| Android |        🟢         |       🟢       |       🟢       |         🟢         |         🟢         |

🟢 = Available

🟡 = Coming soon (Work in progress)

🔴 = Not currently available (Possibly in the future)

> [!NOTE]  
> - `AV1` supported on iOS 14 and above, Android 14 and above.
> - `E2EE` only supported `H264`, `VP8` and `VP9`
> - Video codec Android supported: Check at [Google Site](https://developer.android.com/guide/topics/media/platform/supported-formats#video-codecs)

> [!WARNING]  
> `Virtual Background` is still in beta so it will not be stable. It is developed using [MediaPipe](https://developers.google.com/mediapipe) for `Android` and [VisionKit](https://developer.apple.com/documentation/vision/vngeneratepersoninstancemaskrequest) for `iOS`

<details>
<summary> 🖼️ Online Meeting Diagram</summary>

[![Diagram](./screenshots/waterbus-diagram-dark.png)](https://docs.waterbus.tech#gh-dark-mode-only)
[![Diagram](./screenshots/waterbus-diagram.png)](https://docs.waterbus.tech#gh-light-mode-only)

</details>

<details>
<summary> 📂 Repository Structure</summary>

```sh
└── waterbus/
    ├── .githooks/
    │   ├── pre-commit
    │   └── pre-push
    ├── .github/
    │   ├── FUNDING.yml
    │   ├── ISSUE_TEMPLATE/
    │   ├── dependabot.yml
    │   └── workflows/
    │       ├── ci.yml
    │       └── release.yml
    ├── .metadata
    ├── analysis_options.yaml
    ├── android/
    │   ├── app/
    │   │   ├── build.gradle
    │   │   ├── google-services.json
    │   │   ├── proguard-rules.pro
    │   │   └── src/
    │   ├── build.gradle
    │   ├── gradle/
    │   │   └── wrapper/
    │   └── settings.gradle
    ├── benchmark/
    │   ├── benchmark.txt
    │   └── plot_benchmark_results.gp
    ├── codecov.yml
    ├── ios/
    │   ├── BroadcastAppGroup/
    │   │   └── BroadcastAppGroupHandler.swift
    │   ├── BroadcastWaterbus/
    │   │   ├── Atomic.swift
    │   │   ├── BroadcastWaterbus.entitlements
    │   │   ├── DarwinNotificationCenter.swift
    │   │   ├── Info.plist
    │   │   ├── SampleHandler.swift
    │   │   ├── SampleUploader.swift
    │   │   └── SocketConnection.swift
    │   ├── Flutter/
    │   │   ├── AppFrameworkInfo.plist
    │   │   ├── Debug.xcconfig
    │   │   └── Release.xcconfig
    │   ├── Podfile
    │   ├── Podfile.lock
    │   ├── Runner/
    │   │   ├── AppDelegate.swift
    │   │   ├── Assets.xcassets/
    │   │   ├── Base.lproj/
    │   │   ├── GoogleService-Info.plist
    │   │   ├── Info.plist
    │   │   ├── Runner-Bridging-Header.h
    │   │   └── Runner.entitlements
    │   ├── Runner.xcodeproj/
    │   │   ├── project.pbxproj
    │   │   ├── project.xcworkspace/
    │   │   └── xcshareddata/
    │   ├── Runner.xcworkspace/
    │   │   ├── contents.xcworkspacedata
    │   │   └── xcshareddata/
    │   └── clean-pods.sh
    ├── launcher_icon_setup.yaml
    ├── lib/
    │   ├── core/
    │   │   ├── app/
    │   │   ├── constants/
    │   │   ├── error/
    │   │   ├── helpers/
    │   │   ├── injection/
    │   │   ├── navigator/
    │   │   ├── types/
    │   │   ├── usecase/
    │   │   └── utils/
    │   ├── features/
    │   │   ├── app/
    │   │   ├── auth/
    │   │   ├── chats/
    │   │   ├── common/
    │   │   ├── conversation/
    │   │   ├── home/
    │   │   ├── meeting/
    │   │   ├── notifications/
    │   │   ├── profile/
    │   │   ├── schedule/
    │   │   └── settings/
    │   ├── gen/
    │   │   ├── assets.gen.dart
    │   │   └── fonts.gen.dart
    │   └── main.dart
    ├── packages/
    │   ├── auth/
    │   │   ├── .metadata
    │   │   ├── analysis_options.yaml
    │   │   ├── lib/
    │   │   ├── pubspec.yaml
    │   │   └── test/
    │   └── sizer/
    │       ├── .metadata
    │       ├── analysis_options.yaml
    │       ├── lib/
    │       └── pubspec.yaml
    ├── pubspec.lock
    ├── pubspec.yaml
    ├── run.sh
    ├── screenshots/
    ├── splash-setup.yaml
    ├── test/
    │   ├── constants/
    │   │   └── sample_file_path.dart
    │   ├── features/
    │   │   ├── auth/
    │   │   ├── meeting/
    │   │   └── profile/
    │   └── fixtures/
    │       ├── auth/
    │       ├── fixture_reader.dart
    │       └── meeting/

```