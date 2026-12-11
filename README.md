# Mosaic-Releases
Downloads and updates for Mosaic, a desktop app for creators. Get the latest version for Windows, Mac or Linux from Releases.
# Mosaic

The thumbnail for Thursday's video is somewhere in Downloads, the notes from the client call are spread across three apps, and your editor is still waiting on a file you sent in a chat a fortnight ago. Mosaic is a desktop app that puts all of that in one place.

It's made for content creators, designers, developers and anyone else juggling projects, notes and a Downloads folder that never stops filling up. It runs on Windows, Mac and Linux.

## What's inside

- **Projects and boards.** A board for every project with To Do, In Progress, Review and Done columns, due dates, priorities, and templates for videos, podcasts, brand work and app releases.
- **Notes.** Quick notes with headings, checklists and code, pinned and linked to the project they belong to.
- **File sorting.** Mosaic watches folders such as Downloads and files new arrivals where they belong, using rules you set. You can preview every move first and undo any of them.
- **Sync.** Your projects, notes and rules follow you between computers through a small server you host yourself, either from Mosaic or on a home server.
- **Mo-Share.** Team rooms for sharing files, screenshots, screen recordings, voice messages and GIFs. Keep a friends list and add the people you work with to any team.
- **Calls.** Video calls for up to eight people in any Mo-Share room, with screen sharing and the chat beside you, and one-to-one calls that ring your friends.
- **Mo-Rec.** Link a YouTube or Twitch channel to watch it grow, manage videos and streams, and post new uploads and milestones to a room.
- **Mo-Admin.** Moderation for your teams: bots, moderators, reports, join approvals and a full log.

## Download

Get the latest version from **[Releases](../../releases/latest)** and pick the file for your computer:

| Your computer | Download |
| --- | --- |
| Windows 10 or 11 | `Mosaic-Setup-<version>.exe` |
| Mac with Apple silicon (M1 and later) | `Mosaic-<version>-mac-arm64.zip` |
| Mac with an Intel processor | `Mosaic-<version>-mac-x64.zip` |
| Linux (most distributions) | `Mosaic-<version>-x86_64.AppImage` |
| Debian, Ubuntu, Mint or Pop!_OS | `mosaic-desk_<version>_amd64.deb` |
| Fedora or openSUSE | `mosaic-desk-<version>.x86_64.rpm` |
| Arch, Manjaro or EndeavourOS | `mosaic-desk-<version>-x64.pacman` |
| Any other Linux | `Mosaic-<version>-linux-x64.tar.gz` |

Not sure which Mac you have? Open the Apple menu and choose **About This Mac**. If it says **Chip** followed by Apple M1, M2, M3 or later, use the arm64 file. If it says **Processor** and mentions Intel, use the x64 one.
## Join the testers

Found a bug or have an idea? Come and tell us on the **[Mosaic Discord](https://discord.gg/QDqZAgAvj)**. It's where new versions are announced, bugs get reported and ideas get talked through.
## Opening it for the first time



Mosaic isn't signed with a paid Apple or Microsoft developer certificate yet, so your computer asks you to confirm the first time you open it. You only do this once.

**Windows.** If a blue box says "Windows protected your PC", click **More info**, then **Run anyway**.

**Mac** (macOS 12 Monterey or later). Unzip the download, drag **Mosaic** into **Applications** and open it from there. When macOS says it can't check the app:

- *macOS 15 Sequoia and later:* click **Done**, open **System Settings > Privacy & Security**, scroll down to the message about Mosaic, click **Open Anyway** and confirm with your password.
- *macOS 14 Sonoma and earlier:* right-click Mosaic in Applications, choose **Open**, then **Open** again.

If macOS says Mosaic "is damaged and can't be opened", nothing is actually wrong with it. macOS puts that flag on downloaded apps. Open Terminal, run this, then open Mosaic again:

```bash
xattr -cr /Applications/Mosaic.app
```

**Linux.** Make the AppImage executable and run it:

```bash
chmod +x Mosaic-*-x86_64.AppImage && ./Mosaic-*-x86_64.AppImage
```

If it doesn't start, install FUSE 2 (`sudo apt install libfuse2`, or `libfuse2t64` on Ubuntu 24.04 and later). The `.deb` opens in your software centre, or you can install it with `sudo apt install ./mosaic-desk_*_amd64.deb`.

On Fedora, install the `.rpm` with `sudo dnf install ./mosaic-desk-*.x86_64.rpm` (or `sudo zypper install` on openSUSE). On Arch and its relatives, use `sudo pacman -U mosaic-desk-*-x64.pacman`. The `.tar.gz` needs no installing: unpack it anywhere and run the `mosaic` file inside.

## Updates

Once it's installed, Mosaic keeps itself up to date. When a new version comes out, it downloads it in the background, checks it, and puts an orange dot on the round Mosaic button. Click **Restart to update** when it suits you. Your projects, notes, settings and sign-ins carry over.

If you installed the `.rpm`, the Arch package or the `.tar.gz`, Mosaic can't swap itself out, so it tells you a new version is ready and gives you a **Download** button instead.

## Checking a download

Each release includes `SHA256SUMS.txt`, which lists a fingerprint for every file. To make sure your download arrived intact, compare its fingerprint with the one in the list:

- Windows (PowerShell): `Get-FileHash .\Mosaic-Setup-<version>.exe`
- Mac: `shasum -a 256 Mosaic-<version>-mac-arm64.zip`
- Linux: `sha256sum -c SHA256SUMS.txt --ignore-missing`

