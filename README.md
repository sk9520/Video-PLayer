# VLC Mobile Clone

A comprehensive, full-featured VLC media player clone for mobile platforms (iOS & Android) built with React Native.

## Features

### 🎬 Media Playback
- Multi-format video support (MP4, MKV, AVI, MOV, FLV, WebM, 3GP, WMV)
- Multi-format audio support (MP3, AAC, FLAC, OGG, WAV, WMA, M4A)
- Hardware-accelerated playback
- Multiple audio track support
- Subtitle support (SRT, ASS, SSA, VTT, SUB)
- Resume playback from last position

### 📚 Media Library
- Video library with thumbnails
- Audio library with album art
- Playlist management (create, edit, delete)
- Recently played history
- Favorites/bookmarks
- Search functionality across all media
- Sort by name, date, size, duration

### 🌐 Network Streaming
- HTTP/HTTPS streaming
- RTSP/RTMP support
- FTP browsing and playback
- SMB/CIFS network shares
- UPnP/DLNA media server discovery
- URL input for direct streaming

### 🎮 Playback Controls
- Play/pause, forward, rewind
- Seek bar with thumbnail preview
- Variable playback speed (0.25x to 4x)
- A-B repeat functionality
- Audio/subtitle track selection
- Aspect ratio control (16:9, 4:3, Original, Fill)
- Zoom and crop modes
- Chapter navigation

### 🎵 Audio Features
- 10-band graphic equalizer
- Audio presets (Rock, Pop, Jazz, Classical, etc.)
- Audio boost (up to 200%)
- Audio delay adjustment
- Stereo to mono conversion
- Headphone audio optimization
- Background audio playback

### 🎨 Video Features
- Brightness adjustment
- Contrast adjustment
- Saturation adjustment
- Hue adjustment
- Gamma correction
- Subtitle delay adjustment
- Subtitle size and color customization
- Subtitle background opacity
- Picture-in-Picture (PiP) mode
- Screen orientation lock
- Deinterlacing options

### 👆 Gesture Controls
- Swipe up/down (left side) - Brightness control
- Swipe up/down (right side) - Volume control
- Swipe left/right - Seek forward/backward
- Pinch to zoom
- Double tap - Play/pause
- Double tap (left/right) - Skip backward/forward 10s

### ⚙️ Settings & Preferences
- **Video Settings**: Decoder selection, output format, deinterlacing
- **Audio Settings**: Output device, passthrough, normalization
- **Subtitle Settings**: Default encoding, size, color, position
- **Interface Settings**: Dark/light theme, gesture sensitivity, lock screen controls
- **Network Settings**: Caching duration, bandwidth optimization, proxy
- **Advanced Settings**: Hardware acceleration, buffer size, developer options

### 🔧 Additional Features
- Sleep timer (15min, 30min, 1hr, custom)
- Chromecast support
- Popup/floating player
- File browser with folder navigation
- Download manager for network streams
- Video screenshot capture
- Playback statistics
- Battery optimization mode
- Auto-rotation based on video orientation

## Tech Stack

- **Framework**: React Native 0.72.6
- **Video Player**: react-native-video (ExoPlayer for Android, AVPlayer for iOS)
- **Media Codecs**: FFmpeg integration via react-native-ffmpeg
- **Database**: SQLite (react-native-sqlite-storage)
- **Navigation**: React Navigation 6.x
- **UI Library**: React Native Paper (Material Design)
- **State Management**: Redux Toolkit
- **Gesture Handling**: React Native Gesture Handler & Reanimated
- **Background Playback**: React Native Track Player

## Installation

### Prerequisites
- Node.js >= 16
- React Native development environment
- Android Studio (for Android)
- Xcode (for iOS, macOS only)

### Setup

1. Clone the repository:
```bash
git clone https://github.com/sk9520/Video-PLayer.git
cd Video-PLayer
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

3. Install iOS dependencies (macOS only):
```bash
cd ios && pod install && cd ..
```

4. Run the app:

**Android:**
```bash
npm run android
```

**iOS:**
```bash
npm run ios
```

## Project Structure

```
Video-PLayer/
├── src/
│   ├── screens/          # App screens
│   │   ├── HomeScreen.js
│   │   ├── PlayerScreen.js
│   │   ├── LibraryScreen.js
│   │   ├── PlaylistsScreen.js
│   │   ├── NetworkScreen.js
│   │   └── SettingsScreen.js
│   ├── components/       # Reusable components
│   │   ├── VideoPlayer.js
│   │   ├── AudioPlayer.js
│   │   ├── MediaItem.js
│   │   ├── PlaylistItem.js
│   │   ├── Equalizer.js
│   │   └── GestureControl.js
│   ├── services/         # Business logic
│   │   ├── MediaService.js
│   │   ├── DatabaseService.js
│   │   ├── NetworkService.js
│   │   └── DownloadService.js
│   ├── store/            # Redux store
│   │   ├── slices/
│   │   └── store.js
��   ├── navigation/       # Navigation configuration
│   │   └── AppNavigator.js
│   ├── utils/            # Utilities
│   │   ├── constants.js
│   │   ├── formatters.js
│   │   └── permissions.js
│   └── assets/           # Images, fonts, etc.
├── android/              # Android native code
├── ios/                  # iOS native code
├── package.json
└── README.md
```

## Permissions

### Android (AndroidManifest.xml)
- READ_EXTERNAL_STORAGE
- WRITE_EXTERNAL_STORAGE
- INTERNET
- ACCESS_NETWORK_STATE
- WAKE_LOCK
- FOREGROUND_SERVICE

### iOS (Info.plist)
- NSPhotoLibraryUsageDescription
- NSMicrophoneUsageDescription
- NSCameraUsageDescription
- NSAppleMusicUsageDescription

## Building for Production

### Android APK/AAB
```bash
cd android
./gradlew assembleRelease
# or for AAB
./gradlew bundleRelease
```

### iOS IPA
```bash
# Use Xcode to archive and distribute
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License

## Support

For issues and questions, please open an issue on GitHub.

---

**Note**: This is a clone project for educational purposes. VLC and the VLC cone logo are trademarks of VideoLAN.
