# Changelog

All notable changes to MDView for Mac.

## 1.6.0 (build 5) — 2026-12-15

### New
- **Liquid Glass design.** The find bar, the "changed on disk" and image
  access messages and the word count now float on glass at the bottom of the
  document, so the page never jumps when they appear and its first lines stay
  in view. The command palette floats over the window like Spotlight.
- **New welcome screen** with four large actions, a Clear button for recent
  documents and Remove from Recents on every recent item.
- **Theme gallery in Settings**: each theme is a small page in its own
  colours; click one to switch.
- **About MDView** window with the version, release notes and website, and a
  Help menu with the Feature Tour and Release Notes.
- **New icon**: the ENTITY pixel "E" on a page with a folded corner.
- **Folders come back**: a window reopens with the folder it had open, and
  the Files list includes Markdown files in subfolders (with the subfolder
  shown under each name), matching folder search.
- Fluid spring animations throughout; with Reduce Motion on they become
  simple fades. Glass follows Reduce Transparency.

### Fixed
- The command palette could show the previous results while you typed (the
  list kept its old rows); results now always match the query, and pointing
  at a row selects it.
- Opening a recent document that was moved or deleted showed a bare error;
  MDView now explains it and offers to remove it from the list or find the file.
- Pressing ⌘F with the find bar already open now puts the cursor back in the
  search field, and closing the find bar or the palette returns the keyboard
  to the document, so the arrow keys and Space scroll again.

### Performance
- Opening a 200-section maths document with four diagrams costs about 1.2 s
  of CPU in total (app and web content), against 1.3 s for 1.5.0; with the
  document open and nothing happening, MDView stays at 0.0 % CPU (measured
  over 60 s). The glass surfaces are static, so they add no idle work.

The Android app (1.4.0) and the Windows and Linux app (1.3.0) get the new
icon; on Linux the window now shows it too.

## 1.5.0 (build 4) — 2026-12-08

### New
- **Terminal theme**: a dark theme that colours by meaning, like a terminal
  UI. Headings and list bullets are warm orange, **bold** is bright white,
  `inline code` is soft blue, links are blue and *italics* are pale amber.
  Body text stays neutral, so long documents stay easy to read. Callouts,
  highlights, diffs, code and diagrams follow the theme. Choose it in
  Settings → Theme; your files need no changes.

The Android app (1.3.0) gets the same theme, with matching app colours.

The Windows and Linux app (1.2.0) gets it too, as a theme in *View → Theme*.
Existing Windows installs update to it automatically; a themes folder from
1.1.0 gains `terminal.css` and keeps everything else as you left it.

## 1.4.0 (build 3) — 2026-12-08

### New
- **Quick Look**: press Space on a Markdown file in Finder to see it rendered
  by MDView's engine — maths, diagrams, highlighted code, callouts and front
  matter. The preview never loads anything from the network. Needs MDView in
  the Applications folder.

### Fixed
- Numbered equations (`align`, `equation`, `gather`, …) were all numbered (1).
  Numbers now run through the whole document and stay right while you edit.
- Export as HTML started while a document with maths was still loading
  exported the page as it was; it now waits for the document.
- Opening a folder search result while the find bar's *Regular Expression*
  option was on treated the search text as a pattern; it is now matched
  literally, as in the folder search.

### Performance
- Opening a 200-section maths document with four diagrams costs about 0.9 s of
  CPU in total (app and web content processes); idle afterwards stays at
  0.0–0.1 % (measured over 30 s, same as 1.2.0).

The Android app (1.2.1) shares the engine and gets the equation-numbering fix.

## 1.3.0 (build 2) — 2026-11-06

### New
- **Command palette** (⇧⌘P): fuzzy search over every command, the document's
  headings, recent documents and the files in the open folder.
- **Back and Forward** (⌘[ / ⌘], toolbar buttons) between documents shown in a
  window, returning to the section you were reading. Links such as
  `notes.md#setup` open the file at that heading.
- **Find options**: Match Case, Whole Words and Regular Expression, with a
  "3 of 12" match count and an "Invalid pattern" hint. Matches are drawn with
  the CSS Custom Highlight API, so finding never changes or relayouts the
  document; highlights stay current while you edit in Split layout.
- ⌘F / ⌘G / ⇧⌘G search the source in the Editor layout.
- **File ▸ Open Recent** menu.
- **Live reload**: a file changed by another app updates immediately; with
  unsaved edits a bar offers Reload or Keep My Changes. The open folder's file
  list follows additions and removals too.
- **Reading position** is remembered per document.
- **Export as HTML** (⌥⇧⌘E): one self-contained file — local images are
  embedded, diagrams drawn, maths fonts included, no scripts.
- Extended Markdown: GitHub alerts, `:::` admonitions, footnotes, YAML front
  matter card, `==mark==`, `++ins++`, `~sub~`, `^sup^`, document-wide
  `\newcommand` macros and `\ce{}` chemistry.
- Plain-text editor without smart quotes or dash substitution, with
  editor-to-preview scroll sync in Split layout.
- Local video and audio play (byte-range responses); media never autoplays.
- Next / Previous Section (⌥⌘↓ / ⌥⌘↑).

### Fixed
- Closing a window with unsaved edits discarded them silently. The window now
  asks to save (close button and ⌘W), and Quit no longer asks again about a
  window you already closed.
- ⌘W did nothing: replacing the File menu's save group had removed the
  standard Close item. *File ▸ Close Window* (⌘W) is back.
- Printing and PDF export could fail under the App Sandbox: the app was missing
  the printing entitlement.
- Undo after a document was reloaded from disk could apply edits to the wrong
  text, and undo could bring back the previous document's text after opening
  another file. A reload is now one undoable step and each document starts with
  a fresh undo history.
- Recent documents were per window: two windows overwrote each other's list.
  The list is now shared and always up to date.
- Folder search kept scanning for every superseded query; it now stops, skips
  package contents and `node_modules`, and no longer piles up work while typing.
- Two Swift concurrency warnings (main-actor functions passed as nonisolated
  closures).

### Security
- Raw HTML using `class="math"` could skip the HTML sanitiser (the sanitiser
  trusted that class to mark KaTeX output). Typeset maths is now marked with a
  per-page secret instead.
- The Content Security Policy allowed any `mdview-doc:` script, including files
  next to the document; only the bundled diagram engine may load now.
- SVG `<animate>`/`<set>` values containing `javascript:` URLs are stripped.
- A link in a document to an application, script or other executable is
  revealed in Finder instead of being launched with one click.
- KaTeX updated from 0.16.8 to 0.16.47 (with the matching mhchem), fixing
  CVE-2024-28243 and CVE-2024-28244 (a document could hang the preview with
  runaway macro expansion).

### Performance
- Rendering is incremental: an edit re-renders only the changed blocks; maths
  is typeset once and cached; Mermaid (3 MB) loads only for documents with a
  diagram and draws diagrams as they come into view; off-screen blocks skip
  layout and paint; file watching uses kernel events, not polling.
- Open-ended media range requests are answered in 8 MB chunks instead of
  reading a whole film into memory.
- Idle with a 200-section maths document open: about 0.15 % CPU for the app and
  0.2 % for its web content process (measured over 60 s).

## 1.2.0 — 2026-09-27

- Native SwiftUI app for macOS: sidebar with outline, files and folder search;
  preview, split and editor layouts; six themes; find; export as PDF; print.
