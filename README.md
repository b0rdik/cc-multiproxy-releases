# cc-multiproxy releases

Signed builds of cc-multiproxy, a macOS menu-bar app that keeps Claude Desktop
on a VPN. The source code is private; this repository holds only releases.

Installed copies update themselves from here. Every release has a
`latest.json` feed signed with an Ed25519 key; the app installs an update only
if that signature, the archive's SHA-256, and the app's code-signing team all
match.

## Install

1. Download `cc-multiproxy-<version>-macos-arm64.zip` from the latest release.
2. Unzip it and move `cc-multiproxy.app` to **Applications**.
3. The first time, right-click the app and choose **Open**.

Requires a Mac with Apple Silicon and macOS 14 or later.
