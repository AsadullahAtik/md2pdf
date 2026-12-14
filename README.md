# md2pdf: Obsidian & Markdown to PDF Converter for Windows (Free Desktop App + CLI)

**md2pdf** is a free Windows desktop app (with a command-line tool) that converts **Obsidian and Markdown notes into beautiful, colorful, modern PDFs**. It supports Obsidian callouts, wikilinks, tags, syntax-highlighted code blocks, KaTeX math, Mermaid diagrams, tables, task lists, Bengali (বাংলা) text, and your own signature, with a built-in Markdown editor and live PDF preview.

Built by **Asadullah Atik**. Current version: **v1.12.3**

![Write mode: live preview](docs/demo.gif)

▶️ [Watch the demo video](docs/demo.mp4)

## ⬇️ Download md2pdf for Windows

**[⬇️ Download Latest Version v1.12.3](https://github.com/AsadullahAtik/md2pdf/releases/latest)**

Requirements: Windows 10 or 11 (64-bit). Chrome or Edge is **not** required for the desktop app; the PDF engine is built in.

## Why md2pdf?

If you take notes in Obsidian or Markdown and want to share, print, or study them as clean PDFs, most converters produce plain, unstyled output. md2pdf turns your notes into stylish PDFs with themes, colored callouts, and a table of contents, without needing LaTeX, Pandoc, or any command-line setup.

## Screenshots

### Write mode
![Write mode](docs/images/hero.png)

### PDF output
![PDF output](docs/images/pdf-output.png)

### Convert mode
![Convert mode](docs/images/convert-mode.png)

### Themes
![Themes](docs/images/themes.png)

### Theme editor
![Theme editor](docs/images/theme-editor.png)

### Vault browser
![Vault browser](docs/images/vault-browser.png)

## ✨ Features

### Markdown to PDF conversion
- Convert a single note, multiple notes, or an entire folder into PDF using drag and drop.
- Merge multiple notes into **one PDF**, with each note as a separate chapter.
- Table of contents with accurate page numbers.
- Full Obsidian callout support with customizable callouts.
- Wikilinks, tags, and embedded images support.
- Mathematical equations rendered using KaTeX.
- Mermaid diagram support.
- Syntax-highlighted code blocks.
- Multiple PDF themes and customization options.
- Built-in Markdown editor with live PDF preview.
- Customizable cover pages, headers, footers, watermarks, page backgrounds, and bookmarks.
- Alphabetical index of headings and bold terms.
- Print-friendly mode with white backgrounds, grayscale output, and light code blocks.
- Multiple paper sizes: A4, A5, Letter, Legal, and A3.
- Portrait and landscape page orientations.
- Bengali (বাংলা) text support.
- Keyboard shortcuts for faster and more convenient navigation.

### ✨ Advanced PDF Styling & Customization

Create beautiful and professional PDFs from Markdown using **HTML + inline CSS**.

**Supported Features**
- **Cards**: Gradient backgrounds, box shadows, rounded corners, glassmorphism style
- **Tables**: Colored headers, zebra-striped rows, custom borders, cell alignment
- **Typography**: Custom font size, line-height, letter-spacing, colors, and rainbow text
- **Code Blocks**: Dark theme, language labels, and custom styling
- **Page Design**: Custom cover pages, headers, footers, and page numbers
- **Study Components**: Important, Warning, Tip, Definition, and Example cards
- **Extra Effects**: Progress bars, badges/status pills, gradient buttons, highlight text, metric cards, and quote boxes

**Recommended Practices**
- Keep HTML blocks reasonably small and separate
- Prefer `display: grid` or `<table>` for multi-column layouts
- Avoid very deep nesting and complex `flex` structures
- Test complex designs in the live preview before exporting

Turn your notes into clean, textbook-style study materials instead of plain PDFs.

### Obsidian syntax support
- Callouts (`> [!note]`, `[!tip]`, `[!bug]`, `[!mistake]`, `[!example]`, and more), plus your own custom callouts
- Wikilinks `[[Note]]`, tags `#tag`, `==highlight==`, image embeds `![[image.png]]`
- Math with KaTeX (`$x^2$` and `$$ ... $$`)
- Mermaid diagrams
- Task lists, tables, footnotes, front-matter

### Code blocks
- Syntax highlighting for C++, Java, JavaScript, Python, and many other languages
- Dark or light code theme, line numbers, adjustable font size, language label

### Built-in Markdown editor (Write mode)
- Write notes with a **live PDF preview** beside the editor
- Visual writing pad: bold, italic, links and lists show as formatted text, and the Markdown symbols stay hidden while you write
- Select text to instantly turn it into a callout (Mistake, Bug, Tip, Note, Example…)
- Slash `/` command menu, keyboard shortcuts (Alt+1…9 for callouts)
- Table editing with Tab and Enter, paste images directly, `[[` wikilink autocomplete
- Find and Replace, Focus mode, outline panel
- Autosave and crash recovery

### Customization
- 5 built-in themes: Aurora, Sunset, Forest, Midnight (dark), Paper (print)
- In-app **theme editor** for colors, headings, fonts, and code block styles
- Add your own **signature** as a name or a handwritten signature image
- **Mistakes summary page:** collects all `[!mistake]` callouts onto one page

### Vault browser
- Open your vault, search note titles and content, and filter by tags

### Performance
- Multi-threaded rendering for fast conversion, even for very long notes
- Fast live preview, including with a full-page cover

## Installation

**[⬇️ Download Latest Version v1.12.3](https://github.com/AsadullahAtik/md2pdf/releases/latest)**

1. Download the Setup `.exe` from the link above.
2. Double-click it and follow the installer steps.
3. Launch **md2pdf** from the Desktop or Start menu shortcut.

> **Windows SmartScreen warning:** The app is not signed with a paid code-signing certificate, so Windows may show "Windows protected your PC" or "Unknown publisher". Click **More info → Run anyway** to continue.

## How to Convert Markdown Notes to PDF

1. Open md2pdf.
2. Drag and drop your `.md` files or a folder into the window.
3. Choose a theme and options in the Settings panel.
4. Click **Convert**. Your PDF is created next to the note, or in a folder you choose.

To write notes inside the app, click **Write**, type your Markdown, and press `Ctrl+P` to export a PDF.

## Command-line (CLI)

md2pdf also ships as a command-line tool, useful for scripts and batch conversion. The CLI needs Node.js and a Chrome, Edge or Chromium install (found automatically, or pass `--chrome <path>`).

```bash
# one note
md2pdf binary-search.md

# theme, table of contents and signature
md2pdf binary-search.md -t sunset --toc --signature "Atik"

# a whole vault folder, including sub-folders, into ./pdf
md2pdf ./notes -r -o ./pdf -t my.theme.json

# custom footer and one merged PDF
md2pdf a.md b.md --merge --footer-right "Page {page} of {pages}"
```

Run `md2pdf --help` for every option (themes, cover page, header/footer, watermark, index, print-friendly mode, page size, watch mode and more), or `md2pdf --init-config` to save your options in a config file.

## FAQ

**Is md2pdf free?**
Yes, you can download and use it directly from this page.

**Does it work with Obsidian?**
Yes. It reads standard `.md` files from any Obsidian vault, including callouts, wikilinks, tags, and embedded images.

**Do I need to install Chrome, Node.js, or LaTeX?**
Not for the desktop app. The Windows installer includes everything needed. Only the command-line tool needs Node.js and a Chromium-based browser.

**Does it support Bengali (বাংলা) text?**
Yes. Bengali text renders correctly in the PDF.

**Does it work on macOS or Linux?**
Currently only a Windows installer is available.

**How do I update?**
Download the latest Setup file from this page and run it. It installs over the old version.

## Report a Bug or Request a Feature

If you find a bug or have a feature request, Open an issue in the **Issues** tab of this repository. If the app feels slow, attach the file `%APPDATA%\md2pdf-notes\perf.log`.

## Author

**Asadullah Atik**: [GitHub @AsadullahAtik](https://github.com/AsadullahAtik)

© 2026 Asadullah Atik.

## License

md2pdf is released under the [MIT License](LICENSE). Copyright © 2026 Asadullah Atik.

Fonts bundled with the app (Inter, JetBrains Mono, Hind Siliguri, Caveat) are licensed under the SIL Open Font License.

---

*Keywords: Obsidian to PDF, Markdown to PDF converter, Obsidian PDF export, md to pdf Windows, convert Obsidian notes to PDF, Markdown PDF with callouts, Obsidian callout PDF, Mermaid to PDF, KaTeX PDF, Markdown editor with live preview, Bengali Markdown PDF, free Markdown to PDF desktop app.*
