---
title: Settings and Callouts Guide
subtitle: Every setting in md2pdf, what it does, and the Output you get
author: Asadullah Atik
tags: guide, settings, callouts
---

## What is this guide?

md2pdf has a **Settings panel** (it controls how the PDF looks) and a **Manage callouts** panel (it makes your own coloured boxes). This guide explains **every setting**: *if you do this, this happens.* Each example shows the real **Output**.

> [!tip] Good to know
> - Changes apply **at once**. The preview updates by itself, so you can try anything.
> - Your choices are **saved automatically** and stay the next time you open the app.
> - Settings work for **all notes** and for both **Convert** and **Write** mode.
> - Almost every setting has a **Theme** choice. *Theme* means "do what the chosen theme says". Pick another choice only when you want to override the theme.

## 1. Where are the settings?

Click the small **sliders icon** on the right edge of the window. The settings panel opens. It is split into sections (Theme, Layout, Header and footer…). **Click a section's title to open or close it.**

The panel is the same in Convert mode and in Write mode.

## 2. Theme (the look of your PDF)

A theme decides colours, fonts, heading style, code colours, and more. Click a theme and the preview changes right away.

| Theme | Look |
| --- | --- |
| aurora | Indigo and cyan, light page, dark code (default) |
| forest | Emerald and teal, calm, dark green code |
| midnight | Dark navy page, neon accents |
| paper | White page, ink blue, light code. Good for printing |
| sunset | Warm orange and pink, cream page |

![All five themes](img/themes.png)

Links below the list:

| Link | What it does |
| --- | --- |
| Edit this theme | Opens the theme editor (see below). Editing a built-in theme saves your own copy, so the original stays safe |
| New theme from this one | Makes a new theme that starts from the current one |
| Use a theme file… | Loads a theme file (`.theme.json`) from your computer, for example one a friend sent you |


### Theme editor

Click **Edit this theme**. Every change is saved as you go and the preview updates.

| Field | What happens when you change it |
| --- | --- |
| Name, Description | The name shown in the theme list |
| Colours | Main, Second, Accent, Text, Page, Panels. Page colour is the paper colour, Main and Second are used for banners and headings |
| Heading style | **Bar** (small coloured bar), **Underline**, or **Plain** |
| Font | Inter, Hind Siliguri (Bangla first), Serif, System. Choose Hind Siliguri if you write mostly Bangla |
| Text size (pt) | Body text size, from 8 to 16 |
| Line spacing | Space between lines, from 1.2 to 2.4 |
| Code blocks | Dark or Light code boxes |
| Cover page, Table of contents | Whether this theme has them by default |
| Open the theme file | Opens the raw theme file for advanced edits |

![Theme section (left) and theme editor (right)](img/theme-panels.png)

## 3. Layout

![Layout section](img/set-layout.png)

| Setting | If you do this | Output |
| --- | --- | --- |
| **Table of contents**: Theme / On / Off | On adds a contents page. Off removes it. Theme follows the theme | A "Contents" list with page numbers |
| Contents heading | Type a word, such as `Index` or `সূচিপত্র` | The contents page gets that title |
| Page numbers in the contents | Untick to hide page numbers | Contents list without numbers |
| **Cover page**: Theme / On / Off | On adds a full cover page made from your note's `title`, `subtitle`, `author`, `date` | A coloured first page |
| Cover subtitle | Type a line | It appears under the title on the cover |
| **Page size** | A4, A3, A5, Letter, Legal | The paper size changes |
| **Landscape** | Tick it | Pages turn sideways |

> [!note] Note-level control
> Inside one note you can write `toc: true` or `cover: true` in the top `---` block. This works when the setting here is **Theme**. If you force **On** or **Off** here, the setting wins.

Example: **Cover page = On** and **Table of contents = On** give these two pages first:

![Output: cover page and contents](img/out-cover-toc.png)

Example: **Page size = A5** and **Landscape** ticked:

![Output: A5 landscape](img/out-landscape.png)

## 4. Header and footer

The header is the strip at the top of every page, the footer is the strip at the bottom.

![Header and footer section](img/set-header.png)

| Choice | What happens |
| --- | --- |
| Theme | The theme's own header or footer |
| Custom | You type your own text in **Left**, **Center** and **Right** boxes |
| Off | No header or no footer |

In the Custom boxes you can use these **tokens**. md2pdf fills them in for you:

| Token | Becomes |
| --- | --- |
| `{title}` | The note's title |
| `{author}` | The author |
| `{date}` | The date |
| `{page}` | The current page number |
| `{pages}` | The total number of pages |

Example: Header Left = `{title}`, Right = `{author}`; Footer Center = `Page {page} of {pages}`, Right = `{date}`:

![Output: custom header and footer](img/out-header-footer.png)

Example: Header = **Off**, Footer = **Off** (the bottom of the page is clean):

![Output: no header or footer](img/out-nohf.png)

## 5. Signature

The signature is the small name block at the end of each note. It shows a line (like "Prepared by") and your name in a handwriting font.

![Signature section](img/set-signature.png)

| Setting | If you do this | Output |
| --- | --- | --- |
| Name at the end of each note | Type your name once | Your name replaces the theme's sample name |
| Line above the signature | Type `Written by`, `Prepared by`, or any words | That line appears above your name |
| No signature | Tick it | The signature block disappears |
| Use a signature image… | Choose a PNG of your real signature | Your signature picture is printed. **Remove image** brings the name back |

> [!tip] Do this first
> If you see "Your Name" at the end of your PDF, type your name in the first box. You only do it once.

![Output: signature "Written by Asadullah Atik"](img/out-signature.png)

## 6. Code blocks

![Code blocks section](img/set-code.png)

| Setting | Choices | What changes |
| --- | --- | --- |
| Colours | Theme / Dark / Light | Dark box with bright colours, or a light box. Use Light to save ink |
| Text size | Theme / Small / Normal / Large | The size of code text |
| Line numbers | Tick | Numbers 1, 2, 3 beside every line |
| Wrap long lines | Tick (default) | Long lines continue on the next line. Untick to keep one line (it may be cut at the page edge) |
| Bar with language name | Tick (default) | The top bar with three dots and the language (like C++). Untick for a plain box |

Example: **Colours = Light**, **Text size = Large**, **Line numbers = on**, **Bar = off**:

![Output: light code with line numbers](img/out-code.png)

## 7. Bookmarks and index

![Bookmarks and index section](img/set-bookmarks.png)

| Setting | If you do this | Output |
| --- | --- | --- |
| PDF bookmarks | Tick (default) | Your headings appear in the side panel of a PDF viewer, so readers can jump to a section |
| Alphabetical index at the end | Tick | An **Index** page at the end, listing terms in A to Z order |
| Index heading | Type the page title | The index page gets that title |
| Headings | Tick | Your headings go in the index |
| **Bold** terms | Tick | Words you wrote in **bold** also go in the index |

Example: **Alphabetical index = on**:

![Output: index page](img/out-index.png)

## 8. Watermark and background

![Watermark and background section](img/set-watermark.png)

| Setting | If you do this | Output |
| --- | --- | --- |
| Watermark text | Type `DRAFT`, `CONFIDENTIAL` or your name | A big faint word behind the text on every page |
| Use a logo as watermark… | Choose an image | A faint logo behind the text. **Remove logo** deletes it |
| Strength | Light / Medium / Strong | How dark the watermark is |
| Direction | Diagonal / Straight | Tilted or flat |
| Page background | Plain / Dots / Grid / Ruled lines / Colour / Image | Paper pattern or colour behind the text |
| Background colour | Shown when you choose Colour | Pick any colour |
| Choose background image… | Shown when you choose Image | Your picture covers the page |

Watermark text `DRAFT`, Strength = Strong, Direction = Diagonal:

![Output: DRAFT watermark](img/out-watermark.png)

Page background = Grid:

![Output: grid background](img/out-bg.png)

## 9. Pages

![Pages section](img/set-pages.png)

| Setting | If you do this | Output |
| --- | --- | --- |
| **Print-friendly** | Tick | White page, greys, no dark fills. Saves ink when you print, even for a dark theme like midnight |
| **Start a new page before** | Nothing / Each H1 / Each H2 | Every `#` (or `##`) heading starts on a fresh page |
| **Keep code blocks and tables in one piece** | Tick | A code block or a table is never split across two pages |

> [!note] One-off page break
> To break the page in one place only, write `<!-- pagebreak -->` on its own line in the note.

Left: theme **midnight**. Right: the same theme with **Print-friendly** ticked:

![Output: midnight vs print-friendly](img/out-print.png)

**Start a new page before = Each H2** (page 1 and page 2):

![Output: new page before each H2](img/out-pagebreak.png)

## 10. Summary page (collect callouts)

This setting makes **one page that gathers all callouts of a type**, for example every **Mistake** from your note. It is great for revision.

![Summary page section](img/set-summary.png)

| Setting | If you do this | Output |
| --- | --- | --- |
| Collect callouts on one page | Tick | An extra page with the collected callouts |
| Callout types | Type the names after `[!`, for example `mistake` or `mistake, warning`. Separate with commas | Only those types are collected |
| Page heading | Type a title | The summary page title |
| Where | At the end / At the start | Page goes last or first |

Example: types = `mistake`, heading = `Mistakes to remember`, Where = At the end:

![Output: summary page](img/out-digest.png)

## 11. One PDF from many notes

![One PDF from many notes section](img/set-merge.png)

Tick **Combine all listed notes into one PDF** (Convert mode). Every note in your list becomes a **chapter**, in the same order as the list, inside one PDF.

- **Title** is the book title and also the file name.
- Use the arrows on a note in the list to change the order.

## 12. Save PDFs

![Save PDFs section](img/set-save.png)

| Setting | What happens |
| --- | --- |
| Next to each note | `Stack.md` makes `Stack.pdf` in the same folder |
| In one folder | All PDFs go to one folder. Click **Choose folder…** to pick it |
| Include sub-folders when adding a folder | When you add a folder, notes inside its sub-folders are added too |

## 13. Updates

![Updates section](img/set-updates.png)

| Setting | What happens |
| --- | --- |
| Check for new versions automatically | The app looks for a new version by itself |
| Very long notes: preview only the pages around my cursor | Faster typing in a very long note. The preview shows only the pages near your cursor, not the whole note |
| Check now | Looks for an update right now |
| Restart and update | Appears when an update is ready |

> [!note] Installed app only
> Updates work in the installed app, not when you run the project from source.

## 14. Callouts and "Manage callouts"

A **callout** is a coloured box with an icon and a title, such as a tip or a mistake. You write it like this:

````text
> [!tip] Useful tip
> Sort the array first.
````

### Built-in callouts

| Group | Names |
| --- | --- |
| General | note, abstract, info, todo, tip, success, question, warning, failure, danger, bug, example, quote |
| Study and code | mistake, edge-case, concept, complexity, remember, trick, important, code |

### Make your own callout

In **Write** mode click **Manage callouts** (top right of the editor toolbar). A panel opens. Fill it in:

| Field | What to enter | Example |
| --- | --- | --- |
| Name | What you type after `[!`. Letters, numbers, `-` or `_`. Up to 24 characters | `idea` |
| Title shown in the PDF | The title on the box | `Idea` |
| Colour | Click and pick | orange |
| Icon | Choose from the list | Light bulb |

Click **Add callout**. That's it. Your callout is now in the **Callout ▾** menu, in the floating bar's **More ▾**, and in the `/` menu.

![Manage callouts panel: add form (left) and built-in list (right)](img/cm-panels.png)

> [!tip] Change a callout
> Add a callout with the **same name** again and it is **updated** (the panel says "Updated …"). To remove one, click **Delete** beside it in **Your callouts**. Built-in callouts cannot be deleted.

Now write it in a note:

````text
> [!idea] Idea
> Try solving it with two pointers.

> [!revise] Revise again
> Check overflow in `(l + r) / 2`.
````

The PDF uses your colour, icon and title:

![Output: your own callouts](img/out-callouts.png)

### Quick keys (Alt+1 … Alt+9)

In the same panel, **Quick keys** lets you choose which callout each key makes.

| Keys | What happens |
| --- | --- |
| Select text, press **Alt+1** | The text becomes the callout chosen for Alt+1 (default: Mistake) |
| **Alt+2 … Alt+9** | Same, with the callout chosen for that number |
| **Alt+0** | Repeats the callout you used last |

Default keys: Alt+1 Mistake, Alt+2 Bug, Alt+3 Tip, Alt+4 Note, Alt+5 Example, Alt+6 Question, Alt+7 Warning, Alt+8 Important, Alt+9 Concept. Change any of them with the drop-down beside the key.

### Built-in list and the CSS file

Scroll down to see the **Built in** list (every ready-made callout with its colour; see the right side of the picture above). At the very bottom:

**Save callout styles (CSS)…** saves a small CSS file. Some other notes apps show unknown callouts as a plain note. If you switch this file on as a CSS snippet in that app's appearance settings, your callouts show the same colours and icons there too. You do **not** need this for md2pdf itself.

Use **← Back** to return to the settings, or **Done** to close the panel.

## 15. Recipes: "I want this, so I do that"

| I want… | Do this |
| --- | --- |
| A printable PDF that saves ink | Pages → **Print-friendly**. Code blocks → Colours **Light** |
| My name at the end | Signature → type your name |
| My name and page numbers on every page | Header and footer → **Custom**. Footer Center `Page {page} of {pages}` |
| A book from many notes | Pages → "One PDF from many notes" → tick, write a title, order the notes |
| Revision sheet of my mistakes | Summary page → tick, types `mistake` |
| Mark my work as unfinished | Watermark text `DRAFT` |
| Bangla-friendly text | Theme editor → Font **Hind Siliguri (Bangla first)** |
| Bigger text for reading on a phone | Theme editor → Text size 12 to 14 |
| New chapter on a new page | Pages → Start a new page before **Each H1** |
| Short PDF for a quick share | Cover **Off**, Contents **Off**, Header and footer **Off** |
| Code with line numbers | Code blocks → **Line numbers** |
| Own colour box for my idea | Manage callouts → name `idea` → Add callout |

## 16. If something looks wrong

| Problem | What to check |
| --- | --- |
| I changed a setting and nothing changed | The note may set it itself, or you chose **Theme** and the theme has no such part. Choose **On** or **Off** instead of Theme |
| "Your Name" at the end | Type your name in Signature |
| My callout shows as a plain note | The name after `[!` must match the name you added, for example `[!idea]` |
| Summary page is empty | The names in **Callout types** must match the callouts in your note, for example `mistake` |
| Watermark too faint | Strength → **Strong** |
| Table of contents missing | Layout → Table of contents → **On** |
| Quick key does nothing | Select some text first, then press Alt+number |
| Preview is slow on a huge note | Updates → tick **Very long notes: preview only the pages around my cursor** |
