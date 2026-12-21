<h1 align="center">☾ Nocturne M3U Manager</h1>

<p align="center"><strong>Music library and M3U playlist manager</strong></p>

<p align="center">
  <a href="https://samuelramirez52.github.io/M3U-Playlist-Maker/"><img src="https://img.shields.io/badge/OPEN%20WEB%20APP-Launch%20Nocturne-8B6B9E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open Nocturne"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/CHANGELOG-What%27s%20New-6D597A?style=for-the-badge" alt="Changelog"></a>
  <a href="https://t.me/SamuelRamirez52"><img src="https://img.shields.io/badge/TELEGRAM-Say%20Hello-333333?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.4.0-6D597A?style=for-the-badge" alt="Version 2.4.0">
  <img src="https://img.shields.io/badge/platform-Web-333333?style=for-the-badge" alt="Web app">
  <img src="https://img.shields.io/badge/status-Stable-8B6B9E?style=for-the-badge" alt="Stable release">
</p>

---

## Overview

Nocturne is a browser-based music library and M3U playlist manager. Load a music folder to browse tracks, albums, artists, genres and embedded artwork, organize playlists, inspect metadata and export edited copies. Nocturne is designed to keep your selected audio files on your device rather than uploading them to a music server.

## Features

- **Music library:** Browse and search songs, albums, artists and genres; inspect track details, artwork and library statistics.
- **M3U playlists:** Import and export M3U playlists, organize track order, sort entries and review unmatched or pending tracks.
- **Playlist history:** Review earlier playlist arrangements and restore a previous version.
- **Collections and favorites:** Group tracks for easier access and create playlists from your selections.
- **Metadata tools:** Inspect and edit supported tags, including embedded artwork. Export edited copies without overwriting the original audio files.
- **Online genre research:** Look up MusicBrainz recording, release-group and artist tags. The sources remain separate, and recommendations are not applied until you choose them.
- **Album research:** Research tracks from an album and choose genres independently or apply a shared genre to selected tracks.
- **Appearance:** Choose B&W Stock, Violet, Crimson, Blue or a custom accent, with an optional AMOLED black setting.
- **Mini-player:** Keep playback controls available while browsing, with responsive layouts for desktop and mobile.
- **Diagnostics and cache:** Review scan, cache and request diagnostics; clear the metadata/artwork cache separately from playlists and other app data.

## Sorting

Library and playlist views provide sorting based on available track metadata. The detailed artist-based library order uses Album Artist when available, then release year, album, disc number and track number. Missing metadata does not automatically remove a track from the library.

## Audio formats and metadata

Nocturne uses TagLib-Wasm 2.5.0 to read metadata and embedded artwork from supported audio formats, including common formats such as FLAC, MP3, WAV, M4A/MP4, OGG and APE. Actual tag availability depends on each file. Metadata support and browser playback support are separate: a browser may read a file's tags even when it cannot play that format.

## Getting started

1. Open **[Nocturne M3U Manager](https://samuelramirez52.github.io/M3U-Playlist-Maker/)** in a supported browser.
2. Select the folder containing your music and allow the scan to finish.
3. Browse your library or open an existing M3U playlist.
4. Create or organize a playlist, then export it when ready.
5. Use the metadata editor or genre research tools when you want to review or update tags.

Depending on browser permissions, you may need to select the music folder again after reopening the page. This is a browser security restriction, not necessarily a library-data problem.

## MusicBrainz and network use

Genre research sends the track title and artist information to MusicBrainz; it does not upload the audio file. MusicBrainz tags are community-contributed and can be broad or inconsistent. Recording tags are the most track-specific; release-group and artist tags are broader context and should be reviewed before use.

MusicBrainz is an external service. Temporary HTTP 503 responses can occur, and a request may need to retry. A temporary service response should not be interpreted as proof that a track has no match or no genre.

## Local data and privacy

Nocturne reads the files and folders you select through your browser. Music files and embedded artwork are not automatically uploaded to a remote server.

App information such as playlists, history, favorites, collections, preferences and the metadata/artwork cache is stored locally by the browser. Clearing browser site data may remove locally stored app information. The metadata cache can be cleared separately without deleting your original audio files.

- Metadata edits are exported as new copies; original audio files are not overwritten.
- Removing a track from the Nocturne library does not delete the file from your device.
- **Filename Optimizer:** edit an audio filename manually and download a renamed copy. The original file and existing playlist paths are not changed; add the downloaded copy to your music folder and update playlists separately if needed.
- Diagnostic reports may contain filenames and technical details. Review a report before sharing it.

## Browser compatibility

Nocturne requires a modern browser with JavaScript modules and IndexedDB. Folder access and file-writing features depend on browser-specific APIs and may not be available in every browser, especially on mobile. Audio playback depends on the codecs supported by the browser and device.

## License

The original Nocturne M3U Manager code is released under the MIT License; see [LICENSE](LICENSE). Third-party components retain their own license terms. Review [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) and the notices and license files under `taglib/` and `legal/` before redistributing the application.

## Built with

HTML, CSS, JavaScript modules, TagLib-Wasm 2.5.0, IndexedDB and browser File APIs. Playlists use the M3U format.

---

<p align="center">
  <a href="https://samuelramirez52.github.io/M3U-Playlist-Maker/"><img src="https://img.shields.io/badge/OPEN%20NOCTURNE-Visit%20the%20web%20app-8B6B9E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit Nocturne"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/READ%20THE%20CHANGELOG-Release%20history-6D597A?style=for-the-badge" alt="Read the changelog"></a>
  <a href="https://t.me/SamuelRamirez52"><img src="https://img.shields.io/badge/TELEGRAM-Get%20in%20touch-333333?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

<p align="center"><strong>☾ Nocturne M3U Manager</strong></p>
