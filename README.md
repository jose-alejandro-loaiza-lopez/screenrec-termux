# ScreenRec Termux

[**English**](README.md) | [Español](README.es.md)

> Record your Android screen with Termux and scrcpy, without root.

[![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Android](https://img.shields.io/badge/Android-Quick%20Settings-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Termux](https://img.shields.io/badge/Termux-script-000000?logo=gnubash&logoColor=white)](https://termux.dev/)

## Overview

A Quick Settings tile for Android that records the device screen without root. The tile acts as a remote control for a Termux script that runs `scrcpy` over a local TCP connection, then converts the recording from MKV to MP4 and registers it with MediaStore.

## Features

- Quick Settings tile to start and stop recordings.
- Configurable resolution, FPS, codec, video bitrate and audio bitrate.
- Audio source selection: internal, microphone, both or none.
- Automatic MKV to MP4 conversion.
- Keeps Termux in the foreground with a wake lock while recording so aggressive memory managers (e.g. HyperOS) do not kill scrcpy mid-recording.
- MediaStore notification and cleanup command.
- Automated build, signing and installation scripts.

## Tech Stack

- Java
- Android SDK
- Termux
- scrcpy
- ADB over TCP
- Shell scripts

## Getting Started

### Requirements

- Termux installed from F-Droid
- The Termux X11 repository enabled
- `scrcpy`, `ffmpeg` and Android platform tools
- USB debugging and "Install via USB" enabled
- ADB over TCP configured on the device

### Build and install

```bash
./build.sh
./install.sh
```

The setup steps, script options and troubleshooting are documented in [`README.es.md`](README.es.md).

## Project Structure

```text
src/                    # Android tile and settings app
scripts/                # Termux recording and conversion scripts
android-36/             # Android platform stubs used for compilation
build.sh                # Build script
install.sh              # Install script
```

## Author

**José Alejandro Loaiza López**

- GitHub: [@jose-alejandro-loaiza-lopez](https://github.com/jose-alejandro-loaiza-lopez)
- University: Universidad Central del Valle del Cauca (UCEVA)

## License

This project is shared for academic and portfolio purposes. No license file is currently included.
