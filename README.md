<div align="center">

<img src="screenshots/icon.png" width="96" alt="MDView">

# MDView

**A fast, offline desktop reader for Markdown — built for documents full of mathematics.**

Like Acrobat Reader, but for `.md`. Open a file, read it, close it.
No account, no cloud, no telemetry, no editor you didn't ask for.

[![Download](https://img.shields.io/badge/Download-Latest%20Release-2f6feb?style=for-the-badge)](../../releases/latest)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Windows%20%7C%20Linux%20%7C%20MacOS%20%7C%20Android-lightgrey?style=for-the-badge)](../../releases/latest)

<img src="screenshots/hero.png" width="900" alt="MDView showing a rendered Markdown document">

</div>

---

## Why

Most Markdown viewers treat mathematics as an afterthought. They handle `$x^2$`
and give up on `\begin{align}`, or they render equations but choke on a
thousand of them. MDView is built the other way round: **the maths comes
first**, and everything else is expected to keep up with it.

- Every LaTeX delimiter style, including bare AMS environments
- KaTeX for speed, with a full MathJax fallback so nothing is ever lost
- A 1000-equation document opens in **114 ms** and scrolls at **144 fps**
- Works completely offline — the only network request it will ever make is an
  update check, and that can be turned off

---

## Download

Grab the installer for your platform from the
**[latest release](../../releases/latest)**.

| Platform | File | Notes |
|---|---|---|
| macOS 27 or later (Apple silicon) | `MDView-1.6.0.dmg` | Open the disk image and drag MDView to Applications |
| Windows 10/11 (64-bit) | `MDView-Setup-1.3.0-x64.exe` | Recommended for most PCs |
| Windows on ARM | `MDView-Setup-1.3.0-arm64.exe` | Surface Pro X, Snapdragon laptops |
| Windows (either) | `MDView-Setup-1.3.0.exe` | Universal installer, both architectures |
| Windows, no install | `MDView-Portable-1.3.0.exe` | Runs from a USB stick, writes no registry keys |
| Linux (64-bit) | `mdview-1.3.0.tar.gz` | Extract and run `./mdview` |
| Android 8 or later | `MDView-1.4.0.apk` | Open the file on your phone to install |

> **Windows SmartScreen** may warn on first run because the installer is not
> code-signed with a paid certificate. Choose *More info → Run anyway*.
>
> **macOS** may say MDView "can't be opened" the first time, because the app is
> not yet notarized by Apple. Open *System Settings → Privacy & Security*,
> scroll down and choose *Open Anyway*. You only need to do this once.

After installing, `.md`, `.markdown`, `.mdx`, `.qmd` and `.rmd` files can be
opened by double-clicking them (on the Mac: `.md`, `.markdown`, `.mdown`,
`.mkdn` and `.mdx`).

---

## MDView for Mac

Version 1.6.0 is a native macOS app, written from the ground up in SwiftUI
and designed for Liquid Glass. It looks and behaves like the apps that ship
with your Mac, and it is built to sit open all day: at idle it uses no CPU at
all.

- **Liquid Glass** — the find bar, messages and word count float on glass at
  the foot of the page, the command palette floats over the window like
  Spotlight, and every change moves with a gentle spring (a simple fade with
  Reduce Motion)

- **Native window** — standard title bar and toolbar, the document's icon in
  the title bar, and the familiar dot in the close button when there are
  unsaved changes
- **Sidebar** with an outline that follows you as you scroll, a folder
  browser (subfolders included) with recent documents shared by every window,
  and search across every file in a folder; each window reopens with its
  document and folder
- **Three layouts** — preview, editor, or both side by side, with the preview
  following the editor as you scroll
- **Command palette** (<kbd>⇧</kbd><kbd>⌘</kbd><kbd>P</kbd>) — type a few
  letters of any command, heading, recent document or file in the open folder
- **Back and forward** between linked documents, like a browser; a link such
  as `notes.md#setup` opens the file at that heading
- **Find in document** with *Match Case*, *Whole Words* and *Regular
  Expression* options and a "3 of 12" match count; matches are highlighted
  without touching the document. In the Editor layout ⌘F searches the source
- **Live reload** — when another app saves the file, MDView updates at once;
  if you have unsaved edits it asks whether to reload or keep them
- **Reading position** — each document reopens at the section you were reading
- **Seven themes** — System, Light, Dark, Sepia, Nord, High Contrast and
  Terminal, shown as a gallery of miniature pages in Settings — plus three
  typefaces and four page widths
- **Export as PDF** (paginated), **Export as HTML** (a single self-contained
  file with images, diagrams and maths embedded), **Print** and **Share**
- **Local images, video and audio** next to your document are shown; MDView
  asks once for permission to read the folder and remembers it. Media never
  plays or downloads until you press play
- **Quick Look** — press Space on a Markdown file in Finder to see it
  rendered, maths and diagrams included, without opening the app
- **Drag and drop** a Markdown file anywhere in the window to open it
- Asks before closing a window, closing a document or quitting with unsaved
  changes
- **Safe with untrusted files** — raw HTML is sanitised and the page runs
  under a strict Content Security Policy, so a document can never run script;
  links to applications or scripts are revealed in Finder instead of launched
- Fully sandboxed

| Action | Shortcut |
|---|---|
| New document / new window | <kbd>⌘</kbd><kbd>N</kbd> / <kbd>⇧</kbd><kbd>⌘</kbd><kbd>N</kbd> |
| Open file / folder | <kbd>⌘</kbd><kbd>O</kbd> / <kbd>⇧</kbd><kbd>⌘</kbd><kbd>O</kbd> |
| Save / Save As | <kbd>⌘</kbd><kbd>S</kbd> / <kbd>⇧</kbd><kbd>⌘</kbd><kbd>S</kbd> |
| Close window / close document | <kbd>⌘</kbd><kbd>W</kbd> / <kbd>⌥</kbd><kbd>⌘</kbd><kbd>W</kbd> |
| Preview / Split / Editor | <kbd>⌘</kbd><kbd>1</kbd> / <kbd>⌘</kbd><kbd>2</kbd> / <kbd>⌘</kbd><kbd>3</kbd> |
| Command palette | <kbd>⇧</kbd><kbd>⌘</kbd><kbd>P</kbd> |
| Back / forward | <kbd>⌘</kbd><kbd>[</kbd> / <kbd>⌘</kbd><kbd>]</kbd> |
| Next / previous section | <kbd>⌥</kbd><kbd>⌘</kbd><kbd>↓</kbd> / <kbd>⌥</kbd><kbd>⌘</kbd><kbd>↑</kbd> |
| Find, next, previous | <kbd>⌘</kbd><kbd>F</kbd>, <kbd>⌘</kbd><kbd>G</kbd>, <kbd>⇧</kbd><kbd>⌘</kbd><kbd>G</kbd> |
| Bigger / smaller / actual-size text | <kbd>⌘</kbd><kbd>+</kbd> / <kbd>⌘</kbd><kbd>−</kbd> / <kbd>⌘</kbd><kbd>0</kbd> |
| Print / export PDF / export HTML | <kbd>⌘</kbd><kbd>P</kbd> / <kbd>⇧</kbd><kbd>⌘</kbd><kbd>E</kbd> / <kbd>⌥</kbd><kbd>⇧</kbd><kbd>⌘</kbd><kbd>E</kbd> |
| Show or hide the sidebar | <kbd>⌃</kbd><kbd>⌘</kbd><kbd>S</kbd> |
| Settings | <kbd>⌘</kbd><kbd>,</kbd> |

**Built for battery life.** Editing re-renders only the blocks you changed
(a keystroke in a 1000-equation document costs a few milliseconds instead of
a full re-layout), each formula is typeset once and cached, the 3 MB diagram
engine loads only for documents that contain a diagram and draws diagrams as
you scroll to them, off-screen blocks skip layout and paint, and file watching
uses kernel events rather than polling. With a document open and nothing
happening, MDView and its web content use no measurable CPU.

<div align="center">
<img src="screenshots/mac-reader.png" width="700" alt="MDView for Mac with the command palette floating on Liquid Glass">
<br><br>
<img src="screenshots/mac-find.png" width="700" alt="MDView for Mac with the find bar floating on glass at the foot of the page">
<br><br>
<img src="screenshots/mac-quicklook.png" width="500" alt="Quick Look preview of a Markdown file in Finder">
</div>

See [CHANGELOG.md](CHANGELOG.md) for what changed in each release.

---

## Mathematics

Every form an editor, a paper, or a chat assistant is likely to produce:

| Syntax | Example |
|---|---|
| Inline, dollars | `$e^{i\pi} + 1 = 0$` |
| Inline, parentheses | `\(a^2 + b^2 = c^2\)` |
| Display, dollars | `$$ \int_0^1 x^2\,dx $$` |
| Display, brackets | `\[ \sum_{k=1}^{n} k \]` |
| Bare environments | `\begin{align} … \end{align}` |
| Fenced blocks | ` ```math `, ` ```latex `, ` ```katex ` |
| Chemistry | `\ce{CO2 + C -> 2 CO}` |
| Your own macros | `\newcommand{\R}{\mathbb{R}}`, declared anywhere |

All the AMS environments work at the top level with no delimiters at all:
`equation`, `align`, `gather`, `multline`, `flalign`, `alignat`, `split`,
`cases`, `array`, `matrix`, `pmatrix`, `bmatrix`, `vmatrix`, `CD`, and every
starred variant.

Prose is left alone. `$5 and $10`, `` `$HOME` ``, and `$PATH` inside a code
fence are never mistaken for equations.

<div align="center">
<img src="screenshots/math.png" width="900" alt="Inline maths, display equations, aligned systems and matrices">
</div>

---

## Everything else it renders

<table>
<tr><td width="50%" valign="top">

**Markdown**
- Tables — multi-line, rowspan, headerless
- Task lists, footnotes, definition lists
- `==highlight==`, `++insert++`, `~sub~`, `^sup^`
- Abbreviations, emoji shortcodes, attributes
- YAML front matter as a metadata card
- Collapsible `<details>` sections
- Raw HTML, always sanitised first

</td><td width="50%" valign="top">

**Beyond Markdown**
- Mermaid diagrams — 13 types
- ~190 languages of syntax highlighting
- Line-coloured `diff` blocks
- Admonitions in both `> [!NOTE]` and `:::note` styles
- Copy button and soft-wrap on every code block
- Relative images, video and audio
- Export to PDF, Word, HTML, PNG and plain text

</td></tr>
</table>

<div align="center">
<img src="screenshots/diagrams-dark.png" width="900" alt="Mermaid flowchart and sequence diagram in dark theme">
<br><br>
<img src="screenshots/admonitions.png" width="450" alt="Admonition callouts">
<img src="screenshots/code-dark.png" width="450" alt="Syntax highlighted code blocks">
</div>

---

## The reading experience

- **Outline sidebar** that follows you as you scroll, with a filter box
- **Find in document** with regex and case options
- **Command palette** on <kbd>Ctrl</kbd>+<kbd>K</kbd> for everything else
- **Tabs**, drag-and-drop, recent files, and a folder browser
- **Live reload** when a file changes on disk — unsaved edits are never lost
- **Optional editor pane** with synchronised scrolling, when you do want to edit
- Light, dark and system themes; four reading widths; three type families
- Focus mode, full screen, zoom — all remembered between sessions
- Open tabs are restored the next time you launch

<div align="center">
<img src="screenshots/editor.png" width="900" alt="Split editor and live preview">
</div>

---

## Search a whole folder

Point MDView at a folder and <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd>
searches every Markdown file in it — with case, whole-word and regular
expression options. Results group by file with line numbers; click one and the
document opens with the matching block highlighted.

Fast enough to be interactive: a nine-file folder with a hundred matches
resolves in under 20 ms.

<div align="center">
<img src="screenshots/search.png" width="900" alt="Folder-wide search with grouped, highlighted results">
</div>

---

## Make it look how you want

Drop a `.css` file into the themes folder and it becomes a theme, selectable
from *View → Theme*. Edit the file in any editor and the window restyles as
you save — no restart, no reload.

MDView ships with **Sepia**, **Nord**, **High Contrast**, **Terminal** and **Wide Serif**,
plus a README in the folder explaining the design tokens. Overriding a handful
of variables is usually all it takes:

```css
:root {
  --bg: #f6efe3;        /* page background   */
  --fg: #453b2d;        /* body text         */
  --accent: #9a6428;    /* links, highlights */
}
```

<div align="center">
<img src="screenshots/theme-sepia.png" width="450" alt="Sepia theme">
<img src="screenshots/theme-nord.png" width="450" alt="Nord theme">
</div>

---

## Keyboard shortcuts (Windows & Linux)

| Action | Shortcut |
|---|---|
| Open file / folder | <kbd>Ctrl</kbd>+<kbd>O</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> |
| Open recent file | <kbd>Ctrl</kbd>+<kbd>1</kbd>…<kbd>9</kbd> |
| New / close tab | <kbd>Ctrl</kbd>+<kbd>T</kbd> / <kbd>Ctrl</kbd>+<kbd>W</kbd> |
| Next tab | <kbd>Ctrl</kbd>+<kbd>Tab</kbd> |
| Find in document | <kbd>Ctrl</kbd>+<kbd>F</kbd> |
| Search in folder | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd> |
| Back / forward | <kbd>Alt</kbd>+<kbd>←</kbd> / <kbd>Alt</kbd>+<kbd>→</kbd> |
| Command palette | <kbd>Ctrl</kbd>+<kbd>K</kbd> |
| Go to heading | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> |
| Previous / next heading | <kbd>Ctrl</kbd>+<kbd>↑</kbd> / <kbd>Ctrl</kbd>+<kbd>↓</kbd> |
| Toggle outline | <kbd>Ctrl</kbd>+<kbd>\\</kbd> |
| Toggle editor | <kbd>Ctrl</kbd>+<kbd>E</kbd> |
| Toggle theme | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> |
| Focus mode | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>D</kbd> |
| Text size | <kbd>Ctrl</kbd>+<kbd>+</kbd> / <kbd>Ctrl</kbd>+<kbd>−</kbd> / <kbd>Ctrl</kbd>+<kbd>0</kbd> |
| Print / export PDF | <kbd>Ctrl</kbd>+<kbd>P</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd> |
| Full screen | <kbd>F11</kbd> |
| Scroll, top, bottom, find | <kbd>j</kbd> <kbd>k</kbd> <kbd>g</kbd> <kbd>G</kbd> <kbd>/</kbd> |

---

## Performance

Measured on a 144 Hz display, where a frame has to be finished in 6.94 ms.

| | Result |
|---|---|
| Launch to visible window | ~310 ms |
| Search a folder of nine documents | 12–20 ms |
| Open a typical document | 60–170 ms |
| Open a 1116-equation, 61 000 px document | 114 ms, maths fills in behind you |
| Scrolling, normal maths density | 6.9 ms/frame — a solid **144 fps** |
| Scrolling, extreme maths density | 14 ms/frame — 72 fps |

Large documents stay responsive because off-screen content is skipped
entirely, equations are typeset after first paint nearest the viewport first,
and nothing measures the document during a scroll.

---

## Privacy

MDView has no analytics, no crash reporting, no accounts and no cloud. The
only network request it ever makes is an update check against this
repository's releases page, which you can switch off in Preferences. Nothing
about the files you open is ever transmitted — they are read from disk and
rendered inside a sandboxed, script-free page.

The Mac version goes further: the app itself makes no network requests of
any kind. The only things ever fetched are remote images that a document
you open links to, exactly as a web browser would show them.

---

## License

[Apache License 2.0](LICENSE) — free to use, including commercially.

<div align="center">
<br>
<img src="screenshots/welcome.png" width="700" alt="MDView for Mac welcome screen">
</div>
