# 🎥 URL Video Player

A powerful and feature-rich Flutter video player application that handles video URLs with advanced playback controls, deep linking support, and elegant UI design.

# 📋 Project Overview

URL Video Player is a modern Flutter application designed to provide seamless video playback experiences. The app allows users to open video URLs directly through deep links, manage their viewing history, and enjoy a rich set of playback features with an intuitive interface. Built with clean architecture principles and dependency injection, the app ensures maintainability and scalability.

# 🛠️ Tech Stack

**Core Framework**

* Flutter (Dart 3.6+) - Cross-platform mobile development framework
* Material Design - UI components and theming

**State Management & Architecture**

* flutter_bloc - BLoC pattern implementation for state management
* injectable & get_it - Dependency injection
* Clean Architecture - Separation of concerns (Data, Domain, Presentation layers)

**Database & Storage**

* ObjectBox - High-performance local database for video history
* shared_preferences - Local key-value storage for user preferences

**Video & Media**

* video_player - Official Flutter video playback plugin
* video_thumbnail - Generate thumbnails from video files
* cached_network_image - Efficient image loading and caching

**UI & Animations**

* flutter_screenutil - Responsive UI sizing
* awesome_extensions - Enhanced widget extensions
* flutter_bounceable - Smooth bouncing animations
* flutter_svg - SVG rendering

**Deep Linking & Navigation**

* app_links - Handle deep links and universal links

**Ads Integration**

* google_mobile_ads - Google AdMob integration

**Code Generation**

* build_runner - Code generation tool
* injectable_generator - Generate dependency injection code
* objectbox_generator - Generate ObjectBox entity code

# 🏗️ Architecture

The project follows Clean Architecture principles with three distinct layers:

```
lib/
├── core/                      # Core utilities and configurations
│   ├── cubit/                # App-level state management
│   ├── module/               # Dependency injection modules
│   ├── theme/                # App theming
│   └── utils/                # Utility classes
│
├── data/                      # Data layer
│   ├── data_source/          # Data source interfaces
│   └── repo/                 # Repository implementations
│
├── domain/                    # Domain layer (Business logic)
│   ├── entities/             # Business entities
│   ├── repo/                 # Repository contracts
│   └── use_cases/            # Business use cases
│       ├── add_video_to_history_use_case.dart
│       ├── get_all_videos_from_history_use_case.dart
│       ├── get_video_from_history_by_id_use_case.dart
│       ├── remove_video_from_history_use_case.dart
│       └── remove_all_videos_from_history_use_case.dart
│
├── local/                     # Local data management
│   ├── data_source/          # Local data source implementations
│   └── models/               # Local database models
│
└── presentation/              # Presentation layer (UI)
├── home/                 # Home screen
│   ├── view/
│   └── view_model/
├── player/               # Video player screen
│   ├── view/
│   └── view_model/
└── widgets/              # Reusable widgets
```

**Key Architectural Components**

* Use Cases: Encapsulate business logic (add/get/remove video history)
* Repositories: Abstract data sources and provide clean interfaces
* Data Sources: Handle local database operations (ObjectBox)
* ViewModels: Manage UI state using BLoC/Cubit pattern
* Dependency Injection: Automated DI using Injectable + GetIt

# ✨ Features

**Video Playback**

* Stream videos from URLs
* Play/pause controls
* Seek functionality with progress bar
* Fullscreen mode support
* Video loading states

**Deep Linking**

* Open video URLs directly from external sources
* Handle app links and universal links
* Intent handling for Android

**Video History**

* Automatically save watched videos
* Browse viewing history
* Remove individual videos from history
* Clear all history
* Persistent storage using ObjectBox

**UI/UX**

* Modern Material Design interface
* Responsive layouts (ScreenUtil)
* Smooth animations and transitions
* Dark theme support

**Additional Features**

* Video thumbnail generation
* Cached network images
* AdMob integration for monetization
* Shared preferences for user settings

# 📁 Folder Structure

```
url_video_player/
│
├── android/                   # Android platform code
├── lib/
│   ├── core/                 # App core (DI, theme, utils)
│   ├── data/                 # Data layer implementations
│   ├── domain/               # Business logic layer
│   ├── local/                # Local database (ObjectBox)
│   ├── presentation/         # UI layer (screens, widgets)
│   └── main.dart             # App entry point
│
├── assets/                    # fonts, images, icons
└── pubspec.yaml              # Project dependencies
```

# 🚀 How to Run the Project

**Prerequisites**

* Flutter SDK (3.5.4 or higher)
* Dart SDK (3.6 or higher)
* Android Studio (for mobile development)
* Android device/emulator

**Installation Steps**

1. Clone the repository

```
git clone https://github.com/youssefmdev22/url_video_player
cd player
```

2. Install dependencies

```
flutter pub get
```

3. Generate code (for ObjectBox and Injectable)

```
flutter pub run build_runner build --delete-conflicting-outputs
```

4. Run the app

```
flutter run
```

**Build APK (Android)**

```
flutter build apk --release
```

# 📸 Screenshots

| Disclaimer                                                             | Home                                                               | History                                                             |
|------------------------------------------------------------------------|--------------------------------------------------------------------|---------------------------------------------------------------------|
| <img src="screenshots/disclaimer_1.png" alt="Disclaimer" width="200"/> | <img src="screenshots/player_1.png" alt="Disclaimer" width="200"/> | <img src="screenshots/history_1.png" alt="Disclaimer" width="200"/> |

| Delete Feature                                                      | Language Feature                                                             | Privacy Policy                                                             |
|---------------------------------------------------------------------|------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| <img src="screenshots/history_2.png" alt="Disclaimer" width="200"/> | <img src="screenshots/language_feature_1.gif" alt="Disclaimer" width="200"/> | <img src="screenshots/privacy_policy_1.png" alt="Disclaimer" width="200"/> |

| Player                                                             |
|--------------------------------------------------------------------|
| <img src="screenshots/player_2.png" alt="Disclaimer" width="655"/> |

# 🔗 Social Links

* GitHub: [youssefmdev22](https://github.com/youssefmdev22)
* LinkedIn: [youssefmdev](https://www.linkedin.com/in/youssefmdev/)
* Facebook: [youssefmdev](https://www.facebook.com/youssefmdev/)
* Email: [youssefmdev22@gmail.com](mailto:youssefmdev22@gmail.com)
