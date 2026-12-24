<p align="center"><img src="assets/icon.png" width="96" alt=""></p>

<h1 align="center">Drive Mapper</h1>

<p align="center">Your fileserver as a drive in <b>Explorer</b> and <b>Finder</b> — over <b>SMB, SFTP, FTP/FTPS or NFS</b>. Files download when you open them, work offline, and every change goes back to the server.</p>

<p align="center">
  <a href="https://zaaz.co.za/drivemapper/"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/HybridRCG/DriveMapper/releases/latest"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="https://zaaz.co.za/drivemapper/licence/"><b>My licence</b></a>
</p>

<p align="center">
  <a href="https://buymeacoffee.com/hybridrcg"><img src="https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png" alt="Buy Me A Coffee" height="41"></a>
</p>

<p align="center"><img src="docs/screenshots/mac-drives-light.png" width="820" alt="Drive Mapper on a Mac: three drives connected over the office LAN, one file saving to the server, two folders kept offline"></p>

## Download

Always the newest version:

| | |
|---|---|
| **Windows 10/11** | [Drive-Mapper-Windows-Setup.exe](https://github.com/HybridRCG/DriveMapper/releases/latest/download/Drive-Mapper-Windows-Setup.exe) |
| **Mac** (Apple silicon and Intel) | [Drive-Mapper-Mac.dmg](https://github.com/HybridRCG/DriveMapper/releases/latest/download/Drive-Mapper-Mac.dmg) |
| **Linux** (Ubuntu, Zorin, Mint, Debian) *(new)* | [Drive-Mapper-Linux.deb](https://github.com/HybridRCG/DriveMapper/releases/latest/download/Drive-Mapper-Linux.deb) · any other Linux: [Drive-Mapper-Linux.AppImage](https://github.com/HybridRCG/DriveMapper/releases/latest/download/Drive-Mapper-Linux.AppImage) |

Linux: install the .deb with `sudo apt install ./Drive-Mapper-Linux.deb` (it brings in `gvfs-backends` and `gvfs-fuse`). Drives appear in the Files sidebar and under `~/Drive Mapper`.

Installed copies update themselves. Older versions and change notes are under [Releases](https://github.com/HybridRCG/DriveMapper/releases). One download works on every Mac; links to the older Apple silicon / Intel downloads still work and give the same file.

To check a download is the real file, compare its SHA-256 fingerprint with the one listed in the release notes (also in `SHA256SUMS.txt`): on a Mac `shasum -a 256 ~/Downloads/Drive-Mapper-Mac.dmg`, on Windows in PowerShell `Get-FileHash $HOME\Downloads\Drive-Mapper-Windows-Setup.exe`.

## What it does

- **Shares appear as drives** — a drive letter in Explorer, an entry in the Finder sidebar on a Mac (also added to Path Finder's favourites). Browse, open, save, copy, rename and delete as usual.
- **Cloud files on Windows** *(beta)* — optionally the drives work like OneDrive: cloud and tick icons and *Always keep on this device* in Explorer, while the drive letters stay the same, so Word, Excel and Access (mail merge, linked workbooks) see ordinary files.
- **Download on open** — browsing shows every file without downloading anything; a file is fetched the first time you open it.
- **Offline copies** — opened files stay on the computer (7 days after last use by default) so they open instantly and work without a connection.
- **Keep offline** *(licence)* — choose folders to keep on the computer in full, kept up to date automatically.
- **Folder sync** — keep a folder on this computer and a folder on a drive the same, both ways: for a program that needs its files in a local folder while other programs or people use them on the server. Sync the whole folder or tick only some of the folders inside it. New files, changes and deletes go both ways; if a file changed on both sides, both versions are kept. Shows live progress with the time left, and can be paused or stopped at any time.
- **Every change goes back** — saves, new files and folders, renames and deletes reach the server within seconds; changes made offline are sent when the server is back.
- **Never overwrites someone else's work** — if a file changed on the server while you were editing it, your version is saved next to it as *"Name (Riaan's copy …)"*.
- **Deletes are recoverable** — deleted files go to a recycle folder on the share (optional).
- **SMB, SFTP, FTP/FTPS or NFS** — a Windows share or NAS, a Linux server over SSH, an FTP server or web host, or an NFS export. Pick the type and Drive Mapper asks only what that type needs (password or SSH key file, FTPS encryption, NFS version). Mix types freely: each connection's folders become drives.
- **Safe connections** — SSH host keys and self-signed FTPS certificates are remembered the first time and checked every time after, so you'll know if a server is ever swapped out.
- **Office, home or on the road** — connects over the office LAN, Tailscale or NetBird, whichever works best, and switches automatically when one drops — or back to the office LAN when you return, without the drives disconnecting.

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/screenshots/windows-drives-dark.png" alt="Windows, dark mode: drives O:, P: and S:"><br><sub><b>Windows</b> — each share is a drive letter. Dark mode follows the system.</sub></td>
<td width="50%"><img src="docs/screenshots/mac-keep-offline.png" alt="Keep offline: choose folders to keep on the computer"><br><sub><b>Keep offline</b> — tick folders to keep on the computer and in sync.</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/mac-settings-connection.png" alt="Connection settings: connection type, LAN, Tailscale and NetBird addresses, and more connections folded away"><br><sub><b>Connection</b> — SMB, SFTP, FTP or NFS over office LAN, Tailscale or NetBird; the fastest path wins. Each connection folds away to one status line.</sub></td>
<td><img src="docs/screenshots/windows-settings-shares.png" alt="Shared folders: add drives from the server's list"><br><sub><b>Shared folders</b> — pick shares from the server and choose drive letters.</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/windows-settings-foldersync-dark.png" alt="Folder sync: a local folder kept the same as a folder on a drive, with progress and recent changes"><br><sub><b>Folder sync</b> — a folder on this computer and one on the drive kept the same both ways, with progress, time left and recent changes.</sub></td>
<td><img src="docs/screenshots/windows-settings-foldersync-picker-dark.png" alt="Choosing where on the drive the folders go"><br><sub><b>Choose where it goes</b> — pick the place on the drive, or make a new folder there, and see the exact destination before you start.</sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/screenshots/mac-activity.png" alt="Activity: saves, downloads, renames, deletes and a conflict copy"><br><sub><b>Activity</b> — every download, save, rename and delete, including when a colleague changed a file you were editing and your version was saved as a copy.</sub></td>
</tr>
</table>

<sub>Screenshots use made-up example data.</sub>

## Free and supporter versions

Drive Mapper is **free for one drive**. A **[supporter licence ($5)](https://buymeacoffee.com/hybridrcg/e/591363)** unlocks **unlimited drives** and **Keep offline folders** on up to **5 computers**, and removes the reminders. The key arrives by email — paste it under **Settings › About**. See and manage the computers on your key at [zaaz.co.za/drivemapper/licence](https://zaaz.co.za/drivemapper/licence/).

**Lost your key?** In the app under **Settings › About**, or on the [licence page](https://zaaz.co.za/drivemapper/licence/): enter the email you bought with, type in the 6-digit code that arrives, and your key is back.

## Installing

**Windows** — run the installer.

**Mac** — open the `.dmg` and drag **Drive Mapper** into **Applications**. If macOS says the app "is damaged", open Terminal, type `cd /Applications`, then run this and open it again:

```sh
xattr -cr Drive\ Mapper.app/
```

(The app is not signed with an Apple Developer certificate, so macOS needs this once after the first install. Updates take care of it themselves.)

Then open Drive Mapper, choose the connection type (SMB, SFTP, FTP or NFS) and enter the address and login under **Settings › Connection** — use **Add Connection** for more servers — and add your drives under **Settings › Shared folders**.

**NFS on Windows** needs *Client for NFS* (Windows Pro or Enterprise: *Turn Windows features on or off › Services for NFS*).

## Roadmap

Things still to do:

- [ ] **Android app**: browse your Drive Mapper shares from an Android phone or tablet, open files on demand and keep chosen folders offline.
- [ ] **iPhone app**: the same for iPhone and iPad, with the shares in the Files app.

## Support

Questions and licensing: Riaan Grobler, Groblers CSS. More about Drive Mapper at [zaaz.co.za/drivemapper](https://zaaz.co.za/drivemapper/).
If Drive Mapper saves you time, [buy me a coffee](https://buymeacoffee.com/hybridrcg) ☕

## Licence

Drive Mapper © 2026 Riaan Grobler, trading as Groblers CSS. All rights reserved.
The installers are free to download; use is subject to the [licence notice](LICENSE). The source code is not public.
