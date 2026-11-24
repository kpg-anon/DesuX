# Changelog

All notable changes to `desuX` will be documented here.

## [3.1.3] - 2026-11-24

### Fixed

- With some proxy setups the Cloudflare check for the file host started over again and again, in the tab opened by **Open the check** and in the helper tab's frame, leaving only a moment to click its box. While a check was pending DesuX kept sending requests to the file host: the helper sent a `HEAD` request every 4 seconds, its frame ran a second copy of the check at the same time as the foreground tab, and every newly hovered file was requested directly and again by the helper. Now nothing else is sent to the file host while a check is pending. The helper shows the check in its frame only while the helper tab is in the foreground, holds new requests until the check is done, and sends one `HEAD` request when you come back to a desuarchive.org tab or to the helper tab. Hover previews and `S` downloads on that board go straight to the helper while the check is pending.

## [3.1.2] - 2026-11-15

### Fixed

- Pressing `F` (Fappe Tyme) in the middle of a thread usually left the window at the bottom of the thread. The scroll offset stayed the same while the page got much shorter, so the browser clamped it to the end. Now the post at the top of the window stays where it was. If that post is hidden, the next post with a file takes its place, and pressing `F` again without scrolling returns to the hidden post.
- Posts without a file that arrived after `F` was pressed were shown when the others were hidden, and the other way round. `F` now sets every such post to the same state.

## [3.1.1] - 2026-11-10

### Changed

- The gallery's previous/next buttons are drawn with CSS and an inline SVG: a dark tab on each edge of the window with a grey chevron. Their colours can be restyled through `--nav-arrow-bg` and `--nav-arrow-fg`.

### Fixed

- Without a `cf_clearance` cookie for the file host, previews and the gallery stayed on the spinner until the user opened a file in a tab and reloaded the page. The helper tab ran Cloudflare's check in a frame in a background tab, where nobody could see or click it, and gave up after 30 seconds. Now a bar on the desuarchive.org page offers **Open the check**, which opens the file in a foreground tab; the helper polls the file host with a `HEAD` request every 4 seconds and loads the waiting files as soon as the check has been passed in any tab. Requests wait for the check for up to 5 minutes instead of failing after 45 seconds.
- A gallery file whose helper request failed was never requested again until the page was reloaded.
- The hover preview kept its spinner turning beside the error note.

### Removed

- The unused base64 PNG arrow and close images (`src/assets/base64-icons.js`), which also created three `blob:` URLs on every page load.

## [3.1.0] - 2026-11-10

### Added

- Settings menu, opened from the **DesuX** link in the site's top bar or the userscript manager's menu. Hover preview, infinite scroll, gallery mode, the `S` download key, the `F` Fappe Tyme key and the helper tab can each be switched off. Settings are shared between tabs and apply at once.
- Helper tab for files behind Desuarchive's Cloudflare check (see "Blocked files and the helper tab" in the README). One background tab on `desu-usergeneratedcontent.xyz/desux-helper` fetches the files that a desuarchive.org page is refused and passes them back.
- Mouse wheel scrolls the gallery's thumbnail strip.
- `desuX.greasyfork.user.js`, a build output with the Greasy Fork listing's namespace and no update URLs, for Greasy Fork to sync from.

### Changed

- The hover preview is placed beside the pointer and follows it, the way 4chan X places its image hover, instead of sitting in the centre of the window.
- A file that has to come through the helper tab shows a spinner until it has loaded.
- Versions are now three-part (`3.1.0`).
- The build takes its packages from `DESUX_DEPS_DIR` / `DESUX_ESBUILD_DIR` or sibling project folders; the old hard-coded paths no longer existed. The gallery bundle is now built with React 19.2.3 and Tailwind 4.3.3.

### Fixed

- Hover previews, the gallery and `S` downloads on boards whose full-size files Cloudflare checks (`/trash/` since November 2026). They showed a broken image, or saved an HTML page.

## [3.0] - 2026-04-14

### Added

- Complete gallery UI overhaul: ported the React-based gallery from the 4chmg2 project, rendered inside a Shadow DOM with compiled Tailwind CSS.
- Gallery now features a full-screen lightbox with pan, zoom (scroll wheel), pinch-to-zoom, and keyboard navigation.
- Thumbnail strip with pink accent border highlighting the currently viewed media, toggled with `T`.
- Slideshow mode with configurable interval (Space to toggle).
- Image flip (`H`) and rotation (`R`) with transforms preserved on download.
- Video player with inline seekbar, play/pause, mute, frame stepping (`< >`), and playback speed controls (`[ ]`).
- Keyboard shortcut overlay (hover `K` badge in gallery).
- Fullscreen mode (`F`) with auto-hiding overlay.
- File size and resolution displayed in gallery info overlay.
- Thread scroll sync: navigating media in the gallery updates the URL hash and scrolls the background thread to the corresponding post (thread pages only).
- Cross-origin download support via `GM_xmlhttpRequest` blob fetch, bypassing CORS restrictions.
- Transformed image downloads: flipped/rotated images are rendered to canvas via `createImageBitmap` and saved with transforms applied.
- Gallery works on search result pages, collecting all media including items loaded via infinite scroll.

### Changed

- Moved to a modular source layout under `src/modules/` with a build pipeline in `build/build-userscript.mjs`.
- Gallery navigation arrows now use Lucide `ChevronLeft`/`ChevronRight` icons, vertically centered relative to the visible media area (adjusts for thumbnail strip).
- Updated `@downloadURL` and `@updateURL` to point to the new repository at `github.com/kpg-anon/DesuX`.
- Added `@license MIT` to userscript metadata.
- File metadata parsing now handles KiB/MiB/GiB units used by desuarchive.
- Media collection runs every time the gallery opens (not just on first open), so new items from infinite scroll are always included.

### Fixed

- Fixed Tailwind CSS candidate extraction losing class names inside template literal expressions, which caused missing hover/opacity/border utilities.
- Fixed nav arrow images blocked by Content Security Policy (`img-src` rejecting `data:` and `blob:` URLs) by switching to inline SVG.
- Fixed thumbnail strip border not visible due to Tailwind v4 `@property --tw-border-style` defaulting to `none` in Shadow DOM.
- Fixed download button navigating away instead of saving files by delegating to `GM_xmlhttpRequest` for cross-origin blob downloads.
- Fixed file size not displaying in gallery overlay due to metadata extraction stopping before the size text node and regex not matching `KiB`/`MiB` units.
- Narrowed the Roboto font override so it no longer breaks Font Awesome or other icon fonts on the page.
- Improved search-page loading with better request pacing and media deduplication.

## [2.6] - 2026-04-13

### Added

- Added a gallery overlay play badge for video thumbnails so `webm` and `mp4` items are easier to distinguish from still images.

### Changed

- Bumped the userscript version to `2.6`.
- Narrowed the Roboto font override so it no longer breaks Font Awesome or other icon fonts on the page.
- Improved search-page loading behavior to reduce rate-limit pressure with better request pacing and media deduplication.
- Improved the `S` hotkey download flow so saving hovered media is more reliable.

### Fixed

- Fixed the image-only `F` toggle so reply quote hover previews continue to work while hidden posts remain filtered from normal view.
