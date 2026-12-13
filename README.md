# Graphite desktop

Downloads of the Graphite desktop app: a chat client for your agent. Graphite updates itself: when a new version
is ready it says "Update available" and installs it when you click "Restart to update".

## Download

| System                                         | File                                                                                                                                     |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| macOS 10.13 or later (Apple Silicon and Intel) | [Graphite-macOS-universal.dmg](https://github.com/whybutter/graphite-releases/releases/latest/download/Graphite-macOS-universal.dmg)     |
| Windows 10 or 11 (64-bit)                      | [Graphite-Windows-x64-setup.exe](https://github.com/whybutter/graphite-releases/releases/latest/download/Graphite-Windows-x64-setup.exe) |
| Linux x86_64 (AppImage, any distribution)      | [Graphite-Linux-x86_64.AppImage](https://github.com/whybutter/graphite-releases/releases/latest/download/Graphite-Linux-x86_64.AppImage) |
| Debian, Ubuntu (x86_64)                        | [Graphite-Linux-amd64.deb](https://github.com/whybutter/graphite-releases/releases/latest/download/Graphite-Linux-amd64.deb)             |

These links always point at the latest version. Older versions and the release notes are on the
[Releases](https://github.com/whybutter/graphite-releases/releases) page.

## First launch

The app is not signed with an Apple or Microsoft certificate yet, so the system asks once before it opens it.

**macOS.** Open the `.dmg` and drag Graphite to Applications. The first time, macOS says it can't verify the
developer:

- macOS 14 and earlier: right-click (or Control-click) Graphite in Applications, choose **Open**, then **Open**
  again.
- macOS 15 and later: open Graphite once and close the warning, then go to **System Settings > Privacy &
  Security**, scroll to the message about Graphite and click **Open Anyway**.

If macOS says the app "is damaged", run this once in Terminal, then open it again:

```sh
xattr -dr com.apple.quarantine /Applications/Graphite.app
```

**Windows.** Microsoft Defender SmartScreen may say "Windows protected your PC". Click **More info**, then **Run
anyway**. The installer then installs Graphite for your user.

**Linux.** AppImage: make it executable (`chmod +x Graphite-Linux-x86_64.AppImage`) and run it. Debian or
Ubuntu: `sudo apt install ./Graphite-Linux-amd64.deb`.

## Updates

Graphite checks for a new version shortly after it starts and every few hours, downloads it in the background,
then offers "Restart to update". "Later" hides it until the next version; "Check for updates" in the account menu
checks right away. Every update is signed, and the app installs only updates signed with Graphite's key.

The app's source is not public; this repository only holds its releases.
