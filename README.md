<div align="center">

# 📺 Sentuh Digital — Signage Player (`Signage-V1`)

**Enterprise Android Digital Signage Player, Multi-Zone Media Engine & Real-Time Audience Analytics**

[![Portfolio Showcase](https://img.shields.io/badge/Repository-Portfolio%20Showcase-FF4081?style=for-the-badge&logo=github&logoColor=white)](#)
[![Private Source](https://img.shields.io/badge/Source%20Code-Private-573c96?style=for-the-badge&logo=lock&logoColor=white)](#)
[![Android](https://img.shields.io/badge/Platform-Android%207.0%2B%20(API%2024--34)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Java](https://img.shields.io/badge/Java-11-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Media3](https://img.shields.io/badge/AndroidX-Media3%20ExoPlayer-673AB7?style=for-the-badge&logo=googleplay&logoColor=white)](https://developer.android.com/media/media3)
[![Version](https://img.shields.io/badge/Version-1.0.109-d02d7e?style=for-the-badge)](#)

[Overview](#-overview) • [Key Features](#-key-features) • [UI Showcase](#-ui-showcase) • [Architecture](#-architecture--modules) • [Tech Stack](#-tech-stack) • [Deployment Notes](#-project-highlights--deployment-notes)

</div>

> [!NOTE]
> **Portfolio Showcase Repository**
> This public repository serves as a documentation and visual portfolio showcase for **Signage-V1**. The application source code is hosted in a private repository for commercial/enterprise confidentiality.

---

## 🌟 Overview

**Signage Player** (`id.sentuhdigital.signage`) is a full-featured Android Digital Signage & Kiosk application built for commercial displays, retail kiosks, corporate lobbies, and smart public spaces.

It combines a **multi-zone media playback engine** with **real-time CMS synchronization**, **offline USB flashdisk provisioning**, **camera-based audience demographic analytics**, and **IoT hardware integration** over MQTT and USB Serial.

---

## ✨ Key Features

| Category | Capabilities |
| :--- | :--- |
| **🎬 Multi-Format Media Engine** | Plays **Video & RTMP Streams** (`Media3 ExoPlayer`), **Images & Carousels** (`ImageSlideshow`, `Picasso`), **GIFs** (`android-gif-drawable`), **PDF** (`android-pdf-viewer`), **PowerPoint (`.ppt`/`.pptx`)** (`:pptfrag`), and **HTML5/Web** content. |
| **🧩 Smart Signage Widgets** | Built-in live **Clock & Date**, **Weather Forecast**, **Prayer Schedule**, **RSS News Ticker**, and **QR Code** overlays (`ZXing`). |
| **☁️ Real-Time CMS & Sync** | Automated campaign/template downloads (`Fetch2`, `WorkManager`), instant remote commands via **Pusher** & **WebSockets**, remote APK self-updates, and automated content repair. |
| **💾 Offline USB Provisioning** | Browse and import `.sthx` content packages or APK updates directly from USB OTG flashdrives (`libaums`, `USBFileBrowsing`, `UpdateUSBActivity`). |
| **📊 Audience & Media Analytics** | Real-time **Gender & Age** demographic analytics (camera face detection + Vision/Nodeflux integration) and **Media Impression & Click** charts (`MPAndroidChart`). |
| **🔌 IoT & Kiosk Management** | **MQTT** (`Eclipse Paho`) & **USB Serial** device control (`IOTSettingActivity`), auto-start on boot (`BOOT_COMPLETED`), PIN-protected exit/settings, and **Sentry** crash/performance monitoring. |

---

## 🖼️ UI Showcase

### 1. Home Control Dashboard (`HomeFragment`)
> Clean landscape split-screen control hub displaying active template metadata, live clock & date, promotional banner, app version, and quick-action controls (**Login**, **Logout**, **Play DS**, **Update APK**, **Repair**, **Change Content**, **Setting**).

<p align="center">
  <img src="docs/images/home_dashboard.jpg" alt="Home Control Dashboard" width="90%" />
</p>

---

### 2. Multi-Zone Digital Signage Player (`ScreenActivity`)
> Full-screen kiosk playback powered by `ViewPager2` and `Media3 ExoPlayer`, seamlessly combining main campaign media with live **Clock/Date**, **Weather**, **Prayer Times**, **QR Code**, and **RSS Ticker** widgets.

<p align="center">
  <img src="docs/images/signage_player.png" alt="Multi-Zone Digital Signage Player" width="90%" />
</p>

---

### 3. Audience & Media Analytics (`StatistikFragment` & `MediaAnalyticFragment`)
> Interactive data visualization powered by `MPAndroidChart` for **Gender Distribution**, **Age Group Breakdown**, and **Media Impression & Click Trends**.

<p align="center">
  <img src="docs/images/audience_analytics.jpg" alt="Audience and Media Analytics" width="90%" />
</p>

---

## 🏗️ Architecture & Modules

### Project Structure

```text
Signage-V1/
├── app/                  # Main Android application (Player, Dashboard, Analytics, Workers, JNI net-utils)
├── pptfrag/              # PowerPoint (.ppt / .pptx) rendering module via Apache POI & XMLBeans
├── storage/              # Local & external storage helper library
└── materialiconlib/      # Custom Material vector icon library
```

### System Data Flow

```mermaid
flowchart LR
    subgraph Cloud & Peripherals
        CMS["CMS Server API"]
        Pusher["Pusher / WebSocket"]
        MQTT["MQTT Broker & IoT"]
        USB["USB Flashdisk / Serial"]
        CAM["Camera / Vision AI"]
    end

    subgraph Background Layer
        WM["WorkManager Workers<br/>(Campaign, Device, APK, Log)"]
        SVC["Background Services<br/>(CoreAnalytic, Campaign, Location)"]
    end

    subgraph Presentation Layer
        HOME["HomeFragment<br/>(Control Hub)"]
        PLAYER["ScreenActivity<br/>(Multi-Zone Player)"]
        STATS["Analytics Fragments<br/>(MPAndroidChart)"]
    end

    CMS --> WM
    Pusher --> SVC
    MQTT <--> SVC
    USB --> HOME
    CAM --> SVC

    WM --> PLAYER
    SVC --> PLAYER
    SVC --> STATS
    HOME --> PLAYER
```

---

## 🛠️ Tech Stack

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Core & UI** | Java 11, AndroidX AppCompat, Material Components, ConstraintLayout, ViewBinding, Lottie, MotionToast |
| **Media Playback** | AndroidX Media3 (`exoplayer`, `ui`, `datasource-rtmp`, `exoplayer-ima`), `android-pdf-viewer`, `android-gif-drawable`, `JcPlayer`, `Picasso`, `pptfrag` |
| **Networking & Real-Time** | OkHttp 4, Fast Android Networking, Android Async HTTP, Pusher Java Client, Java-WebSocket, Eclipse Paho MQTT |
| **Local Persistence** | DBFlow 4.2, AndroidX Room, SharedPreferences |
| **Background & System** | AndroidX WorkManager, Native CMake JNI (`net-utils`), `libaums` (USB Mass Storage), `usb-serial-for-android` |
| **Analytics & Monitoring** | MPAndroidChart v3.1, OpenCV Haar/LBP Cascades, Sentry Android SDK, ANRWatchDog |

---

## 🚀 Project Highlights & Deployment Notes

- **Target Environment**: Engineered for Android 7.0+ (API 24–34) commercial signage boxes, interactive kiosks, and Android TV displays.
- **Kiosk & System Integration**: Supports `BOOT_COMPLETED` auto-launch, system-level power/reboot controls (`android.uid.system`), and silent OTA APK updates.
- **Resilient Offline Mode**: Automatically caches campaigns locally and supports plug-and-play `.sthx` content updates via USB OTG flashdrives when internet connectivity is unavailable.
- **Native Performance**: Includes CMake-compiled JNI (`net-utils`) alongside hardware-accelerated `Media3 ExoPlayer` playback.

---

<div align="center">

Built with ❤️ by **Sentuh Digital** • *Interested in a demo or technical walkthrough? Feel free to reach out!*

</div>
