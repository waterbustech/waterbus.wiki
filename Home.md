<picture>
   <source width="100%" alt="lambiengcode" media="(prefers-color-scheme: dark)" srcset="https://github.com/lambiengcode/waterbus/blob/main/screenshots/banner-dark.png">
   <img width="100%" alt="lambiengcode" src="https://github.com/lambiengcode/waterbus/blob/main/screenshots/banner.png">
</picture>

## Waterbus: Online Meeting App using Flutter and WebRTC SFU (Selective Forwarding Unit)

This is an Online Meeting App that utilizes Flutter and WebRTC technologies to provide users with a platform to conduct virtual meetings, conferences, and webinars. The app is built to provide seamless audio and video communication, as well as screen sharing, chat functionality, and file sharing.

The Waterbus concept has been used for physical transportation, but it can also be applied to online meeting platforms. A virtual Waterbus platform would allow users to travel along a virtual route and stop at designated locations to attend meetings. The platform could also incorporate gamification elements for increased engagement. This approach provides a unique and fun way for remote teams to collaborate while acknowledging the trend of using waterways for transportation.

## Online Meeting Diagram

<picture>
   <source width="100%" alt="lambiengcode" media="(prefers-color-scheme: dark)" srcset="https://github.com/lambiengcode/waterbus/blob/main/screenshots/waterbus-diagram-dark.png?raw=true">
   <img width="100%" alt="lambiengcode" src="https://github.com/lambiengcode/waterbus/blob/main/screenshots/waterbus-diagram.png?raw=true">
</picture>

## 📂 Repository Structure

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