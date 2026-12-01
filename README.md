<div align="center">
  <img src="docs/assets/icon.png" width="112" height="112" alt="Fluid for YouTube icon">
  <h1>Fluid for YouTube</h1>
  <p><strong>A smoother YouTube experience for older PCs, with the YouTube interface you already know.</strong></p>
  <p>
    <a href="https://addons.mozilla.org/fr/firefox/addon/fluid-for-youtube/"><img src="https://img.shields.io/badge/Get_it_on-Firefox_Add--ons-FF7139?logo=firefoxbrowser&logoColor=white" alt="Get it on Firefox Add-ons"></a>
    <a href="https://github.com/ex4714-rgb/fluid-for-youtube"><img src="https://img.shields.io/badge/Source-GitHub-181717?logo=github&logoColor=white" alt="View source on GitHub"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-95F3D9" alt="MIT License"></a>
  </p>
  <p>Created by <strong>xCC</strong></p>
</div>

---

Fluid for YouTube is a Firefox add-on for older and lower-spec PCs. It keeps YouTube’s familiar interface and focuses on reducing some browser work while browsing, prioritizing visible thumbnails, and letting you choose playback codecs.

## Install from Firefox Add-ons

For a normal, permanent installation, visit the official [Fluid for YouTube page on Firefox Add-ons](https://addons.mozilla.org/fr/firefox/addon/fluid-for-youtube/) and click **Add to Firefox**. Firefox will install updates through AMO.

## Features

- **Lighter long lists:** Firefox can defer drawing supported video cards that are far outside the visible area. This covers supported home, search, playlist, recommendation, comments, and Shorts layouts.
- **Visible thumbnails first:** the add-on prepares YouTube’s image connection early and prioritizes up to four eligible thumbnails in view. It does not reduce image quality.
- **Playback codec controls:** by default, VP8, VP9, and AV1 are blocked so YouTube can choose H.264 when available. Audio codecs remain available by default. Settings can be changed or disabled from the extension popup.
- **Familiar YouTube:** no replacement interface, proxy, or video transcoding.

## Playback settings

Open **Fluid for YouTube** from Firefox’s Extensions menu. A checked codec is blocked. The defaults block VP8, VP9, and AV1 while leaving H.264, Opus, and AAC available. Reload the video after changing a playback setting.

<p align="center">
  <img src="docs/images/playback-settings.png" width="300" alt="Fluid for YouTube playback settings. VP8, VP9 and AV1 are blocked by default; H.264 and audio codecs remain available.">
</p>

To check the selected video format, right-click the YouTube player, open **Stats for nerds**, and look at **Codecs**. A video codec beginning with `avc1` indicates H.264. If a video or resolution is unavailable, turn off **Enable codec filter** and reload.

## Tested hardware

Tested on win10 with a 20 MB network, a 2nd-generation Intel Core i3 PC with **12 GB DDR3 memory** and a **SATA SSD**. YouTube feels much smoother on that PC. This is an individual real-world experience, not a controlled benchmark or a performance guarantee. Results vary with the PC, graphics hardware, Firefox version, network, and YouTube changes.

## Privacy

The extension has no analytics and sends no usage reports. Preferences are stored locally in Firefox. The thumbnail connection goes directly to YouTube’s image server.

## Development and review build

The extension’s readable JavaScript, HTML, and CSS are in [`src/`](src/). They are loaded directly by Firefox; there is no transpilation, concatenation, or minification. The build script only packages the source files and license into a ZIP. Some source code was written with assistance from OpenAI ChatGPT; no AI service or network connection is used to build or run the extension.

### Requirements

- Windows, macOS, or Linux
- Python 3.8 or later, with no extra packages required

### Build

1. Clone or download this repository.
2. Open a terminal in the repository folder.
3. Run `python build.py` (or `python3 build.py` on some systems).
4. Find the package at `dist/Fluid-for-YouTube.zip`.

On Windows, `./build.ps1` is also available in PowerShell. For temporary development testing, load `src/manifest.json` from `about:debugging#/runtime/this-firefox`. Temporary add-ons are removed when Firefox restarts; install from AMO for regular use.

For implementation details, see the [technical guide](docs/TECHNICAL.md).

## License and credits

Created by **xCC** and distributed under the [MIT License](LICENSE). The codec filter is adapted from [enhanced-h264ify by alextrv](https://github.com/alextrv/enhanced-h264ify), a fork of [h264ify by erkserkserks](https://github.com/erkserkserks/h264ify). Their original MIT notice is included at [`src/LICENSE-enhanced-h264ify.txt`](src/LICENSE-enhanced-h264ify.txt).
