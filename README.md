<div align="center">

[![Freddy Software](./Freddy-GitHub.jpg)](https://www.youtube.com/@FreddySoftware)

# Freddy Software

**Free voice AI and streaming tools from British Columbia, Canada.**

[Download Freddy](#downloads) · [Android downloads](https://github.com/softwarefreddy/softwarefreddy/releases/tag/v1.0.0-android-preview.3) · [Watch a demo](https://www.youtube.com/watch?v=7sa7YWJlYJs) · [Support the project](https://ko-fi.com/freddyai)

</div>

## A bit about Freddy

Hi! I'm building Freddy here in BC. I wanted a voice assistant that could run on my own computer, along with an easier way to manage sound and other things while I'm streaming. I figured other people might want the same, so I'm making the apps available for free.

There are two separate programs. They work on their own, or you can connect them and use them together.

### Freddy AI

Freddy is a personal voice assistant that runs local AI models on your computer. Ask a question, use voice commands, look for music or set up a co-host for your livestream. You can pick an installed voice and create your own co-host with a name, personality and picture.

### Freddy Stream Studio

This one's for streamers who want easier control of their audio and sound effects. It has a six-channel mixer, a soundboard, MIDI controller support, visual effects that react to audio and livestream chat tools. Connect Freddy AI if you want to bring a voice co-host into your stream. The new Resource Monitor shows live Studio and system CPU/RAM, install-drive usage, and NVIDIA GPU/VRAM where available. Animated gauges and local-only graphs make it easier to monitor performance while streaming.

### Freddy AI + Stream Studio Complete

If you want both apps, this installer saves you a second setup. You can choose either app or both and use its repair or uninstall options when needed.

## Open-source development

The reviewed Freddy source is available for inspection and contribution:

- [Freddy AI source](https://github.com/softwarefreddy/Freddy-AI-Source)
- [Freddy Stream Studio source](https://github.com/softwarefreddy/Freddy-Stream-Studio-Source)

Freddy-owned code in these review repositories is MIT-licensed. Third-party assets and dependencies retain their own licence terms. Both Windows source review builds compiled on GitHub Actions. They are not identical to older installer releases; native Windows installation and audio hardware testing, binary redistribution review and release testing remain in progress.

### Code signing policy (in preparation)

Windows installer downloads are currently unsigned, and Freddy has not received SignPath Foundation approval. The project maintainer will review changes and approve each future signing request. Contributors' changes must be reviewed before release. The exact source commit and verified build provenance will identify signed releases. Third-party software and drivers must retain their own publisher and licence requirements. Signatures and SHA-256 checksums will be checked before publishing approved signed installers.

See the [Freddy AI signing policy](https://github.com/softwarefreddy/Freddy-AI-Source/blob/main/SIGNING.md), [Studio signing policy](https://github.com/softwarefreddy/Freddy-Stream-Studio-Source/blob/main/SIGNING.md), [AI privacy notice](https://github.com/softwarefreddy/Freddy-AI-Source/blob/main/PRIVACY.md) and [Studio privacy notice](https://github.com/softwarefreddy/Freddy-Stream-Studio-Source/blob/main/PRIVACY.md).

Do not disable Windows security protections to install or update Freddy. Windows audio driver signing is a separate project.

### Windows signing-review builds (testing only)

[Download Freddy AI, Freddy Stream Studio and the Complete test setup](https://github.com/softwarefreddy/softwarefreddy/releases/tag/windows-signing-review-1). These unsigned source-based setups compiled successfully on GitHub Actions; both exact source packages, build provenance and SHA-256 checksums are included. Independent prerequisites and native Windows/audio hardware testing are still required. They are not replacements for the existing installers, and the project is not yet approved for SignPath signing.

## Downloads

The latest files are hosted right here on GitHub. Pick your operating system and download the app you want. Windows and Linux downloads are below, followed by the Android editions.

| Application | Windows | Linux (amd64) |
| --- | --- | --- |
| **Freddy AI** | [Windows Installer](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-preview.5/Freddy-AI-Setup.exe) | [Linux DEB](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-preview.5/Freddy-AI.deb) |
| **Freddy Stream Studio** | [Windows Installer](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-preview.6/Freddy-Stream-Studio-Setup.exe) | [Linux DEB](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-preview.6/Freddy-Stream-Studio.deb) |
| **Complete Installer** | [Windows Installer](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-preview.6/Freddy-AI-Stream-Studio-Complete-Installer.exe) | [Linux DEB](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-preview.6/Freddy-AI-Stream-Studio-Complete-Installer.deb) |

**Already installed?** [Windows AI update ZIP](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-preview.5/Freddy-AI-Windows-Update.zip) (manual updater; not a signed Update Centre ZIP) · [Windows Studio update ZIP](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-preview.6/Freddy-Stream-Studio-Windows-Update.zip) (compatible Update Centre). Linux users can upgrade using the corresponding DEB.

[Resource Monitor release notes](https://github.com/softwarefreddy/softwarefreddy/releases/tag/v1.0.0-preview.6) · [Studio & Complete SHA-256 checksums](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-preview.6/SHA256SUMS.txt) · [Freddy AI SHA-256 checksums](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-preview.5/SHA256SUMS.txt)

## Freddy AI for Android (active testing)

I’m also working on bringing Freddy to your phone. There are two separate Android apps, with familiar Freddy branding and clearly different names so you can choose the one that suits you.

| Edition | What it does | Download |
| --- | --- | --- |
| **Freddy AI Home** | Standalone, offline voice assistant. Includes local AI, speech recognition and voices. Say “Hey Freddy” or “Freddy” while the app is open. Song Studio Lite creates original instrumentals and spoken-word audio locally. No server required. | [Full Home APK (687 MiB)](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-android-preview.3/Freddy-AI-Android-Home-Full.apk) |
| **Freddy AI Connect** | Connects to your own Freddy AI server and uses its desktop dashboard on your phone, including the server’s Song Studio features. | [Connect APK](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-android-preview.3/Freddy-AI-Android-Connect-Test.apk) |

**Install the full Home APK above, even if you previously tried a smaller update.** Models are included and install automatically on first launch, so no separate files are needed. Home 1.4 now includes a Clear chat button so you can start a fresh conversation without deleting your models, voices, saved songs or settings. It retains the improved everyday chat and Song Studio commands. Connect has improved server chat and mobile Song Studio shortcuts.

Both are test builds for Android 9 and newer. Home requires an ARM64 phone; I recommend at least 4 GB RAM and 3 GB free storage. Microphone access is optional and must be granted. Home's local vocals are spoken, not singing. Real-phone compatibility and microphone testing are still underway.

[Android release notes](https://github.com/softwarefreddy/softwarefreddy/releases/tag/v1.0.0-android-preview.3) · [Installation guide and troubleshooting](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-android-preview.3/README-Android-Current.md) · [Android SHA-256 checksums](https://github.com/softwarefreddy/softwarefreddy/releases/download/v1.0.0-android-preview.3/SHA256SUMS-Current.txt)

## What's new (December 28, 2026)

- New Resource Monitor for Windows and Linux with animated gauges, measured history and optional pause.
- Multi-select backup deletion with explicit confirmation; restore exactly one backup.
- Updated Studio and Complete installers on both platforms. Freddy AI retains its current custom co-host features.
- [Watch the Resource Monitor showcase](https://youtu.be/_PB37xPR0_8).

Earlier additions retained:

- You can now create and edit your own Freddy AI co-hosts. The six original characters are still there.
- Portraits scale to fit the preview and OBS overlay, rather than cutting off faces. Up to six hosts can appear at once.
- The Windows apps now show up as Freddy AI and Freddy Stream Studio, without the V1 suffix.
- The Complete Installer includes the new Freddy AI features. Studio's existing approved mixer and routing are retained.

So far, cloud testing has covered startup, rollback and 192 preview/overlay layouts. I'm still working through native installer, microphone, playback and hardware compatibility tests, so if something isn't working with your setup, I'd love to know. These are preview builds; the development repositories remain private, and the downloads are public.

## Getting started

**Windows:** Download the EXE, check its SHA-256 checksum and run the installer. Close both apps before upgrading and keep your existing installation folders. If you use SteelSeries Sonar, open SteelSeries GG first and wait until it's ready. If Windows blocks an installer, stop and report the message.

**Linux (64-bit Mint, Ubuntu or Debian):** Download the DEB and double-click it in your package manager, or run the following from the download folder:

~~~bash
sudo apt install ./Freddy-AI.deb
~~~

Substitute the Studio or Complete filename if needed. Open the Complete Installer manager and choose which applications you want to install. Linux audio uses PulseAudio/PipeWire, not Sonar. Optional AI models and voices may need a one-time download.

## See it in action

[![Watch Freddy on YouTube](https://img.youtube.com/vi/7sa7YWJlYJs/0.jpg)](https://www.youtube.com/watch?v=7sa7YWJlYJs)

[More videos and updates on YouTube](https://www.youtube.com/@FreddySoftware)

## Help me make Freddy better

If you try Freddy and find a bug, please [open an issue](https://github.com/softwarefreddy/softwarefreddy/issues/new) with your operating system and what happened. Please leave out passwords, stream keys and private logs. Suggestions are welcome, too.

Freddy is free to download. If you enjoy using it and want to help with testing hardware or development, there's a [Ko-fi page](https://ko-fi.com/freddyai). Donations aren't required. Just trying it out and letting me know what you think helps a lot.

Thanks for checking out my project!
