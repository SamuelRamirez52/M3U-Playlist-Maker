# ☾ Nocturne M3U Manager

**A local music library and M3U playlist manager.**

Nocturne is a browser-based tool for browsing a local music collection, inspecting metadata and artwork, and creating or maintaining M3U playlists. Music files are selected and processed locally in the browser; Nocturne does not upload a music library to a server.

[Open the web app](https://samuelramirez52.github.io/M3U-Playlist-Maker/) · [Changelog](CHANGELOG.md)

## Features

### Music library
- Browse tracks, albums, artists and genres.
- Read embedded tags and artwork with TagLib-Wasm 2.5.0.
- Search and filter by metadata, format and metadata completeness.
- Sort tracks by title, album, genre, release year, track number, path, or **Album Artist → Album → Year → Disc → Track number**.
- Restore the last saved library snapshot; select the folder again to reconnect local file handles for operations that need the source files.
- Cache metadata and artwork locally in IndexedDB, with an option to clear that cache.

### Playlists
- Create, rename, delete, import and export M3U playlists.
- Preserve unmatched entries as pending instead of silently discarding them.
- Filter playlist entries by All, Matched or Pending.
- Sort a playlist by metadata, including Album Artist → Album → Year → Disc → Track number; pending entries participate using available playlist data and conservative path/filename fallbacks.
- Reorder entries manually, invert the order, restore the original order and recover previous playlist versions through local history.
- Check M3U paths for common compatibility issues before export.

### Library tools
- Find possible duplicates for manual review; files are not automatically deleted.
- Review library statistics, playlist health and metadata completeness.
- Repair pending playlist entries by matching them to library tracks.
- Compare playlists, manage covers and optimize long filenames.
- Edit metadata and artwork by exporting edited copies. Original audio files are not overwritten by the metadata editor.
- Create local favorites and collections; export and restore a Nocturne JSON backup.

### Appearance and playback
- B&W Stock, Violet, Crimson, Blue and Custom accent themes.
- Independent AMOLED black option and optional static custom background image.
- Responsive desktop, tablet and mobile layouts with an integrated mini-player.

## Getting started

1. Open the [Nocturne web app](https://samuelramirez52.github.io/M3U-Playlist-Maker/).
2. Select your music folder when prompted.
3. Wait for the library scan to finish. Later scans can reuse the local metadata/artwork cache when file size and modification time match.
4. Create or import playlists, then export M3U files for use with your music player.

The browser may ask you to select the folder again after a reload. This is expected: browsers restrict persistent access to local folders.

## Compatibility and limitations

- Nocturne requires a modern browser with JavaScript modules, IndexedDB and local file selection support. Folder selection and optional physical file renaming depend on browser capabilities and permissions.
- Metadata fields vary by file format and by the tags present in each file. TagLib-Wasm supports a broad range of audio formats; playback itself depends on the browser's codecs and is not guaranteed for every format.
- Physical filename changes require File System Access API support and explicit folder write permission. Existing destination files are not overwritten.
- Metadata editing exports modified copies; it does not overwrite the originals.
- Cache, playlists, history, favorites, collections, preferences and backups are stored locally in the browser unless the user exports a backup or playlist.
- Clearing the metadata/artwork cache does not delete playlists or original audio files. Reset Playlists deletes playlists and their saved history only.

## Technology

- HTML, CSS and JavaScript (ES modules)
- [TagLib-Wasm](https://github.com/taglib/taglib)
- IndexedDB for local metadata/artwork cache
- Browser File APIs for local music selection and supported file operations

## Privacy

Nocturne processes selected music locally in the browser. It does not automatically upload music files, embedded artwork, playlists or diagnostic reports. Diagnostic reports can contain file names and technical details; review them before sharing.

## Project

- [Open web app](https://samuelramirez52.github.io/M3U-Playlist-Maker/)
- [Changelog](CHANGELOG.md)
- [Telegram contact](https://t.me/SamuelRamirez52)

☾ **Nocturne M3U Manager**
