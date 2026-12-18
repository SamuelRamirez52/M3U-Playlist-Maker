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
</p>

---

## Overview

Nocturne is a browser-based music library and M3U playlist manager. Select a music folder to browse tracks, albums, artists, genres, artwork and playlists in one place.

The app can sort library entries, import and export M3U playlists, review unmatched entries, inspect metadata and edit tags. This release also includes online genre research for individual tracks. Selecting a folder does not upload its contents to a server.

## What you can do

- **Explore your library.** Browse songs, albums, artists and genres, search your collection and check the information stored in your audio files.
- **Make sense of your playlists.** Import and export M3U files, rearrange tracks, sort by artist and album, and keep entries that Nocturne cannot currently match.
- **Bring missing tracks back into view.** Review pending entries, filter them separately and use the available filename or metadata information to help sort and repair them.
- **Keep track of changes.** Use playlist history to review earlier arrangements and restore a previous version when needed.
- **Look after your collection.** Check for possible duplicates, review library statistics, compare playlists and inspect metadata that may need attention.
- **Edit metadata carefully.** Change tags and artwork, then export edited copies. Your original audio files are left untouched.
- **Research a genre.** From a track’s metadata editor, search MusicBrainz for tags attached to the recording, its release group and the artist. Each source is shown separately so broader artist tags are not mistaken for track-specific genres. Choose a suggestion yourself; Nocturne does not apply recommendations automatically.
- **Pick the look you like.** Choose B&W Stock, Violet, Crimson, Blue or a custom accent, with an optional AMOLED black setting.
- **Listen while you browse.** The built-in mini-player keeps playback controls close at hand, with a layout that adapts to desktop and mobile screens.

## Sorting your music

The library and playlist tools can organize tracks using the information embedded in your files. The detailed artist-based order uses Album Artist when available, then Album, Year, Disc and Track number. When information is missing, Nocturne uses the available details rather than dropping the entry.

## Formats and metadata

The genre lookup sends the track title and artist to MusicBrainz. Audio files are not uploaded. Recording tags are shown separately from release-group and artist tags; the latter are broader references and may not describe the individual track. MusicBrainz tags are community-contributed, so check the matched recording and the source before using a suggestion.

Nocturne uses TagLib-Wasm 2.5.0 to read tags and embedded artwork from supported audio files. This includes common formats such as FLAC, MP3, WAV, M4A/MP4, OGG and APE. The tags a file contains can vary, and browser playback support is separate from metadata support: a format may be readable even if your browser cannot play it.

## Getting started

1. Open **[Nocturne M3U Manager](https://samuelramirez52.github.io/M3U-Playlist-Maker/)**.
2. Choose the folder that contains your music.
3. Let the scan finish; your library will appear in the app.
4. Open an existing M3U playlist or create a new one.
5. When you're ready, export the playlist and use it with your music player.

Depending on your browser, you may need to choose the folder again after reopening the page. Browsers limit how websites can keep access to folders on your device, so this is normal.

## Local data and privacy

Nocturne reads the files and folders you select through your browser. Music files, artwork and playlists are not automatically uploaded to a remote server.

Some app information—such as playlists, history, favorites, collections, preferences and the metadata/artwork cache—is kept in your browser's local storage. Clearing browser site data may remove that information. The cache can also be cleared separately without deleting your playlists or original audio files.

Additional details:

- Metadata edits are exported as new copies; original audio files are not overwritten.
- Removing a track from the Nocturne library does not delete the file from your device.
- Physical filename changes require browser support and your permission to access the selected folder.
- Diagnostic reports can include filenames and technical details. Have a look through a report before sharing it.

## Browser notes

Nocturne needs a modern browser with JavaScript modules and IndexedDB. Some folder features depend on browser-specific APIs and may not be available everywhere, especially on mobile. Playback also depends on the codecs supported by your browser and device.

## License

The original Nocturne M3U Manager code is released under the MIT License;
see [LICENSE](LICENSE). Bundled third-party components retain their own
license terms. See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) and
the notices and license files under `taglib/` and `legal/` before
redistributing the application.

## Built with

Nocturne brings together HTML, CSS and JavaScript modules, TagLib-Wasm 2.5.0, IndexedDB and the browser's File APIs. Playlists use the familiar M3U format.

---

<p align="center">
  <a href="https://samuelramirez52.github.io/M3U-Playlist-Maker/"><img src="https://img.shields.io/badge/OPEN%20NOCTURNE-Visit%20the%20web%20app-8B6B9E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit Nocturne"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/READ%20THE%20CHANGELOG-Release%20history-6D597A?style=for-the-badge" alt="Read the changelog"></a>
  <a href="https://t.me/SamuelRamirez52"><img src="https://img.shields.io/badge/TELEGRAM-Get%20in%20touch-333333?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

<p align="center">
  <strong>☾ Nocturne M3U Manager</strong>
</p>
