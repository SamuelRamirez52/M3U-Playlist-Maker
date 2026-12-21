## 2.4.0

### Filename Optimizer — download-only workflow

- Simplified filename optimization to one action: **Download renamed file**.
- Removed the desktop-only physical rename workflow and folder-write permission controls.
- The original audio file remains untouched; the renamed copy is downloaded separately.
- Preserved the original track-number prefix and file extension during manual filename editing.
- The downloaded copy does not automatically update M3U paths, favorites, collections or the library; users must manage the downloaded copy separately.


**Release status: Stable**

Nocturne 2.4.0 consolidates the 2.4.0 development and release-candidate work.

### Highlights

- Improved MusicBrainz genre research with shared successful-response caching, coordinated requests, retry handling and per-track result timing.
- Added album-level research and per-track multi-genre selection. Recommendations remain separate until the user chooses them.
- Improved metadata editing and export safeguards, including preservation of original filenames and untouched source audio files.
- Refined Library action layouts across desktop, tablet and mobile.
- Organized third-party license notices and documented the TagLib LGPL source and relinking path.

### Validation

- The release workflow was exercised with a 509-track music library: 509 audio files and 509 covers were detected.
- A cold scan loaded all 509 tracks with 509 metadata reads and no cache write errors.
- Subsequent scans reused all 509 cache records with zero metadata reads and zero TagLib file opens.
- Library restoration completed with all 509 tracks.
- M3U exports containing 179 and 75 tracks completed validation; the exported playlists were also confirmed working by the maintainer on the target music player.
- Snapshot preservation, custom theme persistence, M3U path handling and MusicBrainz retry behavior passed the maintainer's latest regression checks.
- The final diagnostic report contained **0 errors**. Its 10 warnings were MusicBrainz HTTP 503 retry events; the tested genre search subsequently completed successfully.
- These checks cover the tested library and environments; they are not a claim of exhaustive compatibility testing on every browser or device.

MusicBrainz is an external service. Temporary HTTP 503 responses may still occur and can require retrying.


---

## 2.4.0-rc.3
- Balanced the Albums view action layout across desktop, tablet, and mobile: the Remove selected action spans the full two-column row.

<h1 align="center">☾ Nocturne M3U Manager</h1>

<p align="center"><strong>CHANGELOG · Release notes and project history</strong></p>

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/README-About%20Nocturne-8B6B9E?style=for-the-badge" alt="Readme"></a>
  <a href="https://samuelramirez52.github.io/M3U-Playlist-Maker/"><img src="https://img.shields.io/badge/WEB%20APP-Open%20Nocturne-6D597A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Web app"></a>
  <a href="https://t.me/SamuelRamirez52"><img src="https://img.shields.io/badge/TELEGRAM-Contact-333333?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/current%20release-2.4.0-6D597A?style=for-the-badge" alt="Current release 2.3.4">
  <img src="https://img.shields.io/badge/status-Stable-8B6B9E?style=for-the-badge" alt="Stable">
</p>

This file lists changes to Nocturne M3U Manager by version, including new features, fixes and test builds.

The latest release appears first. Earlier release notes are kept below for reference.

---

## Version 2.4.0-rc.2 (testing build)

**Visual fixes**
- Corrected the Library action toolbar on desktop: four visible actions now use one evenly sized row at wide viewport widths.
- Kept a balanced two-column layout on tablet and mobile screens.
- Applied the correction to the shared Library toolbar, including album views.
- No functional behavior or audio metadata handling was changed.

## Version 2.4.0-rc.1 (testing build)

- Initial release-candidate package with organized third-party license notices and LGPL relinking documentation.

---

## Version 2.3.4

The current release focuses on dependable playlist matching and sorting, along with a refreshed set of project documentation.

**What's changed**
- More reliable title matching when a playlist entry cannot be matched directly by its path or filename.
- Pending entries take their own disc number into account when sorting.
- Version 2.3.4 is shown consistently in the app and diagnostics.
- Updated GitHub README and consolidated release notes.

**Validation**

Tested with a 509-track library. All 509 audio files and covers were detected, the cache was rebuilt without write errors, and the sorting, title matching, pending-entry and persistence checks passed. The final diagnostics report contained no errors or warnings.

---

## Release history

# Nocturne M3U Manager 2.2.9 — Single-pass metadata TEST

## Changes
- Combined metadata, audio properties, and embedded-picture extraction into one TagLib-Wasm file open per audio track.
- Added `taglibFileOpens` to scan metrics so the one-open-per-cache-miss behavior is directly observable.
- Added an opt-in cold-scan diagnostic mode via `?nocache=1`, which bypasses cache reads but still refreshes cache records after the scan.
- Kept artwork extraction failures isolated: tags still load, while a warning is recorded if picture extraction fails.
- Added a display-only folder label formatter. URI-encoded virtual storage identifiers are decoded and reduced to the selected root folder label where recognizable (for example, `primary%3AGOAT%2FGOD.m3u` displays as `GOAT`).
- Preserved the original folder key for IndexedDB cache IDs, snapshot persistence, and diagnostics; no cache schema or key migration.
- Updated diagnostics app version to 2.2.9.

## Validation
- ZIP integrity and JavaScript syntax checks passed. Folder-label cases passed a focused logic test.
- Browser automation did not complete in this environment; a real device scan is still required.
- Cold-scan performance must be measured on the user's 509-track GOAT library and compared with 2.2.8.

## 2.2.7 Scan Optimization TEST

- IndexedDB metadata cache reads are grouped into bounded batches of 200.
- Cache writes are queued and committed in one transaction after scanning.
- Repeated full-library sort/render/statistics refreshes and intermediate snapshots were removed from the scan loop.
- Existing IndexedDB schema and record format are unchanged.

## 2.2.6 Toast Fix TEST

Notification details are included in the consolidated historical notes below.

Version 1.6.7

Filename Optimizer

- Detects potentially long filenames and path segments using heuristic thresholds.
- Suggests shorter artist/title-based filenames while preserving extensions.
- Can shorten M3U display titles without changing the physical file path.
- Supports physical file renaming through the browser File System Access API when available and explicitly authorized.
- Updates matching paths across saved playlists and refreshes the library cache reference after a physical rename.
- Rejects filename collisions; does not overwrite existing files or modify embedded audio tags.

---

Nocturne M3U Manager — Changelog

## 2.2.5 Stability Fix TEST

Stability details are included in the consolidated historical notes below.

Version 1.6.4

Interface Improvements

- Reorganized library action buttons into a responsive grid.
- Standardized button sizing, height, spacing and alignment.
- Improved mobile layout with two-column button arrangement and wider-screen layout with three columns.
- Improved text wrapping and toolbar organization to prevent uneven button rows.

Preserved Features

- Retained all 1.6.3 functionality, including group-specific bulk selection, metadata editing and library management.

---

Version 1.6.3

Group Selection Improvements

- Added Select all / Deselect all inside individual album, artist and genre views.
- Selection applies only to tracks belonging to the currently opened group.
- Search-aware selection preserves tracks selected outside the current group or search results.
- Improved selection controls across library views.

---

Version 1.6.2

Library Selection

- Added Select all / Deselect all to Songs, Albums, Artists and Genres views.
- Selection respects the active search.
- Deselecting visible results preserves selections outside the current search.
- Selection button labels update automatically based on the current selection state.

---

Version 1.6.1

Metadata Editor Improvements

- Added metadata field suggestions based on values already present in the scanned music library.
- Added a curated list of common genre suggestions.
- Suggestions are optional; custom values can still be entered freely.
- Applied suggestions to both individual and batch metadata editing.

Library Cleanup

- Removed the standalone "Show tracks without genre" filter button.

---

Version 1.6.0

Metadata Editor

- Added individual metadata editing for library tracks.
- Added support for editing title, artist, album, album artist, genre, year, track number, disc number, composer, comment, copyright, publisher/label, BPM and grouping.
- Added metadata change preview and an option to clear empty fields.
- Added embedded album artwork replacement and removal.
- Added the ability to copy metadata and artwork from one track to selected tracks.

Batch Editing

- Added batch metadata editing for manually selected tracks.
- Added ZIP export of edited copies while preserving relative folder structure.
- Added automatic track numbering based on the current library order.

File Safety

- Edited tracks are exported as new copies.
- Original source files are never overwritten.
- Metadata editing does not intentionally re-encode audio.

---

Version 1.5.0

Playlist Organization

- Added advanced playlist sorting by artist, album, title, track number, release date, release year, duration and filename.
- Added combined Artist → Album → Track Number sorting.
- Added ascending and descending sorting, order inversion and restore original order.
- Added drag-and-drop playlist reordering.
- Playlist order is preserved during M3U export.

Metadata and Track Information

- Expanded library information with release date/year, duration, codec, sample rate and bit depth when available.
- Added detailed track information, including metadata tags, embedded artwork, audio properties and file information.
- Added local caching for expanded metadata.

M3U Compatibility

- Expanded playlist compatibility checks for suspicious paths, duplicate entries, whitespace issues and unmatched tracks.
- Added possible filename match suggestions when a music folder is loaded.
- Added actual track duration to #EXTINF export when available.

---

Version 1.4.4

M3U Playlist Import

- Added support for importing external ".m3u" playlists.
- Added an Import M3U option in the Playlists section.
- Added playlist name recovery from imported files.
- Added support for "#EXTINF" metadata.
- Added support for relative file paths.
- Imported tracks are automatically matched against the loaded music library.
- Unmatched tracks are preserved and marked as not found.
- Added duplicate playlist name protection.
- Existing playlists remain unaffected during import.

Interface Improvements

- Redesigned playlist action buttons for better visibility and accessibility.
- Improved the Sort, Import M3U, New Playlist and Export M3U controls.
- Improved button spacing and layout responsiveness.
- Replaced the original EM header logo with a minimalist moon symbol.
- The moon logo uses adaptive coloring to remain visible across different themes.

Compatibility

- Maintained TagLib-Wasm 2.5.0.
- Preserved existing audio format compatibility, metadata reading and embedded artwork support.

Preserved Features

- All existing library browsing, search, sorting, playlist management, M3U export, artwork display, diagnostics, persistent metadata caching and theme customization features remain available.

---

Version 1.4.3

Performance Improvements

- Added parallel audio processing with 3 concurrent workers.
- Significantly reduced library scanning time.
- Improved handling of large music libraries.
- Added progressive library updates during scanning.

Persistent Metadata Cache

- Added IndexedDB-based metadata and artwork caching.
- Library data is restored after page reloads.
- Previously scanned metadata is reused to avoid unnecessary processing.
- Added cache hit and write error tracking.

Library Management

- Added individual track removal.
- Added bulk track removal.
- Tracks can be removed from the library without deleting original audio files.
- Existing playlists remain unaffected when tracks are removed from the library.

Diagnostics

- Added an integrated diagnostics system.
- Added error and warning tracking.
- Added scan duration, metadata read and cache statistics.
- Added diagnostic report export in TXT format.
- Added copy and clear log options.
- Added automatic JavaScript error and unhandled promise rejection logging.
- Diagnostic history is stored locally.

Compatibility

- Maintained TagLib-Wasm 2.5.0.
- Preserved support for compatible audio formats, including FLAC, WAV, MP3, M4A, OGG, APE and DSD.
- Maintained metadata and embedded artwork reading.

Testing Results

Tested with a library containing 506 audio files.

- Initial scan reduced from 5 minutes 48 seconds to approximately 1 minute 2 seconds.
- Approximately 82% reduction in initial scanning time.
- Second scan completed in approximately 30 seconds.
- 506 cache hits and 0 metadata reads on the second scan.
- 505 embedded artworks detected.
- 0 errors and 0 warnings.
- Library restoration, individual removal, bulk removal and playlist preservation successfully tested.


## 1.6.6
- Added duplicate finder, library statistics, live batch metadata preview, and local playlist history with restore support.


---

Version 1.8.0

- Added Overview dashboard and combined advanced metadata filters.
- Added favorites and named collections with playlist creation and backup/restore support.
- Added read-only playlist review for duplicates, unavailable entries and empty paths.
- Added Violet, Crimson and Midnight Blue appearance presets.
- Improved compact track controls and mobile navigation.


## 2.2.8 Scan Diagnostics TEST
- Expanded scan diagnostics with detailed phase timings and cache counters to identify scan bottlenecks.


## 2.3.0 Library Sort TEST
- Added a dedicated library sorting option: Album Artist (falling back to Artist) → Release year → Album → Disc number → Track number → Title.
- Release years are sorted chronologically within each artist; tracks without a usable year are placed after dated releases.
- Preserved the existing Artist A–Z/Z–A options and all existing playlist sorting behavior.
- Retained the 2.2.9 single-pass TagLib-Wasm scan, cold-scan diagnostics, and readable folder label.


## 2.3.1 — Cache Management TEST
- Added a dedicated Settings action to clear the IndexedDB metadata/artwork cache and saved-library snapshot.
- Added an explicit confirmation explaining exactly what is and is not deleted.
- Cache clearing is blocked during an active scan; the currently loaded in-memory library remains usable until reload.
- Playlists, playlist history, favorites, collections, preferences, diagnostics and original audio files are not touched.

## 2.3.2 — Cleanup & Playlist Sort TEST
- Removed redundant Artist A–Z / Z–A choices from Library sorting.
- Improved playlist sorting with Album Artist fallback, release-year chronology, album, disc and track number; added Genre.
- Playlist sort changes are captured by existing playlist history.
- Renamed the reset action to “Reset playlists” and clarified its exact scope.
- Cleanup and playlist sorting details are included in the consolidated historical notes below.

## 2.3.3 — Playlist Pending Sort & Version Display TEST
- Playlist sorting now includes unmatched/pending entries using available metadata and conservative path/filename fallbacks.
- Pending entries can be isolated with the existing All / Matched / Pending filters without moving them in the playlist.
- Changed the Artist → Album → Year → Track number order in Library and Playlist sorting.
- App title, footer and diagnostics show numeric version 2.3.3 without TEST labels.
- No playlist storage schema changes; unmatched entries and source paths are preserved.

## 2.3.4 — GitHub Release

This release brings the current 2.3.x work together for the public repository.

- M3U title matching now handles accents, file extensions and extra whitespace more consistently when it needs to fall back from a path or filename match.
- Pending playlist entries can use their own disc-number information in the Artist → Album → Year → Disc → Track sort.
- The app title, footer and diagnostics now consistently show version 2.3.4.
- The README and this changelog have been refreshed for the GitHub release.

**Validation**

The 2.3.4 build was tested with the 509-track music library. The scan found all 509 audio files and covers, cache rebuilding completed without write errors, and the playlist sorting, title matching, pending-entry handling and persistence checks were completed successfully. The diagnostics report showed no errors or warnings.

---

# Earlier releases

The notes below keep the history of Nocturne's earlier builds in one place. Some of these versions were test builds, so their original TEST labels are kept where they help explain the development history.


## 1.6.5

- M3U import checks exact paths and filenames first, then attempts a unique normalized match against embedded track titles. This can recover entries whose filenames were shortened or renamed while their embedded title remained unchanged.
- Ambiguous title matches are not auto-selected. Entries without a safe match remain pending and retain their original M3U path.
- Pending entries are visually distinguished in the playlist editor.
- Move up, Move down, and Remove controls use delegated click handling and apply to both matched and pending entries.
- Existing drag-and-drop ordering, sorting, and export behavior are retained.

## Matching rules
- Matching ignores letter case, accents, punctuation, whitespace differences, and filename extension.
- A title match is accepted only when the normalized title identifies one unique library track.
- If both filename and embedded title changed, the entry may remain pending and require later manual resolution.

Playlist operations do not modify original audio files.


## 1.6.6

Nocturne M3U Manager 1.6.6

NEW
- Duplicate finder groups possible duplicates using normalized title and artist. It distinguishes likely exact duplicates from possible alternate versions and never deletes files.
- Library statistics show track, artist, album and genre counts, known total duration, file-format distribution and incomplete metadata counts.
- Batch metadata editor now includes a live preview of fields and affected files before ZIP export.
- Playlist history stores up to 30 previous playlist versions locally and allows restoring an earlier version.

SAFETY
- Metadata edits continue to create new copies; original audio files are not overwritten.
- Duplicate detection is advisory only.
- Playlist history is stored in browser local storage. Clearing browser site data may remove it.

BASE
- Includes the 1.6.5 M3U matching improvements and pending-entry reordering.


## 1.6.7

Nocturne M3U Manager 1.6.7

NEW — FILENAME OPTIMIZER
- Scans the loaded library for potentially troublesome long filenames and path segments using conservative heuristic thresholds.
- Suggests shorter names using available artist/title metadata while preserving the audio extension.
- Can shorten the display title stored in playlist EXTINF entries without changing the physical audio file or its path.
- Where supported, users can connect the music folder with the browser File System Access API and rename the physical audio file.
- A physical rename updates matching paths in all saved Nocturne playlists and refreshes the library cache reference.
- Existing files are never overwritten: a target-name collision is rejected.

SAFETY AND COMPATIBILITY
- Physical renaming requires a secure browser context, File System Access API support, and explicit read/write folder permission. It may not be available on every mobile browser.
- If direct folder access is unavailable, playlist display-title shortening remains available.
- Filename warnings are heuristic; they do not guarantee that a specific player will reject a name.
- No embedded audio metadata is modified by the filename optimizer.
- Includes all 1.6.6 and 1.6.5 functionality.


## 1.7.0

- Library tools hub.
- Compare two M3U files and review added, removed and reordered entries.
- Manually link unmatched playlist entries to tracks in the loaded library.
- Metadata health report for missing fields and possible artist spelling variants.
- Cover overview for missing and repeated cached artwork; replacement remains available in the metadata editor as an exported copy.
- JSON backup/restore for playlists, playlist history and preferences.
- Rule-based smart playlist generation by genre, artist, year, format or missing metadata.
- Retains duplicate detection, statistics, batch metadata editing, playlist history and filename optimization from earlier test builds.

## Safety and limitations
- Comparison and reports are read-only. Manual repair changes playlist references only.
- Backups do not include audio files or cached audio bytes.
- Smart playlists are generated as editable static playlists; regenerate them after library changes.
- Physical file renaming requires File System Access support and explicit folder permission.
- Metadata edits are exported as copies; originals are not overwritten.

## Validation
JavaScript syntax and ZIP integrity checked. Browser interaction and device-specific compatibility still require user testing.


## 1.7.1

- Reworked the Library tools menu into a responsive, equal-width grid with consistent button heights and centered labels.
- Balanced playlist primary actions: two columns on narrow screens and three equal columns when sufficient width is available.
- Standardized modal footer buttons with centered alignment, consistent minimum height, flexible wrapping and readable multi-line labels.
- No intentional changes to library scanning, playlist matching, metadata editing or file operations.

## Validation
JavaScript syntax and ZIP integrity checked. Browser/device layout testing is still required.


## 1.8.0

- Added combined advanced filters for artist, album, genre, year, audio format and core metadata completeness.
- Added a dedicated Overview page with library counts, artist/album/genre totals, format distribution and recent local activity.

## Favorites and collections
- Added per-track favorites with local browser persistence.
- Added named collections that can be created from selected tracks or favorites.
- Collections can be opened and converted into editable playlists.
- Favorites can be reviewed and exported as a new playlist.
- Favorites and collections are included in JSON backups.
- Physical filename optimization now updates matching favorite and collection references.

## Playlist maintenance
- Added a read-only playlist review for duplicate paths, unavailable/mismatched entries and empty paths.
- Playlist review never changes entries automatically.

## Appearance
- Added Violet, Crimson and Midnight Blue presets alongside Burgundy, AMOLED and Custom Color.
- Refined track-row controls into a compact two-line layout and made the five-section navigation horizontally scrollable on narrow screens.

## Data safety and limitations
- Favorites and collections are stored in local browser storage and are not written into audio tags.
- Collections store relative library paths; if a folder is moved or files are renamed outside Nocturne, some saved references may need to be reconnected.
- Advanced filters are based on metadata already loaded into the library.
- Playlist review is diagnostic only; it does not delete duplicates or repair missing entries.
- The Overview activity list uses the existing local diagnostics log.
- Existing TagLib-Wasm 2.5.0 metadata editing behavior is preserved; edited files continue to be exported as copies by default.

## Validation
JavaScript syntax, HTML structure, ZIP integrity and required bundled TagLib-Wasm assets checked. Full browser/device interaction testing remains pending.


## 1.8.1

- Replaced the wrapping flex row for Find duplicates, Library statistics, Optimize filenames and Library tools with a dedicated two-column CSS grid.
- All four actions now have equal width and minimum height, centered labels, consistent spacing and predictable two-by-two alignment on mobile and desktop.
- Preserved the existing button IDs and event handlers; no library or playlist behavior was changed.

## Validation
JavaScript syntax, HTML structure, ZIP integrity and bundled TagLib-Wasm assets checked. Full browser/device visual testing remains pending.


## 2.0.0 ADAPTIVE TEST

- Introduced a responsive navigation system: persistent vertical navigation on desktop, compact navigation on tablets, and a fixed bottom navigation bar on phones.
- Reflowed the main workspace for desktop, tablet and mobile widths while retaining one shared application and feature set.
- Added responsive spacing and grid adjustments for library groups and settings.

## Theme system
- Replaced Burgundy as the default with a neutral black-and-white Stock theme.
- Added Violet, Crimson, Blue and Custom accent themes.
- Made AMOLED black an independent option that can be combined with every theme, including Custom.
- Migrated existing Burgundy and Midnight preferences to Stock and Blue respectively; the previous AMOLED preference is carried forward.
- Updated backup preferences to store the independent AMOLED setting while continuing to read older customAmoled backups.

## Compatibility and validation
- Kept the existing library, playlist, metadata, TagLib-Wasm and backup workflows.
- JavaScript syntax, HTML structure, theme-control references, ZIP integrity and bundled TagLib-Wasm assets checked.
- Full browser/device visual and end-to-end testing remains pending.


## 2.0.1 ADAPTIVE TEST

Nocturne M3U Manager 2.0.1 Adaptive TEST

Visual refinement:
- Removed repeated product labels and explanatory subtitles where headings already provide context.
- Shortened navigation and control labels while preserving operational instructions and safety notices.
- Reduced excess header and section spacing for a cleaner interface.
- No library, playlist, metadata, backup, or file-operation logic intentionally changed.


## 2.1.0 ATMOSPHERE TEST

Nocturne M3U Manager 2.1.0 Atmosphere TEST

Visual direction
- Added subtle animated ambient background layers with reduced-motion support.
- Added restrained translucent surfaces and hover feedback while preserving the existing theme system.
- Kept the layout and existing library tools intact.

Integrated player
- Added a persistent mini-player for tracks loaded in the current library session.
- Added play buttons to song rows, previous/next controls, seek, volume and automatic next-track playback.
- Playback uses local browser object URLs; audio files are not uploaded.
- Actual codec support depends on the browser/device. Unsupported formats (including some APE/DSD variants) may not play.
- The queue is session-based and uses the current visible library list when a track is started.

Validation
- JavaScript module syntax and ZIP integrity checked.
- No real-device/browser playback test performed.


## 2.1.1 ATMOSPHERE TEST

Nocturne M3U Manager 2.1.1 Atmosphere TEST

Mobile player improvements
- Added a close/hide control to the persistent player. Hiding the dock does not stop playback.
- Added a compact restore control so the player can be reopened at any time.
- Positioned the player above the mobile bottom navigation and accounted for safe-area insets.
- Increased mobile content clearance while the player is visible so the dock does not cover page controls.

Appearance controls
- Added selectable background atmospheres: Soft aurora, Particles, Slow gradients, Custom image and Off.
- Added local custom background image selection. Images are resized/compressed before being saved in this browser's local storage.
- Added a control to remove the saved custom image.
- Existing theme presets and AMOLED mode remain available.

Validation
- JavaScript module syntax checked with Node.js.
- ZIP integrity checked after packaging.
- No real-device visual or playback test performed; verify mobile spacing and browser storage behavior on the target device.


## 2.1.2 SOFT BLUR TEST

Nocturne M3U Manager 2.1.2 — Soft Blur TEST

Visual refinement
- Replaced glossy/glass-like surface treatment with restrained soft blur.
- Panels, statistics, navigation, secondary controls and player now use translucent tinted surfaces.
- Background atmosphere remains visible through the interface without sacrificing text contrast.
- Reduced bright edge treatment, reflective gradients and heavy shadows.
- Added reduced-transparency fallback.

No intended changes to library, playlist, metadata, file operations, background selection or playback logic.

Validation: HTML/CSS and extracted JavaScript syntax checks; ZIP integrity. Device/browser visual testing remains pending.


## 2.1.3 MOTION STATIC BACKGROUND TEST

Nocturne 2.1.3 — Motion & Static Background TEST

- Increased the visibility of the animated atmospheric backgrounds.
- Aurora layers now move with a more noticeable but still slow, fluid drift.
- Particle background movement is easier to perceive.
- Custom image backgrounds are now completely static: no animated overlay, moving glow, or shifting layer.
- Preserved the existing background choices, theme presets, custom image storage, player, and library features.

Validation:
- ZIP integrity checked.
- JavaScript syntax checked.
- Visual testing on physical devices remains pending.


## 2.2.0 STATIC PATTERNS TEST

Nocturne 2.2.0 — Static Patterns TEST

Appearance
- Removed animated background modes and all background motion.
- Added static Waves, Dots and Contours patterns.
- Pattern colors follow the active theme, including the Custom accent color.
- Custom background images remain static and locally stored.
- Kept the Soft Blur treatment, updated to use the active theme's surface and accent colors rather than a fixed violet tint.
- Preserved B&W Stock, Violet, Crimson, Blue, Custom and AMOLED options.

Music library
- Added a Refresh folder button beside Clear library.
- Refresh opens the folder picker so the user can select the same music folder again.
- The selected folder is rescanned; unchanged tracks can reuse cached metadata, while added/changed files are detected.
- Browser security does not allow this file-input workflow to silently reread a previously selected folder. The user must confirm the folder again.

Validation
- ZIP integrity checked.
- JavaScript syntax checked.
- Static background CSS and settings selectors checked in source.
- Physical-device visual and playback testing remains pending.


## 2.2.1 STATIC PATTERNS TEST

Nocturne 2.2.1 Static Patterns TEST

- Rebuilt the player dock styling; the previous build had player markup and behavior but lacked the layout styles, causing unstyled controls to appear at the bottom of the page.
- The player is hidden until a track is selected.
- Added a compact responsive mobile player above the bottom navigation.
- Added album art, track metadata, transport controls, seek bar, elapsed/total time and desktop volume control.
- The close control hides the player without stopping playback; the floating Player control restores it.
- Added reserved content space while the player is visible so it does not cover library controls or navigation.
- Kept static theme-aware backgrounds, custom image backgrounds and Soft Blur styling from 2.2.0.
- No audio files or library data are modified by this UI change.


## 2.2.2 STATIC PATTERNS TEST

Nocturne 2.2.2 Static Patterns TEST

- Restyled each library track Play button to match the neighboring Info, Edit and Remove controls.
- Uses the same surface, border, text color, rounded corners and subtle interaction states.
- Keeps a clear play symbol and consistent touch target size on mobile.
- Updated the mini-player's primary play/pause control to use the same restrained surface treatment.
- No playback logic or library data behavior changed.


## 2.2.3 PLAIN BACKGROUND TEST

Nocturne 2.2.3 Plain Background TEST

- Removed preset Waves, Dots and Contours backgrounds and their selector.
- Default application background is now plain and follows the active theme.
- Preserved custom background image upload, local browser storage and removal.
- Custom images remain static with the existing subtle dark overlay for readability.
- Existing installations with a preset pattern now open with a plain background.
- A previously saved custom image remains available and is restored when custom mode was active.
- Retained Soft Blur panel styling, player and library functionality.


## 2.2.4 PLAYER LAYOUT TEST

Nocturne 2.2.4 Player Layout TEST

- Fixed mobile player grid: controls and seek bar now occupy separate explicit rows.
- Repositioned transport controls centered beneath track metadata.
- Moved progress bar to its own full-width bottom row, with elapsed and total time aligned at the sides.
- Prevented progress input from overlapping previous/play/next controls.
- Corrected mobile cover image placement so it occupies only the metadata row.
- Defined explicit three-row player layout on desktop and mobile to avoid implicit CSS grid placement collisions.
- Kept the 2.2.3 plain theme backgrounds, custom static background option, Soft Blur, and existing playback logic.


## 2.2.5 STABILITY FIX TEST

Nocturne M3U Manager 2.2.5 — Stability Fix TEST

Critical fixes
- Replaced the accumulating playlist modal click listener with a single replaceable handler. This prevents one click from removing/reordering multiple tracks and prevents actions from leaking between playlists.
- Added defensive playlist loading. Invalid JSON is preserved in localStorage under em_playlists_corrupt_backup before the app starts with an empty playlist list. Playlist records with missing or malformed tracks arrays are normalized to empty arrays.

Performance and scan safety
- Library scan progress sorting and rendering now happen every 100 completed tracks instead of every 10.
- Library snapshots are saved every 300 completed tracks and at scan completion instead of every 30.
- Folder selection is disabled during an active scan, with an additional guard against concurrent scans.

Interface fixes
- Notifications now use theme variables, blur, and a higher stacking order. The toast is hosted inside the modal dialog so it can appear above the dialog backdrop when a dialog is open.
- Desktop player layout separates transport controls, volume, close control, and progress bar into distinct grid areas.
- Diagnostics now report version 2.2.5.

Validation
- ZIP integrity check: passed.
- JavaScript module syntax check (node --check): passed.
- Static assertions for all changes: passed.
- Headless browser validation: attempted, but local HTTP navigation was blocked by the execution environment; interactive validation is not claimed.

Preservation
- No audio files are modified.
- Existing playlist storage key and IndexedDB schema are unchanged.
- Physical filename renaming remains optional and unchanged.
- Unmatched M3U entries and their source paths are not intentionally modified.


## 2.2.6 TOAST FIX TEST

Nocturne M3U Manager 2.2.6 — Toast Fix TEST

Notification fix
- Moved the toast element out of the closed modal dialog. Previously, the dialog's closed state hid all of its contents, so notifications could not be seen.
- Implemented the toast as a manual Popover API element so it can enter the browser top layer and remain visible above an open modal dialog.
- Kept theme-driven surface, text, and border colors, blur styling, and the existing bottom offset.
- Added timer cleanup so repeated notifications replace the previous dismissal timer rather than leaving multiple pending timers.
- Retained a graceful visibility fallback for browsers without Popover API support; in that fallback, notifications may appear underneath an open modal dialog.

Preservation
- Based on Nocturne 2.2.5 Stability Fix TEST.
- No playlist storage, IndexedDB schema, audio files, or metadata behavior changed.

Validation
- ZIP integrity check: pending after packaging.
- JavaScript syntax check: pending after extraction.
- Interactive mobile/desktop browser validation: pending; please test on the target device.


## 2.2.7 SCAN OPTIMIZATION TEST

Nocturne 2.2.7 — Scan Optimization TEST

Based on 2.2.6 Toast Fix TEST.

Changes:
- Reads metadata cache in bounded batches (200 records) using the existing IndexedDB store and schema.
- Falls back to individual cache reads if a batch read fails.
- Queues metadata cache writes and commits them in one IndexedDB transaction after metadata processing.
- Removes repeated full-library sorting, rendering, statistics refreshes, and intermediate snapshots during scanning. The scan status continues to update every 100 completed tracks; the library is sorted/rendered once at completion.
- Preserves cache record shape, database name/version, playlist data, original audio files, and metadata engine.

Validation:
- JavaScript syntax checked with Node.js.
- ZIP integrity checked.
- Static checks confirm bounded cache reads, batch writes, and single final render path.
- Real browser/device performance measurements remain pending; compare diagnostics against 2.2.6 on the same library.


## 2.2.8 SCAN DIAGNOSTICS TEST

Nocturne 2.2.8 — Scan Diagnostics TEST

Based on 2.2.7 Scan Optimization TEST.

Changes:
- Expanded scan_completed diagnostics with per-phase timing metrics.
- Records IndexedDB open/read time, number of cache batches and records returned.
- Separates cache validation, TagLib metadata reads, track object construction, cache write, sorting, library snapshot, advanced filters, statistics and final render timings.
- Records cache hits, misses, stale cache records, metadata reads, write counts/errors, progress updates, total time and unaccounted time.
- Keeps existing IndexedDB schema, cache record shape, playlist storage and original audio files unchanged.

Validation:
- JavaScript syntax checked with Node.js.
- ZIP integrity checked.
- Static checks confirm all scan timing fields are included in scan_completed.
- Browser/device measurements remain pending.


## 2.2.9 SINGLE PASS METADATA TEST

- Combined metadata, audio properties, and embedded-picture extraction into one TagLib-Wasm file open per audio track.
- Added `taglibFileOpens` to scan metrics so the one-open-per-cache-miss behavior is directly observable.
- Added an opt-in cold-scan diagnostic mode via `?nocache=1`, which bypasses cache reads but still refreshes cache records after the scan.
- Kept artwork extraction failures isolated: tags still load, while a warning is recorded if picture extraction fails.
- Added a display-only folder label formatter. URI-encoded virtual storage identifiers are decoded and reduced to the selected root folder label where recognizable (for example, `primary%3AGOAT%2FGOD.m3u` displays as `GOAT`).
- Preserved the original folder key for IndexedDB cache IDs, snapshot persistence, and diagnostics; no cache schema or key migration.
- Updated diagnostics app version to 2.2.9.

## Validation
- ZIP integrity and JavaScript syntax checks passed. Folder-label cases passed a focused logic test.
- Browser automation did not complete in this environment; a real device scan is still required.
- Cold-scan performance must be measured on the user's 509-track GOAT library and compared with 2.2.8.


## 2.3.0 LIBRARY SORT TEST

- Added a dedicated library sort: Album Artist (fallback: Artist) → Release year → Album → Disc number → Track number → Title.
- Years sort chronologically within each artist. Missing/invalid years are placed after tracks with a valid release year.
- Existing Artist A–Z/Z–A options remain unchanged.
- Playlist sorting remains unchanged.
- Includes the 2.2.9 single-pass metadata scan, cold-scan diagnostics, and human-readable folder label.

## Validation
- Pending ZIP integrity, JavaScript syntax, and comparator logic checks.
- Real-library ordering and scan performance require user-device validation.


## 2.3.1 CACHE MANAGEMENT TEST

Nocturne 2.3.1 — Cache Management TEST

- Added Settings > Storage > Clear metadata & artwork cache.
- Confirmation dialog clearly describes the scope of deletion.
- Clears the IndexedDB records, including cached metadata, embedded artwork and saved-library snapshot.
- Blocks cache clearing during an active scan.
- Current in-memory tracks remain available until the app is reloaded.
- Playlists, playlist history, favorites, collections, preferences, diagnostics and original audio files remain untouched.


## 2.3.2 CLEANUP PLAYLIST SORT TEST

Nocturne M3U Manager 2.3.2 — Cleanup & Playlist Sort TEST

- Removed the standalone Artist A–Z / Z–A choices from Library sorting; the more complete Artist → Year → Album → Track number choices remain.
- Updated each playlist's Sort dialog to use Album Artist when available (falling back to Artist), then release year, album, disc number, track number and title.
- Added Genre to the playlist Sort By choices.
- Kept individual playlist sort criteria and ascending/descending direction.
- Playlist sorting continues to update only the selected playlist and is recorded by the existing playlist history mechanism.
- Renamed the Storage action to “Reset playlists” and clarified its confirmation: it deletes playlists and their history only, not preferences, favorites, collections, cache or original audio files.
- No storage schema or audio-file changes.

Validation: pending package-level syntax and ZIP integrity checks. Device/browser behavior has not been tested in this build.


## 2.3.3 PLAYLIST PENDING SORT TEST

Nocturne M3U Manager 2.3.3
Playlist Pending Sort & Version Display

- Playlist sorting now includes unmatched/pending entries instead of sorting only matched library tracks.
- Pending-entry sort fields use available playlist metadata first, then infer artist/album from folder paths, year from path text, and track number from filename prefixes when possible.
- The Artist → Album → Year → Track number comparator now places Album before Year in both Library and Playlist sorting.
- Retained the All / Matched / Pending playlist filters so pending entries can be viewed independently without moving them to the top or changing playlist order.
- App title, footer and diagnostics now display the clean numeric version 2.3.3 without TEST/build labels.
- No playlist storage schema changes; unmatched M3U entries and their original source paths are preserved.

Validation: JavaScript syntax and ZIP integrity checked. Real-device behavior still requires user testing.

---

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/BACK%20TO%20README-Nocturne-8B6B9E?style=for-the-badge" alt="Back to README"></a>
  <a href="https://samuelramirez52.github.io/M3U-Playlist-Maker/"><img src="https://img.shields.io/badge/OPEN%20WEB%20APP-Launch-6D597A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open web app"></a>
</p>

<p align="center"><sub>☾ Nocturne M3U Manager · One changelog, all releases.</sub></p>


## 2.4.0-dev.22
- MusicBrainz requests are coordinated through a shared queue to avoid overlapping request bursts.
- Successful matches display the elapsed research time; no-match and failed searches do not display a success time.
- Diagnostics records successful match duration for performance comparisons.


## 2.4.0-dev.23
- Added successful-response caching for MusicBrainz recording, release-group and artist detail lookups. Tracks sharing the same release group or credited artist can reuse metadata rather than requesting it again.
- Failed requests are not cached, so per-track Retry can recover after a temporary service error.
- Diagnostics now reports how many MusicBrainz entity lookups were served from the shared cache for each completed research.
- Preserved sequential request coordination, four attempts, backoff, Retry-After, match acceptance, genre ranking, per-track Retry and export behavior.
