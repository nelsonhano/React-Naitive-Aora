<div align="center">
  <img src="https://img.shields.io/badge/-React_Native-black?style=for-the-badge&logoColor=white&logo=react&color=61DAFB" alt="react.js" />
  <img src="https://img.shields.io/badge/-Expo-black?style=for-the-badge&logoColor=white&logo=expo&color=000000" alt="expo" />
  <img src="https://img.shields.io/badge/-Appwrite-black?style=for-the-badge&logoColor=white&logo=appwrite&color=FD366E" alt="appwrite" />
  <img src="https://img.shields.io/badge/NativeWind-black?style=for-the-badge&logoColor=white&logo=tailwindcss&color=06B6D4" alt="nativewind" />

  <h1 align="center">Aora — AI Video Sharing Mobile App</h1>
  <p align="center">
    A premium React Native mobile application for sharing and exploring AI-generated videos, featuring smooth animations, file-based routing, and a secure cloud backend.
  </p>
</div>

---

## 📋 Table of Contents

1. [🤖 Introduction](#-introduction)
2. [⚙️ Tech Stack](#️-tech-stack)
3. [📁 Codebase Architecture](#-codebase-architecture)
4. [🔋 Features & Flow](#-features--flow)
5. [🌐 Appwrite Backend Setup](#-appwrite-backend-setup)
6. [🎨 Styling & Custom Fonts](#-styling--custom-fonts)
7. [🤸 Quick Start](#-quick-start)
8. [🕸️ Code Snippets & APIs](#️-code-snippets--apis)

---

## 🤖 Introduction

**Aora** (configured internally as *Sora*) is a state-of-the-art mobile application designed to showcase, upload, and explore AI-driven video content. Leveraging **React Native** and **Expo**, the app delivers native performance and modern cross-platform capabilities. With a fully integrated backend powered by **Appwrite**, users can securely authenticate, manage their user profiles, upload video files alongside custom thumbnails, and search globally for video creators or topics.

---

## ⚙️ Tech Stack

- **Framework**: [React Native](https://reactnative.dev/) with [Expo SDK 50](https://expo.dev/)
- **Routing**: [Expo Router v3](https://docs.expo.dev/router/introduction/) (File-based router)
- **Backend-as-a-Service (BaaS)**: [Appwrite SDK](https://appwrite.io/) (Authentication, Database, File Storage, and Avatars)
- **Styling**: [NativeWind (Tailwind CSS v3)](https://www.nativewind.dev/)
- **Animations**: [React Native Animatable](https://github.com/react-native-community/react-native-animatable) & [React Native Reanimated](https://docs.expo.dev/versions/latest/sdk/reanimated/)
- **Media Playback**: [Expo AV](https://docs.expo.dev/versions/latest/sdk/av/) (Native Video player)
- **File Utilities**: [Expo Document Picker](https://docs.expo.dev/versions/latest/sdk/document-picker/)

---

## 📁 Codebase Architecture

Below is the directory map of the Aora mobile application codebase:

```text
aora/
├── .expo/                 # Expo cache and auto-generated configs
├── .vscode/               # VS Code project-specific settings
├── assets/                # App static assets
│   ├── fonts/             # Custom Poppins font family files
│   ├── icons/             # Custom interface icon PNGs
│   └── images/            # Custom UI illustrations, logos, and card mocks
├── components/            # Reusable UI Components
│   ├── CustomButton.jsx   # Tailwind-styled button with loading state
│   ├── EmptyState.jsx     # Component rendered during empty search results or feeds
│   ├── FormField.jsx      # Input fields (including password toggle show/hide logic)
│   ├── InfoBox.jsx        # Stats and status display blocks used in Profile
│   ├── Loader.jsx         # Full-screen activity spinner overlay
│   ├── SearchInput.jsx    # Search bar redirecting user query parameters
│   ├── Trending.jsx       # Animatable horizontal list showing the latest videos
│   ├── VideoCard.jsx      # Video player and card metadata renderer
│   └── index.js           # Central component entry exporter
├── constants/             # Icons & Images path exporters
│   ├── icons.js           # Combines icons references
│   ├── images.js          # Combines UI images references
│   └── index.js           # Central assets exporter
├── context/               # Global state management
│   └── GlobalProvider.js  # React context handling user auth state globally
├── lib/                   # Utility scripts and backend client functions
│   ├── appwrite.js        # Appwrite client configuration and operations SDK
│   └── useAppwrite.js     # Custom fetch & state-refreshing react hook
├── app/                   # Expo Router file-based screens layout
│   ├── (auth)/            # Authentication Stack
│   │   ├── _layout.jsx    # Authentication layout screen context
│   │   ├── sign-in.jsx    # Email login screen
│   │   └── sign-up.jsx    # Username/Email registration screen
│   ├── (tabs)/            # Main Application Tabs Stack
│   │   ├── _layout.jsx    # Tab bar icons and layouts config
│   │   ├── bookmark.jsx   # Bookmark Screen placeholder
│   │   ├── create.jsx     # Media post creation and uploading panel
│   │   ├── home.jsx       # Feed page containing horizontal (trending) and vertical lists
│   │   └── profile.jsx    # Profile details screen with user posts and logout option
│   ├── search/            # Dynamic search queries directory
│   │   └── [query].jsx    # Handles dynamic search results rendering
│   ├── _layout.jsx        # Root Layout: loads fonts, handles SplashScreen & Providers
│   └── index.jsx          # Welcome / Onboarding entrance screen
├── app.json               # Expo configuration descriptor
├── babel.config.js        # Babel compiler configuration
├── package.json           # Scripts, dependencies, and packages checklist
└── tailwind.config.js     # Nativewind colors, fonts, and styling configurations
```

---

## 🔋 Features & Flow

### 1. Onboarding Screen
- The entryway (`app/index.jsx`) introduces users to Aora.
- Checks authentication session state using the global context and auto-redirects active sessions to `/home`.

### 2. Authentication System
- Implements secure Sign In (`app/(auth)/sign-in.jsx`) and Sign Up (`app/(auth)/sign-up.jsx`) using email credentials.
- Auto-generates initials-based avatars for new users using the Appwrite Avatars API.

### 3. Home Feed & Horizontal Carousel
- Displays a vertical scroll list of all uploaded posts (`app/(tabs)/home.jsx`).
- Features a **Pull-to-Refresh** control trigger that refetches feed data dynamically.
- Includes a horizontal **Trending Carousel** (`components/Trending.jsx`) displaying recent uploads. Active items are animated using smooth scaling transitions (`zoomIn` / `zoomOut`).

### 4. Dynamic Media Player
- Custom `VideoCard` component (`components/VideoCard.jsx`) lists user metadata, thumbnails, and title info.
- Tapping a card initiates inline high-performance video playing powered by `expo-av`'s `<Video>` component, switching automatically back to the thumbnail upon video completion.

### 5. Media Upload Panel
- Custom post creation workspace (`app/(tabs)/create.jsx`) allows users to upload custom MP4 videos and PNG/JPG thumbnails.
- Leverages `expo-document-picker` to select media directly from the local device storage.
- Compiles metadata (Title, AI Prompt) and streams assets directly to Appwrite storage buckets.

### 6. Dynamic Search Stack
- Includes search suggestions and dynamic matching (`app/search/[query].jsx`).
- Triggers sub-route updates (`/search/${query}`) using the file-based router when users submit search queries.

---

## 🌐 Appwrite Backend Setup

Aora is pre-configured with client-side environment configurations defined in `lib/appwrite.js`:

| Config Parameter | Value | Description |
| --- | --- | --- |
| **Endpoint** | `https://cloud.appwrite.io/v1` | Appwrite cloud platform endpoint URL |
| **ProjectId** | `660d0e00da0472f3ad52` | Appwrite Project ID |
| **StorageId** | `660d0e59e293896f1eaf` | Appwrite storage bucket for videos/images |
| **DatabaseId** | `660d14b2b809e838959a` | Primary database ID |
| **UserCollectionId** | `660d14c0e8ae0ea842b8` | Users documents mapping database table |
| **VideoCollectionId** | `660d157fcb8675efe308` | Video posts database table |

### Database Collections Schema

#### 1. Users Collection
- `accountId` (String): References authentication user ID.
- `email` (String): E-mail address.
- `username` (String): Nickname.
- `avatar` (URL String): User profile avatar url.

#### 2. Videos Collection
- `title` (String): Video title.
- `thumbnail` (URL String): Thumbnail image preview URL.
- `video` (URL String): Raw video file URL.
- `prompt` (String): AI Prompt description.
- `creator` (Relationship): Maps to the Users Collection document.

---

## 🎨 Styling & Custom Fonts

Styling is handled via **NativeWind** (integrating Tailwind CSS classes into React Native components). Custom colors and fonts are declared in `tailwind.config.js` and loaded dynamically inside `app/_layout.jsx`.

### Primary Design Colors
- **Primary Background**: `#161622` (Deep Dark Blue)
- **Secondary accent**: `#FF9C01` (Orange)
- **Black shades**: `#1E1E2D`, `#232533`
- **Text shades**: `#CDCDE0` (Slate Gray)

### Loaded Typography (Poppins Family)
- `Poppins-Thin` (`pthin`)
- `Poppins-ExtraLight` (`pextralight`)
- `Poppins-Light` (`plight`)
- `Poppins-Regular` (`pregular`)
- `Poppins-Medium` (`pmedium`)
- `Poppins-SemiBold` (`psemibold`)
- `Poppins-Bold` (`pbold`)
- `Poppins-ExtraBold` (`pextrabold`)
- `Poppins-Black` (`pblack`)

---

## 🤸 Quick Start

### 1. Prerequisites
- Install **Node.js** (v18+ recommended)
- Install **Git**
- Download the [Expo Go](https://expo.dev/go) app on your Android or iOS device to preview the app in real-time.

### 2. Cloning the Repository
```bash
git clone https://github.com/nelsonhano/React-Naitive-Aora.git
cd aora/aora
```

### 3. Installing Dependencies
Install all package packages using `npm`:
```bash
npm install
```

### 4. Running the Project
Launch the Expo development server:
```bash
npm start
```
Use the terminal output to scan the QR code using the **Expo Go** application, or press:
- `a` to run on an Android device emulator.
- `i` to run on an iOS simulator.
- `w` to run on web.

---

## 🕸️ Code Snippets & APIs

### 1. File Upload Processing API
This method in `lib/appwrite.js` streams selected images or videos to Appwrite Storage and retrieves their secure URLs:

```javascript
// Upload File to Storage
export async function uploadFile(file, type) {
  if (!file) return;

  const { mimeType, ...rest } = file;
  const asset = { type: mimeType, ...rest };

  try {
    const uploadedFile = await storage.createFile(
      appwriteConfig.storageId,
      ID.unique(),
      asset
    );

    const fileUrl = await getFilePreview(uploadedFile.$id, type);
    return fileUrl;
  } catch (error) {
    throw new Error(error);
  }
}
```

### 2. Custom Appwrite Hook
Custom hook (`lib/useAppwrite.js`) to handle server-side state transitions, loading screens, and data refresh cycles:

```javascript
import { Alert } from "react-native";
import { useEffect, useState } from "react";

const useAppwrite = (fn) => {
  const [data, setData] = useState([]);
  const [loading, setLoading] = useState(true);

  const fetchData = async () => {
    setLoading(true);
    try {
      const res = await fn();
      setData(res);
    } catch (error) {
      Alert.alert("Error", error.message);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchData();
  }, []);

  const refetch = () => fetchData();

  return { data, loading, refetch };
};

export default useAppwrite;
```

---

<div align="center">
  <sub>Built with ❤️ by Nelson Hano & JSMastery. Inspired by Modern Mobile Design.</sub>
</div>