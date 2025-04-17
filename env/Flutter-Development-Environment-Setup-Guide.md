Table of Contents
1. [Introduction](#introduction)
2. [System Requirements](#system-requirements)
3. [Installation](#installation)
   - [Windows](#windows)
   - macOS
   - Linux
4. [Setting Up the Emulator](#setting-up-the-emulator)
5. [Conclusion](#conclusion)

## Introduction

This guide will help you set up your development environment for Flutter on Windows, macOS, and Linux.

## System Requirements

- Flutter SDK
- Compatible IDE (Android Studio, VSCode, or IntelliJ IDEA)
- Minimum 8 GB RAM (16 GB recommended)

## Installation

### Windows
1. Run `env_config_windows.ps1` script from this repo.

2. Install Additional SDKs:
   - Download [Android Studio](https://developer.android.com/studio) and set up the Android SDK.

3. Run Flutter Doctor:
   - Open Command Prompt and run `flutter doctor` to check for any dependencies you need to install.

### macOS
1. Download Flutter SDK:
   - Go to the Flutter official website and download the Flutter SDK.

2. Extract the ZIP File:
   - Open Finder, and extract the downloaded file. Move the Flutter folder to a desired location (e.g., ~/development).

3. Update Environment Variables:
   - Open Terminal and enter:
   ```
     export PATH="$PATH:`pwd`/flutter/bin"
   ```
   - Add the above line to your shell's configuration file (.bash_profile, .zshrc, etc.).

4. Install Additional SDKs:
   - Install Xcode and set up the command line tools.
   - After instalation open Terminal em execute:
   ```
     xcode-select --install  
   ```

5. Run Flutter Doctor:
   - In Terminal, run `flutter doctor` to check for any dependencies you need to install.

### Linux
1. Download Flutter SDK:
   - Go to the Flutter official website and download the Flutter SDK.

2. Extract the ZIP File:
   - Open a Terminal, navigate to your downloaded file location, and extract the ZIP file:
   ```
     mkdir ~/development
     unzip path-to-downloaded-file.zip -d ~/development
   ```

3. Update Environment Variables:
   - Add Flutter to your PATH by modifying your ~/.bashrc or ~/.bash_profile:
   ```
     export PATH="$PATH:$HOME/development/flutter/bin"
   ```
   - Load the new PATH:
   ```
     source ~/.bashrc
   ```

4. Install Additional SDKs:
   - Install required packages:
   ```
     sudo apt-get install git curl
     sudo apt-get install clang make ninja-build
   ```

5. Run Flutter Doctor:
   - Open a Terminal and run `flutter doctor` to check for any dependencies you need to install.

### Setting Up the Emulator

- Android Emulator: You can set up an Android emulator using Android Studio. Open Android Studio, go to "AVD Manager," and set up a virtual device.

- iOS Simulator: For macOS users, you can run the iOS simulator using Xcode. Open Xcode, go to "Xcode" -> "Open Developer Tool" -> "Simulator".

### Conclusion
Now your Flutter development environment is set up! You can start building your apps. For more information, refer to the Flutter documentation.