<div align="center">

[![Freddy Software](./Freddy-GitHub.jpg)](https://freddysoftware.com/)

# Freddy AI + Stream Studio Complete Installer

**Two desktop apps. One installer.**

[Freddy Software](https://freddysoftware.com/) · [All downloads](README.md#downloads) · [YouTube](https://www.youtube.com/@FreddySoftware) · [Support Freddy](https://ko-fi.com/freddyai)

</div>

The Complete Installer is for anyone who wants Freddy AI and Freddy Stream Studio together without setting up each app separately. Choose the apps you want: either one, or both. The installer also offers repair or uninstall options when needed.

![Illustrated two-program Complete Installer workflow](freddy-complete-overview.svg)

## What's included

| Application | Description |
| --- | --- |
| [Freddy AI](https://github.com/softwarefreddy/Freddy-AI-Source) | Local AI voice assistant, chat, workspace, and custom co-hosts. Models and voices may need a one-time download. |
| [Freddy Stream Studio](https://github.com/softwarefreddy/Freddy-Stream-Studio-Source) | Six-channel audio mixer, individual app volume and mute controls, soundboard, MIDI mapping, reactive visuals, and local Resource Monitor. |

Use the apps independently or connect the optional Freddy AI companion to Studio. Both desktop apps keep their own settings. Version 1 includes the latest responsive six-fader mixer, visible app Sources, automatic routing, Resource Monitor and multi-select backup management in Studio. Freddy AI’s existing custom co-hosts are unchanged. The Audio Interface Update adds verified popup-free private drops, hides inactive source cards without deleting assignments, and retains live-exposure safeguards and owned-route restart. [Setup profile reference pack](https://github.com/softwarefreddy/softwarefreddy/releases/latest/download/Freddy-Stream-Studio-Setup-Profiles.zip) (manual setup guidance; not an importable profile). Windows native automatic routing is verified only on build 26300.10251; other builds use guided system routing. Windows installer wizards and exact Linux hardware testing remain outstanding. Windows EXEs are unsigned; keep security protections enabled.

## Download

| Operating system | Version 1 download |
| --- | --- |
| Windows x64 | [Complete installer EXE](https://github.com/softwarefreddy/softwarefreddy/releases/latest/download/Freddy-AI-Stream-Studio-Complete-Installer.exe) |
| Linux amd64 (Mint, Ubuntu or Debian) | [Complete installer DEB](https://github.com/softwarefreddy/softwarefreddy/releases/latest/download/Freddy-Complete-Installer-Linux.deb) |

[Version 1 release notes](https://github.com/softwarefreddy/softwarefreddy/releases/latest) · [Previous Version 1 for rollback](https://github.com/softwarefreddy/softwarefreddy/releases/tag/v1.0.0) · [SHA-256 checksums](https://github.com/softwarefreddy/softwarefreddy/releases/latest/download/SHA256SUMS.txt)

Windows downloads are currently unsigned. The code signing review is ongoing and Freddy has not received SignPath Foundation approval. Separate [unsigned signing-review test setups](https://github.com/softwarefreddy/softwarefreddy/releases/tag/windows-signing-review-1) are available for reviewers, but are not replacements for ordinary downloads. Do not disable Windows security protections; audio driver signing is a separate project.

## Install or upgrade

1. Close both applications and save a local backup of your settings and any media before upgrading.
2. Check that the installer SHA-256 matches the release's checksum file.
3. On Windows, run the downloaded EXE and follow the installer choices. Keep your existing installation location when upgrading. If Windows blocks the installer, stop and report the message. If you use SteelSeries Sonar, launch GG first and wait until it has finished initialising.
4. On supported 64-bit Linux, use your distribution's package manager or run this from the directory containing the downloaded DEB:

   ```bash
   sudo apt install ./Freddy-Complete-Installer-Linux.deb
   ```

   Then open the Complete Installer manager and choose which apps to install. Linux audio uses PipeWire/PulseAudio, not Sonar.
5. For repair, reopen the installed manager or appropriate installer and select the repair option. Review choices carefully before uninstalling. Keep a separate copy of important profiles and media.

If you only want to upgrade one app, use its corresponding [individual download or update](README.md#downloads). The Windows Freddy AI manual update ZIP is not a signed Update Centre package; use the compatible Studio Update Centre ZIP only for Studio. Linux uses the corresponding DEB.

## Support, source and privacy

The Complete Installer is a distribution choice, not a claim that the reviewed source repositories are identical to the installed binaries. The reviewed Freddy-owned source is MIT-licensed; third-party assets and software retain their own licence terms. See [AI privacy notice](https://github.com/softwarefreddy/Freddy-AI-Source/blob/main/PRIVACY.md), [Studio privacy notice](https://github.com/softwarefreddy/Freddy-Stream-Studio-Source/blob/main/PRIVACY.md), [AI signing policy](https://github.com/softwarefreddy/Freddy-AI-Source/blob/main/SIGNING.md), and [Studio signing policy](https://github.com/softwarefreddy/Freddy-Stream-Studio-Source/blob/main/SIGNING.md).

Have a question or run into a problem? [Open an issue](https://github.com/softwarefreddy/softwarefreddy/issues/new) with your operating system, installer filename and what happened. Leave out passwords, stream keys and private logs.

Freddy is free to download. [Ko-fi donations](https://ko-fi.com/freddyai) are optional and help support development and testing.

[Return to all Freddy products](README.md)
