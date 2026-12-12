# Installing Fasetka

[Українською](install.md) · the same on the web: <https://fasetka.com/install.html>

Every file is on the [latest release](https://github.com/eneus/Fasetka/releases/latest) page; checksums are in
`SHA256SUMS.txt` there.

| System | File |
|---|---|
| Windows 10/11 x64 | `Fasetka-X.Y.Z-windows-x64-setup.exe` (installer) or `…-windows-x64.zip` (portable) |
| macOS 12+ (Intel and Apple Silicon) | `Fasetka-X.Y.Z-macos-universal.dmg` |
| Ubuntu, Debian, Mint | the apt repository below, or `fasetka_X.Y.Z_amd64.deb` |
| Fedora, openSUSE | the dnf / zypper repository below, or `fasetka-X.Y.Z-1.x86_64.rpm` |
| Any Linux (glibc 2.35+) | `Fasetka-X.Y.Z-x86_64.AppImage` or `…-linux-x86_64.tar.gz` |

## Linux from the Fasetka repository (updates with the system)

Ubuntu, Debian, Linux Mint:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://fasetka.com/fasetka.gpg | sudo tee /etc/apt/keyrings/fasetka.gpg >/dev/null
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/fasetka.gpg] https://fasetka.com/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/fasetka.list
sudo apt update && sudo apt install fasetka
```

Fedora:

```bash
sudo curl -fsSL -o /etc/yum.repos.d/fasetka.repo https://fasetka.com/rpm/fasetka.repo
sudo dnf install fasetka
```

openSUSE:

```bash
sudo rpm --import https://fasetka.com/fasetka.asc
sudo zypper addrepo https://fasetka.com/rpm/fasetka.repo
sudo zypper refresh && sudo zypper install fasetka
```

The packages put Fasetka in the applications menu and turn on file-manager thumbnails. Remove with
`apt remove fasetka`, `dnf remove fasetka` or `zypper remove fasetka`. A single `.deb` / `.rpm` from the release
page installs the same way (`sudo apt install ./fasetka_*.deb`, `sudo dnf install ./fasetka-*.rpm`) but does not
update itself.

## Linux: AppImage and tar.gz

```bash
chmod +x Fasetka-*-x86_64.AppImage && ./Fasetka-*-x86_64.AppImage
./Fasetka-*-x86_64.AppImage --install-desktop       # menu entry for this user
./Fasetka-*-x86_64.AppImage --install-thumbnailer   # thumbnails (asks for sudo)
```

No `libfuse2` needed. The tar.gz unpacks to a folder; run `bin/fasetka` (README.txt inside).

## Windows

Run `…-setup.exe`. It asks whether to install for you only (no administrator rights,
`%LOCALAPPDATA%\Programs\Fasetka`) or for everyone. It adds Fasetka to the Start menu, to "Open with" for every
format it reads (it never takes over the default program) and, if ticked, Explorer thumbnails. Uninstall from
Settings → Apps; it asks whether to remove your settings too.

The builds are not signed yet, so SmartScreen shows "Windows protected your PC" once: **More info → Run anyway**.

Portable: unzip `…-windows-x64.zip` anywhere and run `fasetka.exe`.

## macOS

Open the `.dmg` and drag **Fasetka** into **Applications**. The app is not signed by Apple yet: the first time,
right-click it → **Open** → **Open**. On macOS 15 that is not offered: try to open it once, then System Settings →
Privacy & Security → **Open Anyway**. Or in Terminal: `xattr -dr com.apple.quarantine /Applications/Fasetka.app`.

## Settings

Settings and the recent list: `~/.local/share/Fasetka/Fasetka/` (Linux), `%APPDATA%\Fasetka\Fasetka\` (Windows),
`~/Library/Application Support/Fasetka/Fasetka/` (macOS).
