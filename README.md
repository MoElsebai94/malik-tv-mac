# Malik-TV for Mac

A private family IPTV player. This page holds only the Mac application. It contains no IPTV account: you add your own on first open.

Needs macOS 13 (Ventura) or newer.

| Your Mac | File |
|---|---|
| Apple chip (M1, M2, M3, M4 ...) | `Malik-TV-arm64.dmg` |
| Intel | `Malik-TV-x64.dmg` |

Both files are under **Releases > Latest** on this page.

## If an AI agent (Claude) is installing this for you

The steps below are complete; nothing else on this page needs to be run. Ask the person before you start, and stop if any step fails.

1. Find the chip and the macOS version.
   ```bash
   uname -m
   ```
   ```bash
   sw_vers -productVersion
   ```
   `arm64` takes `Malik-TV-arm64.dmg`; `x86_64` takes `Malik-TV-x64.dmg`. Stop if macOS is older than 13.
2. Download the file for that chip and the checksum list into Downloads (replace `arm64` with `x64` on an Intel Mac).
   ```bash
   curl -fL -o ~/Downloads/Malik-TV-arm64.dmg https://github.com/MoElsebai94/malik-tv-mac/releases/latest/download/Malik-TV-arm64.dmg
   ```
   ```bash
   curl -fL -o ~/Downloads/SHA256SUMS.txt https://github.com/MoElsebai94/malik-tv-mac/releases/latest/download/SHA256SUMS.txt
   ```
3. Check the download. It must print `Malik-TV-arm64.dmg: OK` (or `Malik-TV-x64.dmg: OK`). Stop if it does not.
   ```bash
   cd ~/Downloads && shasum -a 256 --ignore-missing -c SHA256SUMS.txt
   ```
4. If Malik-TV is open, close it (this prints nothing and is safe when it is not running).
   ```bash
   pkill -x Malik-TV; true
   ```
5. Open the disk image, copy the app to Applications, close the disk image.
   ```bash
   hdiutil attach -nobrowse -readonly -mountpoint /tmp/malik-tv-dmg ~/Downloads/Malik-TV-arm64.dmg
   ```
   ```bash
   rm -rf /Applications/Malik-TV.app && ditto /tmp/malik-tv-dmg/Malik-TV.app /Applications/Malik-TV.app
   ```
   ```bash
   hdiutil detach /tmp/malik-tv-dmg
   ```
6. The app is not registered with Apple. Clear the download mark so macOS opens it without the "Apple could not verify" message.
   ```bash
   xattr -dr com.apple.quarantine /Applications/Malik-TV.app
   ```
7. Open it.
   ```bash
   open -a /Applications/Malik-TV.app
   ```
8. Tell the person: the window shows "Add your IPTV account". They type the server address, username and password from their IPTV provider themselves. Do not ask for or type those details.

## Installing by hand

1. Download the `.dmg` for your Mac and double-click it.
2. Drag **Malik-TV** onto **Applications**.
3. Open Malik-TV from Applications. The first time, macOS says it cannot check the app: click **Done**, open **System Settings > Privacy & Security**, scroll down, click **Open Anyway** and confirm.
4. Add your IPTV account.

## Good to know

- **One screen at a time.** The IPTV account plays on one device at once. If the TV is playing, the Mac cannot, and the reverse.
- **Your data** (account, settings, favourites) is kept in `~/Library/Application Support/Malik-TV`, never inside the app.
- **Home film rows and Malik-TV Kids** work straight away: a TMDB key comes inside the app, so Home shows trending and new films and series, and Kids checks the age of titles the provider adds later. A key typed in Settings > Discover (TMDB) is used instead of it.
- **Kids time:** Settings > Malik-TV Kids has one switch, "Unlimited watching" (no daily limit and no bedtime).
- **Update:** repeat the install; your settings are kept.
- **Remove:** quit Malik-TV and move it from Applications to the Bin. To erase its data too, delete `~/Library/Application Support/Malik-TV`.
- The app answers only on the Mac it runs on; other devices on the network cannot open it.

## Source and licence

Malik-TV is a modified version of a free-software program (changed since November 2026) and is licensed under the GNU General Public License v3.0 (see `LICENSE`). The source code of this Mac application is `Malik-TV-source.zip`, next to the app files under **Releases > Latest**. The app includes FFmpeg (GPL, from the `ffmpeg-static` and `@ffprobe-installer/ffprobe` packages) and Electron.
