# TomeShelf Support

TomeShelf is an Audiobookshelf client for iPhone, iPad, Mac and Linux. Here is how to get help, report a problem, or ask for a feature.

Last updated: December 31, 2026

## Getting help

For a problem, open an issue on GitHub:

**https://github.com/Tuareg0xFFFF/TomeShelf-PUB-/issues**

For a question or an idea, start a discussion:

**https://github.com/Tuareg0xFFFF/TomeShelf-PUB-/discussions**

## Before you open an issue

Most problems turn out to be connection or server-side issues. Please check:

1. Your Audiobookshelf server is reachable from the same device: open its address in a browser on the same network.
2. Your username, password or API key, and the server address, are correct.
3. You are running a supported Audiobookshelf version (see https://www.audiobookshelf.org).
4. You have the latest TomeShelf: from the App Store on Apple devices, or `tomeshelf-cli update --check` on Linux.

## Reporting a bug

Please include:

- **TomeShelf version:** shown at the bottom of the sidebar. On Linux, `tomeshelf-tui --version` prints it too.
- **Device and system:** iOS, iPadOS or macOS version and device model; on Linux, the distribution, the CPU (x86_64 or aarch64) and your terminal.
- **Audiobookshelf server version**
- **Steps to reproduce**, what you expected, and what happened
- **Screenshots or a screen recording**, if they help
- **On Linux**, for playback, download or sync problems: the relevant lines from `~/.local/state/tomeshelf/daemon.log`

Do **not** post your server address, username, password, API key or sign-in token in a public issue. Logs can contain your server's address, so replace it before pasting.

## Frequently asked questions

**Does TomeShelf work without an Audiobookshelf server?**
No. TomeShelf is a client for Audiobookshelf and needs a running server. Learn more at https://www.audiobookshelf.org.

**What does it cost?**
On iPhone, iPad and Mac, TomeShelf is free to download and use. One optional purchase, TomeShelf Pro (US $4.99), adds downloads and the Offline Library. You pay once for iPhone, iPad and Mac, with no subscription. Prices in other countries can differ. The Linux version is free, with everything included.

**What does TomeShelf Pro add?**
Two features that let you listen without a connection:

- **Downloads:** save a book or a podcast episode on your device.
- **Offline Library:** keep all the books of a server on your device.

Everything else is free. TomeShelf plays the books and podcasts on your own Audiobookshelf server, and Pro does not add any.

**I bought TomeShelf before it was free. Do I pay again?**
No. If you got TomeShelf from the App Store before it became free on December 30, 2026, you already have Pro. Update to the latest version, and look at "TomeShelf Pro" in the server list. It says "Unlocked. You bought TomeShelf before it was free." If it does not, select "Restore Purchases" there.

**I bought TomeShelf Pro. How do I get it on my other devices?**
Use the same Apple Account for the App Store on each device. If Pro is still locked, select "Restore Purchases" under "TomeShelf Pro" in the server list.

**Which Linux systems does it run on?**
x86_64 or aarch64 with glibc 2.39 or newer: Ubuntu 24.04+, Debian 13+, Fedora 40+, and rolling distributions such as Arch. It needs mpv, libsecret, sqlite and dbus; the installer checks for them and tells you what to install. Installing, updating and removing are covered in the [README](README.md#linux).

**Can I use more than one server?**
Yes. Add as many as you like; each keeps its own library and downloads.

**Can I keep listening with the Linux app closed?**
Yes. Run `tomeshelf-cli serve` in its own terminal or tmux pane. The app attaches to it, and quitting the app leaves playback running.

**Does TomeShelf send my data anywhere?**
Only to your Audiobookshelf server, plus Apple's podcast directory when you use Discover, a podcast's feed when you preview a show, and GitHub for update checks on Linux. On Apple devices, the App Store handles the purchase of TomeShelf Pro. See [PRIVACY.md](PRIVACY.md).

**How do I delete my data?**
Remove the server in TomeShelf. The details for each platform are in [PRIVACY.md](PRIVACY.md#deleting-your-data).

**Where do I find my server's address?**
Whoever set up your Audiobookshelf server chose it. If that isn't you, ask them.

## Feature requests

Open an issue whose title starts with "Feature request:", and describe what you are trying to do.

## Privacy

See [PRIVACY.md](PRIVACY.md) for the privacy policy.
