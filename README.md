<p align="center">
  <a href="https://github.com/8ug8ird/ByeBlocked">
    <img src="assets/0.png" alt="ByeBlocked" width="800">
  </a>
</p>

<div align="center">

[![BetterDiscord](https://img.shields.io/badge/BetterDiscord-Plugin-007BFF?style=for-the-badge&logo=discord&logoColor=white)](https://betterdiscord.app)
[![Latest Release](https://img.shields.io/github/v/release/8ug8ird/ByeBlocked?style=for-the-badge&label=Latest%20Release&color=007bff)](https://github.com/8ug8ird/ByeBlocked/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/8ug8ird/ByeBlocked/total?style=for-the-badge&label=Downloads&color=007bff)](https://github.com/8ug8ird/ByeBlocked/releases)
[![License](https://img.shields.io/badge/License-GPL--3.0-007bff?style=for-the-badge)](https://github.com/8ug8ird/ByeBlocked/blob/main/LICENSE)

A BetterDiscord plugin that extends Discord's blocking behavior to hide and silence blocked users.

[Download](https://github.com/8ug8ird/ByeBlocked/releases/latest) · [Report an issue](https://github.com/8ug8ird/ByeBlocked/issues) · [Contribute](https://github.com/8ug8ird/ByeBlocked/pulls) · [Discord](https://discord.gg/ND2sCRFB72) · [Discussions](https://github.com/8ug8ird/ByeBlocked/discussions)

</div>

<br>

> [!WARNING]
> **Future Discord client compatibility**
>
> Discord has announced plans to replace its Electron desktop client with a native Rust client. ByeBlocked depends on BetterDiscord and the current client’s internals, so it will not automatically be compatible with the replacement.
>
> Future support will depend on whether BetterDiscord or another suitable integration becomes available. A rewrite of ByeBlocked alone would not resolve this dependency.
>
> [Discold Desktop](https://github.com/8ug8ird/Discold-Desktop) is a companion Windows project that preserves Discord’s Electron client with BetterDiscord support, so you can keep using ByeBlocked there. Its continued compatibility depends on Discord’s servers continuing to accept the preserved client.
>
> ByeBlocked has not been discontinued. Development continues for the current client, and this notice does not indicate a current compatibility issue.

<br>

## Features

- **Messages** - Hides messages, mentions, reactions, forum posts, and pins from blocked users.
- **Voice & Calls** - Hides and mutes blocked users in voice, silences join/leave sounds, and ignores their calls.
- **Visibility** - Keeps blocked users out of member lists, group DMs, events, and suggestions.
- **Notifications** - Suppresses unread indicators caused only by blocked users.

<br>

<p align="center">
  <img src="assets/Discord_ubFapzaaLs-output.gif" width="850" alt="ByeBlocked demonstration">
</p>

## Installation

Requires [BetterDiscord](https://betterdiscord.app).

1. Download `ByeBlocked.plugin.js` from the [latest release](https://github.com/8ug8ird/ByeBlocked/releases/latest).
2. Open **Discord Settings → Plugins → Open Plugins Folder**.
3. Move the file into the folder and enable **ByeBlocked**.

<br>

> [!WARNING]
> BetterDiscord modifies the Discord client and violates Discord's Terms of Service. Use at your own risk.

<br>

[GPL-3.0](LICENSE) © [8ug8ird](https://github.com/8ug8ird)
