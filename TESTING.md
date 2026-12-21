# Release validation notes · 2.4.0

This document retains the release-candidate regression checklist and testing guidance used during the 2.4.0 validation cycle. The stable release is 2.4.0. The checklist is a reusable record of recommended checks, not a claim that every browser, device, or audio format has been exhaustively tested.

## Regression checklist

Run these checks on Windows 11 desktop Chromium/Edge and on an Android mobile browser before approving the stable release:

- [ ] App opens without a blank screen or startup error.
- [ ] A music folder can be selected and the library scan completes.
- [ ] Audio files and cover artwork are detected; library and album views render.
- [ ] Search, sorting, playlist import/export, pending entries and playlist persistence still work.
- [ ] Track metadata can be read and edited; exporting edited copies leaves original files untouched.
- [ ] Individual Genre Research returns plausible matches, displays successful-match timing only, and Retry can recover a temporary failure.
- [ ] Album Research completes, reuses shared entity details where applicable, and displays accurate per-track results.
- [ ] Selecting different genres per song and applying a shared genre both export the intended tracks only.
- [ ] ZIP exports contain no duplicate paths and preserve original audio basenames.
- [ ] Diagnostics reports no JavaScript errors during the checks. Warnings should be reviewed, not automatically treated as failures.
- [ ] Layout and controls remain usable at desktop and mobile widths.

MusicBrainz availability is external. A temporary HTTP 503 may occur; confirm that retry works and that the app does not mislabel a temporary failure as a missing match.

The WASM binary is the upstream TagLib-Wasm 2.5.0 build. Rebuilding it from source is documented separately but is not part of this release-candidate checklist.

## Metadata Research: additional genre sources

The **Research genre online** action now checks three MusicBrainz levels:

1. **Track-level suggestions:** tags and genres attached to each matching recording.
2. **Release-group suggestions:** tags and genres attached to the release group linked to the best matching recording.
3. **Artist-level suggestions:** tags and genres attached to the credited artist of the best matching recording.

These groups are kept separate. Release-group and artist tags are contextual references, not confirmation of the genre of an individual track. Counts are community tag counts, not confidence or accuracy scores.

## Test steps

1. Open Nocturne and load a music folder.
2. Open the metadata editor for a track that has both a title and an artist.
3. Select **Research genre online** below the Genre field.
4. Wait for MusicBrainz requests to finish. Requests are spaced out to respect the public service's rate limit.
5. Review the three suggestion groups separately. Check the matching recording and release group before choosing a tag.
6. Select a suggestion and confirm that only the Genre field changes.
7. Cancel the editor if you only wanted to test. If you choose **Save copy**, Nocturne exports an edited copy and does not overwrite the original audio file.

## What to check

- A track with a well-known title and artist returns plausible recording matches.
- When recording-level tags are absent, release-group or artist-level tags can still appear if MusicBrainz has them.
- Release-group and artist suggestions are visibly separated from track-level suggestions.
- A missing source or a source with no tags produces a clear message without breaking the other groups.
- A search with no matches does not change the Genre field.
- Selecting a suggestion updates only the Genre input; it does not save tags automatically.
- Network or service errors are displayed in the editor and recorded in diagnostics.
- The metadata editor can still be cancelled normally after a lookup.
- Existing playlist, scan, sorting and metadata-editing behavior remains unchanged.

The lookup sends the track title and artist to MusicBrainz. It does not upload the audio file. MusicBrainz tags are community-contributed and may be broad or inconsistent.


## Album Metadata Research

When viewing an album's track list, use **Research album metadata** beside the Back control. Nocturne researches each available track separately and displays a genre selector for each one. Track-level tags are listed first, followed by release-group and artist references. Broader references are never applied automatically.

You can choose a recommendation independently for each song. Alternatively, enter a shared genre in **Apply one genre to selected tracks**; with the checkbox enabled it applies to all tracks, and with it disabled it applies only to checked tracks. A shared value takes precedence over an individual selection for the same track.

Use **Export selected edits** to create a ZIP containing edited copies only. A track is included when it has an individual genre selected or is included in the shared-genre operation. Tracks without a chosen genre are not changed. Original files remain untouched.

## Album research test steps

1. Open the Albums view and choose an album.
2. In the album's track list, select **Research album metadata**.
3. Let the lookup finish. Requests are made sequentially with the existing MusicBrainz rate-limit delay.
4. Check that each song has its own result row and genre selector.
5. Choose different genres for two or more tracks and export.
6. Open the ZIP and verify that only chosen tracks are included and each copy has its selected Genre tag.
7. Repeat with a shared genre, first applying it to all tracks and then only to checked tracks.
8. Confirm that the original audio files have not been modified.

## Version labels

- Stable releases use `major.minor.patch` and appear in the public changelog.
- Development builds use a suffix such as `2.4.0-dev.3` and are used for testing.
- Release candidates use a suffix such as `2.4.0-rc.3` before a stable release.
- Development and release-candidate builds do not create public stable changelog entries.


## Album research reliability · dev.4

This build improves album research result reporting and MusicBrainz request handling.

- Requests remain sequential and are spaced by at least 1.1 seconds.
- HTTP 503 responses are retried up to two additional times, with increasing waits. A `Retry-After` header is respected when provided.
- Album research fetches detailed metadata only for the best recording match instead of requesting details for three candidates per track.
- The album view shows separate counters for tracks with suggestions, matched tracks without genre tags, tracks with no matching recording, and temporary request errors.
- Temporary errors are not counted as missing matches or as evidence that a track has no genre.
- Tracks with no matching recording do not show an editable recommendation selector.

### Additional test steps

1. Repeat the album research on 1940 Carmen.
2. Watch the four counters while the search progresses.
3. Confirm that an HTTP 503 is retried and, if it persists, counted under **Temporary errors**.
4. Confirm that **No tags** is used only when a recording match exists but no genre tags are available from the queried sources.
5. Confirm that **No match** is used only when MusicBrainz returns no matching recording.
6. Confirm that a successful result still allows individual genre selection and album-wide genre application.
7. Check Diagnostics for `album_metadata_research_track_failed` entries and their HTTP status.

MusicBrainz documents a maximum of one request per second per application. A 503 can indicate request throttling or temporary server load; it does not prove that a recording is absent.


## Collaboration-aware matching · dev.5

- Recording search first uses title + credited artist.
- If no results are returned, it retries with title + album, then title + artist name.
- Candidate ranking considers normalized title, album association, artist-credit overlap, duration when available, and MusicBrainz search score.
- The UI continues to show the selected recording's MusicBrainz match score and source-separated genre tags.
- This fallback is intended for guest credits and collaborations such as “Si alguna vez” (Mon Laferte & El David Aguilar).

### Test steps
1. Search “Si alguna vez” from the Norma album.
2. Confirm the selected MusicBrainz recording title and artist credit correspond to the collaboration.
3. Confirm the album association points to Norma, not an unrelated recording with the same title.
4. Compare the result with an ordinary Mon Laferte solo track to ensure the primary search path still works.
5. Confirm a failed fallback remains a no-match or temporary error, never an automatic metadata edit.

The search uses MusicBrainz recording fields `recording`, `artist`, `artistname`, and `release`; these fields are documented in the MusicBrainz API search reference.


## Automatic MusicBrainz retries · dev.7 (functional 2.3.4 base)

Both individual Genre Research and Album Metadata Research use the same request layer, so transient service failures are retried automatically in either workflow.

- Up to **three additional attempts** are made after the initial request (four attempts total).
- Retryable HTTP responses: **429, 502, 503 and 504**.
- Network failures and request timeouts are retried as well. Each request has a 15-second timeout where the browser supports `AbortController`.
- Backoff grows between attempts. When MusicBrainz supplies `Retry-After`, Nocturne uses that delay.
- Requests remain sequential and preserve the minimum 1.1-second spacing.
- A successful lookup is returned immediately; temporary failures are never converted into “No match” or “No tags”.
- If all attempts fail, the existing individual or album result displays a temporary error. Diagnostics records each automatic retry as `musicbrainz_request_retry`.

### Additional test steps

1. In the individual metadata editor, run **Research genre online** on a track. Confirm normal results still appear.
2. Repeat for an album using **Research album metadata**.
3. When MusicBrainz returns a retryable error, confirm Nocturne waits and retries without requiring another click.
4. Confirm successful results remain visible and selectable after subsequent tracks encounter temporary errors.
5. If all attempts fail, confirm the track is reported as a temporary error, not as “No match” or “No tags”.
6. Export selected album edits and verify original audio files remain unchanged.
7. Export Diagnostics and check for `musicbrainz_request_retry` entries with the status, attempt number and wait duration.

These tests require a real browser session and live MusicBrainz responses; syntax and archive checks alone do not validate live retry behavior.


## 2.4.0-dev.8 — mobile dialog clipping regression
- Open metadata details and MusicBrainz genre research dialogs on a narrow mobile viewport.
- Confirm all four rounded corners remain visible while scrolling to the top and bottom.
- Confirm dialog content scrolls internally without painting outside the rounded shell.
- Recheck desktop dialog sizing and action buttons.


## dev.14 — Album multi-genre selection and original filenames
- In Album Metadata Research, select two or more genre checkboxes for one song; verify the other songs remain unchanged.
- Export and inspect the edited audio tags: the selected genres should be written as multiple genre values, not one comma/semicolon-concatenated text value.
- Leave a song's genre checkboxes empty and verify its original genre is retained unless the shared-genre option applies to it.
- Verify the shared-genre option applies only to its configured track scope and overrides that track's individual selections only within that scope.
- Verify exported ZIP entries use the original audio filename and extension, with no `- edited` suffix or URI-encoded path in the filename.
- Test filenames containing spaces, accented characters, apostrophes, and non-Latin characters.
- Test duplicate original filenames: both files must remain in the ZIP, each with its original basename preserved.
- Confirm original source audio files remain untouched.


## dev.15 — Album Research match labels
- Run Album Metadata Research for an album with primary and secondary genre suggestions.
- Verify every genre suggestion displays Good match, Possible match, or Limited match, consistent with the same suggestion in individual Genre Research.
- Verify labels are assigned per genre, not copied from the overall recording match score.
- Confirm selecting multiple genres and exporting still works, and that original filenames remain unchanged in the ZIP.


## dev.16 — Manual retry
- Force or encounter a MusicBrainz HTTP 503 for one album track; verify automatic retries still occur.
- After automatic retries are exhausted, use Retry on that track; verify only that track is researched and counters update correctly.
- Verify a successful retry replaces the temporary-error card with genre suggestions and confidence labels.
- Verify another track’s selections remain unchanged and the album is not researched again.

## 2.4.0-dev.18 — Genre separators and custom per-track values

1. In Album Research, select two suggestions for one song and enter a custom genre for that same song. Export and inspect the embedded Genre tag; the values should appear as `genre A / genre B / custom genre`, not as semicolon-separated values.
2. Enter a custom genre for a track with a temporary MusicBrainz error or no match. Confirm it can still be exported without a successful research result.
3. In Edit All / Batch Metadata Editor, select all tracks from an album. Enter different custom genres for two tracks and leave the remaining per-track fields blank. Export and inspect each edited file.
4. Enter a shared Genre value and also a per-track custom genre. Confirm the per-track value overrides the shared Genre only on that track; other selected tracks receive the shared value.
5. Type multiple genres separated by semicolons in a manual Genre field. Confirm Nocturne writes them with ` / ` as the separator.
6. Confirm accented genre names are preserved, duplicate names are removed case-insensitively, filenames remain original, and source audio files are untouched.


## 2.4.0-dev.19 — Album grouping and individual multi-genre selection
1. Load two different artists with albums sharing the same album title. Verify they appear as separate album cards.
2. Open each card and verify only tracks with that album title and Album Artist appear; run Album Research and confirm the same scope.
3. Verify album-card track counts remain visible with very long artist credits.
4. In individual Genre Research, click two different recommended genres. Verify both remain in the Genre field separated by ` / `.
5. Click the same recommendation twice and verify it appears only once. Add a manually typed genre and verify it is preserved when another recommendation is clicked.
6. Save the edited copy and inspect the embedded Genre tag. Confirm originals remain untouched.


## 2.4.0-dev.21 — Matching, partial research and ZIP export safeguards
- Confirm exact recording title and sufficient credited-artist overlap before accepting a MusicBrainz result.
- Verify fallback searches run when an earlier query returns only weak candidates.
- Verify match score reflects Nocturne's match calculation, not MusicBrainz search relevance.
- Verify artist-level tag counts cannot promote a genre to Good match without track-level support.
- Simulate release-group or artist lookup failures and confirm Album Research reports Partial results with a retry action.
- Export duplicate basenames through Album Research, Batch Metadata and Copy Metadata; confirm every ZIP entry is unique and original basenames remain intact.
- Copy tags containing semicolon-separated genres and confirm the output uses slash-separated genres.
- Confirm the individual Edit Tags export still uses the exact original filename.


## 2.4.0-dev.22 — MusicBrainz timing and request coordination
- MusicBrainz HTTP requests now pass through a shared sequential queue, preventing parallel research flows from issuing overlapping requests. Existing retry limits, backoff, timeout and Retry-After handling remain in place.
- Accepted recording matches show the elapsed research time in seconds in individual Genre Research and Album Research. The timer includes recording search and the metadata lookups needed to build suggestions.
- No elapsed-time label is shown when no acceptable recording match is found or research fails.
- Diagnostics records `durationMs` only for accepted matches. Cached results retain their original successful research duration.

Validation still required: run simultaneous research actions and confirm requests remain serialized; compare measured times across repeated tracks; verify no-match and temporary-error rows do not display a duration.


## 2.4.0-dev.23 — MusicBrainz shared metadata cache

1. Research an album with several tracks by the same artist.
2. Confirm every track still receives its own recording search and its own result row.
3. Confirm release-group and artist detail lookups are reused for subsequent tracks; Diagnostics should show `entityCacheHits` greater than zero.
4. Trigger or wait for a temporary error, then use the affected track's Retry button. Confirm failed requests were not cached and the retry can recover independently.
5. Compare genre suggestions with a fresh research run and confirm no genre ranking, match acceptance, or export behavior changed.
6. Confirm original files remain untouched and exported filenames remain unchanged.

This is a development build. Browser, mobile-device, MusicBrainz live-service and TagLib round-trip tests are required before release-candidate status.


## 2.4.0 release-candidate visual regression check

- Verify the Library action toolbar at desktop widths: four visible actions should share one row with equal widths.
- Verify tablet and mobile widths: actions should use a balanced two-column layout, with equal widths and consistent heights.
- Repeat the check inside an album and in other Library views where the shared toolbar appears.


## Filename Optimizer — download-only workflow

1. Open Filename Optimizer for an audio track and edit the filename manually.
2. Confirm the only file action is **Download renamed file**; no desktop rename or folder-connection control is present.
3. Download a renamed copy and verify the audio content is preserved and the original file remains unchanged.
4. Verify the original track-number prefix (for example, `01.` or `01 -`) and original extension are retained.
5. Test spaces, apostrophes, accented characters and invalid filename characters.
6. Test an audio file that has a same-basename `.lrc` lyric file; the lyric must not be treated as a duplicate audio track.
7. Test two audio files with the same basename in different folders. When the original file is requested after library restoration, verify the selected file is checked against the available source fingerprint before download.
8. Confirm the download does not claim to rename the source file or update M3U paths, favorites, collections or the library automatically.

