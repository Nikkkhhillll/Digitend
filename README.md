# Digitend

An Android application project with login functionality and QR code scanning capabilities.

## 📱 Overview

Digitend Demo is a multi-module Android application that demonstrates:

- User authentication and login functionality
- Welcome screen experience
- QR code scanning features (via separate module)
- Modern Android development practices with ViewBinding

## 🏗️ Project Structure

```
Digitend_Demo/
├── app/                    # Main application module
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/login/digitend_demo/
│   │   │   ├── res/        # Resources (layouts, drawables, etc.)
│   │   │   └── AndroidManifest.xml
│   │   ├── androidTest/    # Instrumented tests
│   │   └── test/           # Unit tests
│   └── build.gradle        # App module build configuration
├── qr/                     # QR code scanning module
│   ├── src/
│   └── build.gradle        # QR module build configuration
├── gradle/                 # Gradle wrapper files
├── build.gradle            # Root build configuration
├── settings.gradle         # Multi-module project settings
└── README.md              # This file
```

## 📋 Features

### Main App Module

- **Login System**: User authentication with LoginActivity
- **Welcome Screen**: Onboarding experience via WelcomeActivity
- **Main Activity**: Entry point and home screen
- **Material Design**: Modern UI with Material Components
- **ViewBinding**: Type-safe view access

### QR Module

- **QR Code Scanning**: Standalone module for QR code functionality
- **Google Play Services Integration**: Wallet API support
- Modular architecture for easy integration

## 🛠️ Technical Specifications

- **Language**: Java
- **Minimum SDK**: API 21 (Android 5.0 Lollipop)
- **Target SDK**: API 32 (Android 12L)
- **Compile SDK**: 32
- **Build System**: Gradle
- **Application ID**:
  - Main App: `com.login.digitend_demo`
  - QR Module: `com.scan.qr`

## 📦 Dependencies

### Main App Dependencies

```gradle
- AndroidX AppCompat: 1.5.1
- Material Components: 1.7.0
- ConstraintLayout: 2.1.4
- AndroidX Annotations: 1.5.0
- Lifecycle (LiveData & ViewModel): 2.5.1
```

### QR Module Dependencies

```gradle
- AndroidX AppCompat: 1.5.1
- Material Components: 1.7.0
- Google Play Services Wallet: 18.1.3
- Lifecycle (LiveData & ViewModel): 2.5.1
```

## 🚀 Getting Started

### Prerequisites

- Android Studio Arctic Fox or later
- JDK 8 or higher
- Android SDK with API 32
- Gradle (wrapper included)

### Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd Digitend_Demo
   ```

2. **Open in Android Studio**

   - Launch Android Studio
   - Select "Open an Existing Project"
   - Navigate to the cloned directory

3. **Sync Gradle**

   - Android Studio will automatically sync Gradle files
   - Or manually: File → Sync Project with Gradle Files

4. **Configure local.properties**
   - Ensure `local.properties` contains your SDK path:
   ```properties
   sdk.dir=C\:\\Users\\YourUsername\\AppData\\Local\\Android\\Sdk
   ```

### Building the Project

**Using Android Studio:**

- Build → Make Project (Ctrl+F9)
- Build → Build Bundle(s) / APK(s) → Build APK(s)

**Using Command Line:**

On Windows:

```bash
gradlew.bat assembleDebug
```

On Linux/Mac:

```bash
./gradlew assembleDebug
```

### Running the App

**From Android Studio:**

- Connect an Android device or start an emulator
- Click Run (Shift+F10) or the green play button

**From Command Line:**

```bash
gradlew.bat installDebug
```

## 🧪 Testing

### Run Unit Tests

```bash
gradlew.bat test
```

### Run Instrumented Tests

```bash
gradlew.bat connectedAndroidTest
```

## 📱 App Components

### Activities

- **MainAc**: Main entry point and launcher activity
- **LoginActivity**: Handles user authentication
- **WelcomeActivity**: Displays welcome/onboarding screen

### Modules

- **app**: Core application with login and main features
- **qr**: Independent QR code scanning functionality

## 🔧 Configuration

### ProGuard

ProGuard rules are configured for release builds:

- `app/proguard-rules.pro`
- `qr/proguard-rules.pro`

Currently, minification is disabled in release builds. Enable by setting:

```gradle
minifyEnabled true
```

### Build Variants

- **Debug**: Development build with debugging enabled
- **Release**: Production build (configure signing in `build.gradle`)


## 🔗 Additional Resources

- [Android Developer Documentation](https://developer.android.com)
- [Material Design Guidelines](https://material.io/design)
- [AndroidX Overview](https://developer.android.com/jetpack/androidx)

---

**Version**: 1.0  

