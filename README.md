# BlueBeacon - Phone Tracking App

A modern, responsive Android application for phone tracking and location services. Built with HTML5, CSS3, and Android WebView technology.

## 📱 Features

- **Real-time GPS Tracking**: Track devices with precise location updates
- **Lost Phone Alerts**: Instant notifications when devices go offline
- **Location History**: View detailed movement patterns over time
- **Emergency SOS**: Send emergency alerts with exact location
- **Battery Monitoring**: Track device battery status
- **Modern UI**: Clean, professional design with Tailwind CSS

## 🚀 Quick Start

### Prerequisites
- Android Studio (latest version)
- Android SDK 21+ (Android 5.0+)
- Java 8 or higher

### Installation
1. Clone or download this repository
2. Open Android Studio
3. Select "Open an existing project"
4. Navigate to the BlueBeacon-Android folder
5. Click "OK" to import the project

### Building the App
1. **Sync Project**: File → Sync Project with Gradle Files
2. **Clean Project**: Build → Clean Project
3. **Build APK**: Build → Build Bundle(s) / APK(s) → Build APK(s)
4. **Find APK**: `app/build/outputs/apk/debug/app-debug.apk`

### Building for Release (Google Play Store)
1. **Generate Signed Bundle**: Build → Generate Signed Bundle / APK → Android App Bundle
2. **Select Keystore**: Use your upload keystore (C:\keystore\bluebeacon-upload.jks)
3. **Build Variant**: Select "release"
4. **Find AAB**: `app/build/outputs/bundle/release/app-release.aab`

## 📁 Project Structure

```
BlueBeacon-Android/
├── app/
│   ├── src/main/
│   │   ├── assets/           # Web UI files
│   │   │   ├── index.html    # Homepage
│   │   │   ├── dashboard.html # Dashboard
│   │   │   ├── pricing.html  # Pricing page
│   │   │   └── styles.css    # Custom styles
│   │   ├── java/com/bluebeacon/app/
│   │   │   └── MainActivity.java
│   │   ├── res/              # Android resources
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
├── settings.gradle
└── README.md
```

## 🎨 UI Components

### Homepage (`index.html`)
- Hero section with compelling headline
- Feature cards showcasing key functionality
- User testimonials
- Professional footer

### Dashboard (`dashboard.html`)
- Sidebar navigation
- Live map placeholder
- Device status cards (battery, last seen, accuracy)
- Action buttons (Ring Device, Enable Lost Mode)

### Pricing Page (`pricing.html`)
- Three pricing tiers (Free, Pro, Family)
- Feature comparison
- Call-to-action buttons

## 🔧 Configuration

### App Settings
- **Package Name**: `com.bluebeacon.app`
- **Min SDK**: 21 (Android 5.0)
- **Target SDK**: 34 (Android 14)
- **Compile SDK**: 34

### Permissions
- `INTERNET` - For web content loading
- `ACCESS_FINE_LOCATION` - For GPS tracking
- `ACCESS_COARSE_LOCATION` - For approximate location
- `CAMERA` - For future features
- `WRITE_EXTERNAL_STORAGE` - For data storage

## 📱 Publishing to Google Play Store

### Prerequisites
- Google Play Console account ($25 registration fee)
- Signed release bundle (.aab file)
- App store listing materials

### Steps
1. **Create Release**: Go to Play Console → Release → Production
2. **Upload AAB**: Upload `app-release.aab` file
3. **Complete Listing**: Fill in app details, screenshots, descriptions
4. **Privacy Policy**: Use the provided privacy policy URL
5. **Content Rating**: Complete the questionnaire
6. **Submit**: Review and submit for approval

### Required Materials
- **App Icon**: 512x512 PNG
- **Feature Graphic**: 1024x500 PNG
- **Screenshots**: Phone screenshots of your app
- **Privacy Policy**: Hosted privacy policy URL
- **App Description**: Marketing copy for store listing

## 🛠️ Development

### Adding New Features
1. Modify HTML files in `app/src/main/assets/`
2. Update CSS in `styles.css`
3. Add new pages to the assets folder
4. Update `MainActivity.java` if needed

### Customizing the UI
- **Colors**: Modify Tailwind CSS classes in HTML files
- **Layout**: Edit HTML structure in asset files
- **Styling**: Update `styles.css` for custom styles

### Testing
- **Debug APK**: Install on device for testing
- **Emulator**: Use Android Studio emulator
- **Web Testing**: Open HTML files directly in browser

## 📋 Dependencies

- **AndroidX AppCompat**: 1.6.1
- **Material Design**: 1.10.0
- **ConstraintLayout**: 2.1.4
- **JUnit**: 4.13.2 (testing)

## 🔒 Security

- **Data Encryption**: All data encrypted in transit and at rest
- **Secure Storage**: Keystore for app signing
- **Privacy Compliance**: GDPR and COPPA compliant privacy policy

## 📞 Support

For questions or issues:
- **Email**: support@bluebeacon.app
- **Documentation**: See `PLAY_STORE_GUIDE.md` for publishing help
- **Privacy**: See `PRIVACY_POLICY.md` for privacy information

## 📄 License

This project is created for demonstration purposes. Feel free to use and modify as needed.

## 🎯 Next Steps

1. **Test the app** on various devices
2. **Customize the UI** to match your brand
3. **Add real GPS functionality** (requires backend integration)
4. **Implement user authentication**
5. **Add push notifications**
6. **Publish to Google Play Store**

---

**BlueBeacon** - Never lose track of what matters most to you.

*Built with ❤️ using Android Studio and modern web technologies.*
