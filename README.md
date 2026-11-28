<div align="center">

<img src="icons/icon-96.png" width="96" alt=""/>

Folder Containers
===

[![Firefox Add-on][amo badge]][amo]
[![Users][users badge]][amo]
[![Firefox 130+][firefox badge]][amo]
[![License: GPL-3.0][license badge]][license]

A Firefox extension that opens bookmarks from a folder in the Container you assign to it. Keep work,
banking and personal sites apart without thinking about it.

[<img src="https://img.shields.io/badge/Get%20the%20add--on-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Get the add-on for Firefox" height="40">][amo]

</div>

## Why Folder Containers?

[Firefox Containers](https://support.mozilla.org/kb/containers) keep cookies and logins for different
parts of your life apart, but you have to remember to open each site in the right one. If your
bookmarks are already sorted into folders, Folder Containers does that for you.

- **Set it once.** Right-click any bookmark folder and assign it to a Container.
- **Then forget about it.** Opening a bookmark from that folder automatically reopens the tab in the
  right Container.
- **Private.** No data collection. Your folder assignments are stored locally in Firefox.

## Install

Get it from [Firefox Add-ons][amo]. It needs Firefox 130 or later.

## Getting started

1. Right-click a bookmark folder and open **Always Open in Container**.
2. Pick the Container its bookmarks should open in, or **Default (No Container)** to undo it.
3. Open any bookmark from that folder. It opens in the assigned Container.

## Contributing

Bug reports and ideas are welcome in [Issues](../../issues).

The extension uses the WebExtensions API (Manifest V2) with the `contextualIdentities`, `bookmarks`,
`webNavigation` and `tabs` permissions. To try a local copy, open `about:debugging` in Firefox,
choose **This Firefox → Load Temporary Add-on**, and select `manifest.json`.

## License

[GPL-3.0](LICENSE).

[amo badge]: https://img.shields.io/amo/v/folder-containers?style=for-the-badge&logo=firefoxbrowser&logoColor=white&label=Firefox%20Add-on&color=FF7139
[amo]: https://addons.mozilla.org/en-US/firefox/addon/folder-containers/
[users badge]: https://img.shields.io/amo/users/folder-containers?style=for-the-badge&color=FF7139
[firefox badge]: https://img.shields.io/badge/Firefox-130%2B-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white
[license badge]: https://img.shields.io/badge/License-GPL--3.0-blue.svg?style=for-the-badge
[license]: LICENSE
