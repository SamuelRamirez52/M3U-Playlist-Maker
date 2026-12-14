<h1 align="center">☾ Nocturne M3U Manager</h1>

<p align="center"><strong>A LOCAL MUSIC LIBRARY EXPERIENCE</strong></p>

<p align="center">
  <a href="https://samuelramirez52.github.io/M3U-Playlist-Maker/"><img src="https://img.shields.io/badge/OPEN%20WEB%20APP-Nocturne-8B6B9E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open Nocturne Web App"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/CHANGELOG-Version%20History-6D597A?style=for-the-badge" alt="Changelog"></a>
  <a href="https://t.me/SamuelRamirez52"><img src="https://img.shields.io/badge/TELEGRAM-Contact-333333?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.3.4-6D597A?style=for-the-badge" alt="Version 2.3.4">
  <img src="https://img.shields.io/badge/platform-Web-333333?style=for-the-badge" alt="Platform: Web">
  <img src="https://img.shields.io/badge/processing-Local-8B6B9E?style=for-the-badge" alt="Local processing">
</p>

<p align="center">Browse your music. Organize your library. Create your playlists.</p>

---

## About

Nocturne M3U Manager is a browser-based music library and playlist manager built around your local music collection. Browse tracks, inspect metadata and artwork, organize playlists, and export M3U files—all from your browser.

Nocturne processes selected music locally. Your library is not automatically uploaded to a server.

## Features

- **Music Library:** Browse tracks, albums, artists and genres.
- **Metadata & Artwork:** Read embedded tags and covers with TagLib-Wasm 2.5.0.
- **Advanced Sorting:** Organize tracks by metadata, including Album Artist → Album → Year → Disc → Track number.
- **Playlist Manager:** Create, rename, import, export and organize M3U playlists.
- **Pending Entries:** Preserve unmatched playlist entries, filter them and sort them using available metadata.
- **Playlist History:** Reorder entries, restore original order and recover previous playlist versions.
- **Library Tools:** Find possible duplicates, review statistics, compare playlists and repair pending entries.
- **Metadata Editor:** Export edited copies without overwriting original audio files.
- **Local Cache:** Reuse metadata and artwork from IndexedDB between scans.
- **Themes & Layout:** B&W Stock, Violet, Crimson, Blue and Custom accents, optional AMOLED black, and responsive desktop, tablet and mobile layouts.
- **Mini-player:** Integrated playback controls with a responsive layout.

## Supported Audio Formats

TagLib-Wasm can read metadata from a broad range of audio formats, including FLAC, MP3, WAV, M4A/MP4, OGG and APE. Metadata availability and browser playback support vary by format, browser and device.

## Getting Started

1. Open **[Nocturne M3U Manager](https://samuelramirez52.github.io/M3U-Playlist-Maker/)**.
2. Select your local music folder.
3. Wait for the library scan to finish.
4. Browse your collection, then create or import playlists.
5. Export your playlists as M3U files for your music player.

The browser may ask you to select the folder again after reloading. This is expected: browsers restrict persistent access to local folders.

## Privacy & Local Storage

- Selected music is processed locally in your browser.
- Music files, embedded artwork, playlists and diagnostic reports are not automatically uploaded.
- Playlists, history, favorites, collections, preferences and metadata/artwork cache are stored locally when browser storage is available.
- Diagnostic reports may contain file names and technical details; review them before sharing.
- Clearing the metadata/artwork cache does not delete playlists or original audio files.
- Metadata editing exports modified copies; it does not overwrite the originals.

## Compatibility & Limitations

- Requires a modern browser with JavaScript modules and IndexedDB.
- Folder selection and physical filename changes depend on browser support and explicit permissions.
- Physical renaming is available only where the File System Access API is supported. Existing destination files are not overwritten.
- Audio playback depends on the browser's codecs; reading metadata does not guarantee playback support for every format.

## Technology

- HTML, CSS and JavaScript (ES modules)
- [TagLib-Wasm](https://github.com/taglib/taglib)
- IndexedDB
- Browser File APIs
- M3U playlist format

---

## Links

<p align="center">
  <a href="https://samuelramirez52.github.io/M3U-Playlist-Maker/"><img src="https://img.shields.io/badge/OPEN%20WEB%20APP-Launch%20Nocturne-8B6B9E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Launch Nocturne"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/CHANGELOG-All%20Releases-6D597A?style=for-the-badge" alt="All releases"></a>
  <a href="https://t.me/SamuelRamirez52"><img src="https://img.shields.io/badge/TELEGRAM-Contact%20Samuel-333333?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram contact"></a>
</p>

<p align="center">For questions, suggestions or feedback, feel free to reach out on Telegram.</p>

<p align="center">
  <strong>☾ NOCTURNE M3U MANAGER</strong><br>
  <sub>Made with care for music lovers.</sub>
</p>
