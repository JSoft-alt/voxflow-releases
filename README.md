# Voxflow

Press a hotkey, talk, and your words appear where you're typing. Works in English and Chinese. Speech is turned into text on your own computer.

This page has only the downloads. The source code isn't published here.

## Download

| System | Download | Needs |
|---|---|---|
| **Mac** | [Voxflow-mac.zip](https://github.com/JSoft-alt/voxflow-releases/releases/latest/download/Voxflow-mac.zip) | Apple Silicon (M1 or later), macOS 13 or later |
| **Windows** | [Voxflow-windows.exe](https://github.com/JSoft-alt/voxflow-releases/releases/latest/download/Voxflow-windows.exe) | Windows 10/11 x64, with a processor that supports AVX2 |

Each download is about 500 MB because the speech models are included. All versions are on the [Releases page](https://github.com/JSoft-alt/voxflow-releases/releases).

## Install

**Mac:** Open the zip and drag **Voxflow** into your **Applications** folder. The app is signed but not notarized by Apple yet, so macOS blocks it the first time. Go to **System Settings → Privacy & Security** and choose **Open Anyway**.

**Windows:** Put the file in a folder you want to keep it in, then open it. There is no installer. The file isn't signed, so Windows may show a warning. Choose **More info → Run anyway**.

## Updates

Voxflow checks this page every few hours while it's running and downloads new versions in the background. They install when you click **Restart to update** or quit the app. To check yourself, open **Settings → Updates**, or use the menu bar or tray icon. Updates are small, because the speech models you already have are reused.

The app only installs updates signed with Voxflow's own key.

## Checking a download

Each release has a `SHA256SUMS.txt`. Compare it with the result of:

```
shasum -a 256 Voxflow-mac.zip
certutil -hashfile Voxflow-windows.exe SHA256
```

## Included work by others

- [Cohere Transcribe 2.0 Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) by Cohere Labs, Apache License 2.0, converted to a smaller format
- [Whisper](https://github.com/openai/whisper) by OpenAI, MIT License, in the [whisper.cpp](https://github.com/ggml-org/whisper.cpp) format
- CrispASR and ggml, MIT License, © 2023-2026 The ggml authors

Licence texts are in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).
