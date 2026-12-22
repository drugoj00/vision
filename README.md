[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md)

🌐 All our programs: https://drugoj00.github.io/ · Telegram channel: https://t.me/PhoneInWindowSound

# Vision

**Vision contains no video or audio content and no links to content.** **Screenshots are shown solely to demonstrate the app's features: the channels in them are not included in Vision, users add their own playlists.**

Media player for Android phones and TV boxes: torrents, IPTV playlists of your own, network folders, auto volume. Own engine, no ads.

Vision plays video, audio and TV channels from files, links, playlists, network folders (SMB, WebDAV, DLNA, FTP, SFTP) and torrents, with playback while downloading. Add your own playlist (a link or an M3U, M3U8, XSPF or PLS file) and the channels appear as tiles with logos. Auto Volume keeps the sound even and tames loud commercials. Paste a link, open a file or a playlist, press play.

**Vision provides no content. The user is responsible for complying with the copyright laws of their country.**

⭐ If the app is useful, please star this repository: it costs nothing and helps other people find it.

## Download

**Version 7.0.** [Vision-7.0.apk](https://github.com/drugoj00/vision/releases/download/v7.0/Vision-7.0.apk) · [Releases](https://github.com/drugoj00/vision/releases)

SHA-256: `1e802523bed529d4633cab34bfbece52a6dfb2b701eccc7d23dd05bc3be11ed9`

Not on Google Play: download the APK here. Android may warn about installing from an unknown source.

## What's new in 7.0

Your own language: the interface can be translated into any language, including automatic translation (Settings, “General”, “Language”)  
The “About” block is now the last one in the settings

## What was new in 6.0
- The Vision server is back on port 8090: apps that look for a server at 127.0.0.1:8090 connect without any setup
- If another torrent server is already installed on the device, the Vision service turns on by itself and takes port 8090 as soon as it is free
- For other apps, uploading a .torrent file and the download state were added; the list of torrents is kept after a restart, and removing a torrent removes it completely
- Vision fully replaces a separate torrent server: other apps need no input, and after the update the separate server can be deleted

## What was new in 5.0

- Your own picture as the home screen background: Settings, “General”, button “Your own picture”
- If the system window for installing an update does not open, the app tries the ordinary install window and states a clear reason
- If the update is refused, the update window has the buttons “Open file in installer” and “Save to Downloads”

**Fixed:**

- Updating on TV boxes and car units silently hung when the system install window did not open

## What was new in 4.0

- “List” and “Compact” channel views are smoother, long names wrap to a new line
- From the channel list the remote reaches the gear and the star, adds a channel to favorites and edits it
- The list can be dragged with a mouse and scrolled with the wheel
- Horizontal and vertical mirror are separate menu items
- A “What Vision can do” screen appears after a fresh install
- If an update cannot be verified, the app says so
- Clearer switches: on is filled, off is outlined
- Empty “Movies” and “Series” filters have their own messages
- By default the app asks again how to open a new torrent
- A removable “Open cinema” list: open Blender movies and a 1951 film
- “Playlist rules” hide channels by a mark or sort them into categories
- “Watch in…” opens a movie title in another app
- External engine channel modes and a panel over Google TV search (off by default)
- The built-in server now uses port 8190. If you connected on 8090, use the new address or set 8090 back in Settings
- Names of third-party apps are replaced with neutral words
- Storage in Settings: SD, USB and hard drives with file system and free space, a clear reason when writing is not possible, buttons “Cache here”, “Downloads here” and “Access to all files”

**Fixed:**

- A mouse click on the time next to the seek bar no longer jumps to the end of the movie
- The row selected with the remote in list dialogs has a visible turquoise frame
- “Clear list” is no longer cut off in portrait

## What was new in 3.0

- Magnet links open in Vision right away, no system "Open with" dialog (unless you picked a different mode yourself)
- "All / Movies / Series" filter in History and Favorites
- TMDB posters and ratings: enter your own free key in Settings → Sources and downloads
- Detailed download notification in the shade: name, percent, its own progress bar and time left for each download
- Fixed: Android's "not compatible with 16 KB memory pages" warning on newer devices

## What was new in 2.0

- Playlist wizard: add a link or a file from a phone by a QR code
- Smooth work: channel tiles scroll without stutter, logos load in the background

## What was new in 1.0

- Channels as tiles with logos: 3 columns or more in portrait and 6 or more in landscape on phones; add your own playlist by link or from a file
- "Window": own floating window (move, resize, remote control)
- "Hardware+" decoder: AC3, E-AC3, DTS passthrough, video in software when the box cannot handle it
- Compact player panel: buttons are configurable, the rest go to the menu
- Player panel with adjustable transparency, text on its own backing
- Panel text size is adjustable; text is thinner and smaller
- Bottom tab bar on phones: Home, Channels, Sources, Downloads, History, Settings
- Torrents by magnet or .torrent, playback while downloading; episodes with watch progress and auto-play of the next one
- Auto Volume: TV mode cuts loud commercials
- Own downloader: HTTP(S) links and torrents (magnet, .torrent) into a chosen folder, file selection, queue, pause and resume, speed limit
- Playlist wizard: step-by-step adding for beginners (link, file, archive, clipboard, list of addresses)
- Playlists from archives (ZIP, GZ…) are added by themselves
- Passthrough sound "RAW via PCM" and "Convert to AC3" for receivers
- IPTV playlists, favorites, search, TV guide, a mark on dead channels, own playlists with an editor
- Sources: SMB, WebDAV, DLNA, FTP, SFTP and device folders
- Swipe gestures, A-B repeat, bookmarks, speed 0.25-4x, "What's new" window on update
- Settings in groups with search, backup and restore; Russian, Ukrainian and English, light, dark and black themes

## Features

- **Torrents.** A magnet link, a .torrent file or link, or "Share" from another app. The file list comes first, then only the chosen file is downloaded, in a window around the playback position. Seek anywhere.
- **Series.** Watch progress bar, "Continue" and auto-play of the next episode.
- **Player.** Media3 with external subtitles (.srt, .ass, .vtt), audio and subtitle tracks, screen size modes, speed 0.25-4x, A-B repeat, bookmarks, picture rotation, volume gain up to 200%, swipe gestures, sleep timer. A compact control panel with configurable buttons. Remote, touch and mouse.
- **Window.** The video over other apps in an own floating window with move, resize and remote control.
- **Decoders.** "Auto", "Hardware", "Hardware+" (AC3, E-AC3, DTS passthrough, video in software if the box cannot handle it) and "Software"; AV1.
- **Auto Volume.** A TV mode that tames loud commercials; a switch in settings and in the Audio panel.
- **IPTV.** M3U, M3U8, XSPF and PLS playlists, groups, favorites, search, an XMLTV guide, a mark on dead channels; channels as tiles with logos or a list (3 columns or more in portrait and 6 or more in landscape on phones); own playlists with an editor.
- **Sources.** SMB, WebDAV, DLNA, FTP, SFTP and device folders; "Video" and "Audio" collections.
- **Downloads.** Torrents and files by links into a chosen folder.
- **Engine.** Speed limits, connections, port, DHT and LSD, mobile network, buffer ahead, cache on device memory or an external drive.
- **Phones, TV boxes and car head units.** Touch, mouse and remote control; a large interface on big screens.
- **Settings.** Nine groups with search, full backup and restore. Russian, Ukrainian and English; light, dark and black themes.
- **Updates.** Update check on GitHub with a file check and a "What's new" window.

## Requirements and limits

- Android 6.0 or newer (ARMv7, ARM64, x86_64). Permissions: network, notifications (Android 13 and newer), start at boot.
- Internet is needed for torrents and IPTV. In countries that prohibit torrents they are blocked until confirmation; the country is detected offline. NFS is not supported.
- Software AV1 on weak boxes: 720p plays smoothly, 1080p drops frames, 4K is too heavy.
- The floating window needs "Display over other apps".
- Tested on an Android 15 phone and a TV box. Not verified: car head units, Stalker portals, TV guide archives (zip, JTV), reminders, external-drive cache, Dolby/DTS passthrough on real HDMI equipment.

## Screenshots

Taken in the light theme; the interface language in them is Russian.

<p>
<img src="https://raw.githubusercontent.com/drugoj00/vision/main/screenshots/en/1-player.png" width="600">
</p>

<p>
<img src="https://raw.githubusercontent.com/drugoj00/vision/main/screenshots/en/2-home.png" width="200"> <img src="https://raw.githubusercontent.com/drugoj00/vision/main/screenshots/en/3-channels.png" width="200"> <img src="https://raw.githubusercontent.com/drugoj00/vision/main/screenshots/en/4-channels-list.png" width="200">
</p>

<p>
<img src="https://raw.githubusercontent.com/drugoj00/vision/main/screenshots/en/3b-channels-landscape.png" width="600">
</p>

<p>
<img src="https://raw.githubusercontent.com/drugoj00/vision/main/screenshots/en/11-settings.png" width="200"> <img src="https://raw.githubusercontent.com/drugoj00/vision/main/screenshots/en/14-dark-channels.png" width="200">
</p>

## License

Proprietary license, see [LICENSE](LICENSE): all rights reserved; free for personal use, no ads; redistribution only in the original unmodified form with the author named. Third-party libraries keep their own licenses: libtorrent4j (MIT), libtorrent (BSD-3), Media3 (Apache-2.0), FFmpeg (LGPL-2.1+). The demo video in the screenshots is "Big Buck Bunny" by Blender Foundation (CC BY 3.0); the torrent in the screenshots is "Sintel" (CC BY 3.0).
