---
title: Settings ও Callout গাইড
subtitle: md2pdf-এর প্রতিটা setting কী করে, আর তার Output কেমন হয়
author: Asadullah Atik
tags: guide, settings, callouts
---

## এই গাইডে কী আছে?

md2pdf-এ দুটো জিনিস আছে। একটা **Settings panel** (PDF দেখতে কেমন হবে তা ঠিক করে), আরেকটা **Manage callouts** (নিজের রঙিন বাক্স বানায়)। এই গাইডে **প্রতিটা setting** বলা আছে: *এটা করলে এটা হবে।* প্রতিটা উদাহরণে আসল **Output** দেখানো হয়েছে।

> [!tip] আগে জেনে নাও
> - Setting বদলালে **সাথে সাথে** কাজ হয়। preview নিজে বদলায়, তাই ভয় ছাড়াই try করো।
> - তোমার পছন্দ **নিজে নিজে save** হয়। app আবার খুললেও থাকে।
> - Setting **সব note-এর জন্য** কাজ করে, **Convert** আর **Write** দুই mode-এই।
> - প্রায় সব setting-এ একটা **Theme** অপশন আছে। *Theme* মানে "theme যা বলে তাই হবে"। theme-এর কথা বদলাতে চাইলে তবেই অন্য অপশন বেছে নাও।

## ১. Settings কোথায়?

app-এর ডান পাশে ছোট একটা **sliders আইকন** আছে। সেটা চাপলে settings panel খোলে। panel-এ অনেক section আছে (Theme, Layout, Header and footer…)। **কোনো section-এর নামে চাপলে সেটা খোলে বা বন্ধ হয়।**

Convert mode আর Write mode, দুই জায়গায় panel একই।

## ২. Theme (PDF-এর চেহারা)

Theme ঠিক করে রং, ফন্ট, heading-এর ধরন, code-এর রং আর আরও অনেক কিছু। একটা theme-এ চাপলেই preview বদলে যায়।

| Theme | চেহারা |
| --- | --- |
| aurora | নীল-বেগুনি আর cyan, সাদা পাতা, কালো code (default) |
| forest | সবুজ আর teal, শান্ত চেহারা, গাঢ় সবুজ code |
| midnight | গাঢ় নীল পাতা, উজ্জ্বল রং |
| paper | সাদা পাতা, কালির মতো নীল, হালকা code। print-এর জন্য ভালো |
| sunset | কমলা আর গোলাপি, ক্রিম পাতা |

![পাঁচটা theme](img/themes.png)

তালিকার নিচের লিংকগুলো:

| লিংক | কী করে |
| --- | --- |
| Edit this theme | theme editor খোলে (নিচে দেখো)। built-in theme edit করলে তোমার নিজের কপি তৈরি হয়, আসলটা নষ্ট হয় না |
| New theme from this one | এখনকার theme থেকে শুরু করে নতুন theme বানায় |
| Use a theme file… | কম্পিউটার থেকে theme ফাইল (`.theme.json`) নেয়, যেমন বন্ধুর পাঠানো theme |

### Theme editor

**Edit this theme** চাপো। প্রতিটা পরিবর্তন সাথে সাথে save হয় আর preview বদলায়।

| Field | বদলালে কী হয় |
| --- | --- |
| Name, Description | theme তালিকায় যে নাম আর বর্ণনা দেখায় |
| Colours | Main, Second, Accent, Text, Page, Panels। Page হলো কাগজের রং, Main আর Second banner ও heading-এ লাগে |
| Heading style | **Bar** (ছোট রঙিন দাগ), **Underline** (নিচে দাগ), **Plain** (সাধারণ) |
| Font | Inter, Hind Siliguri (Bangla first), Serif, System। বেশি বাংলা লিখলে Hind Siliguri নাও |
| Text size (pt) | লেখার মাপ, ৮ থেকে ১৬ |
| Line spacing | লাইনের মাঝের ফাঁক, ১.২ থেকে ২.৪ |
| Code blocks | কালো (Dark) বা হালকা (Light) code box |
| Cover page, Table of contents | এই theme-এ default-এ এগুলো থাকবে কিনা |
| Open the theme file | উন্নত পরিবর্তনের জন্য আসল theme ফাইল খোলে |

![বাঁয়ে Theme section, ডানে theme editor](img/theme-panels.png)

## ৩. Layout

![Layout section](img/set-layout.png)

| Setting | করলে কী হয় | Output |
| --- | --- | --- |
| **Table of contents**: Theme / On / Off | On দিলে সূচিপত্র পাতা যোগ হয়, Off দিলে বাদ। Theme দিলে theme যা বলে | page number সহ "Contents" তালিকা |
| Contents heading | একটা শব্দ লেখো, যেমন `Index` বা `সূচিপত্র` | সূচিপত্র পাতার নাম বদলে যায় |
| Page numbers in the contents | টিক তুলে দিলে পাতা নম্বর থাকে না | নম্বর ছাড়া তালিকা |
| **Cover page**: Theme / On / Off | On দিলে note-এর `title`, `subtitle`, `author`, `date` দিয়ে পুরো একটা cover পাতা হয় | রঙিন প্রথম পাতা |
| Cover subtitle | একটা লাইন লেখো | cover-এ title-এর নিচে আসে |
| **Page size** | A4, A3, A5, Letter, Legal | কাগজের মাপ বদলায় |
| **Landscape** | টিক দাও | পাতা শোয়ানো হয়ে যায় |

> [!note] Note-এর ভেতর থেকে নিয়ন্ত্রণ
> note-এর উপরের `---` অংশে `toc: true` বা `cover: true` লিখলেও কাজ হয়। তবে এখানকার setting **Theme** থাকলে তবেই। এখানে **On** বা **Off** জোর করে দিলে এই setting-ই জেতে।

উদাহরণ: **Cover page = On** আর **Table of contents = On** দিলে শুরুতে এই দুটো পাতা আসে:

![Output: cover page আর সূচিপত্র](img/out-cover-toc.png)

উদাহরণ: **Page size = A5** আর **Landscape** টিক দেওয়া:

![Output: A5 landscape](img/out-landscape.png)

## ৪. Header and footer

Header হলো প্রতি পাতার উপরের পট্টি, footer হলো নিচের পট্টি।

![Header and footer section](img/set-header.png)

| অপশন | কী হয় |
| --- | --- |
| Theme | theme-এর নিজের header বা footer |
| Custom | **Left**, **Center**, **Right** ঘরে নিজের লেখা লিখতে পারো |
| Off | header বা footer থাকে না |

Custom ঘরে এই **token**গুলো লিখতে পারো। md2pdf নিজে এগুলো ভরে দেয়:

| Token | কী হয়ে যায় |
| --- | --- |
| `{title}` | note-এর title |
| `{author}` | লেখকের নাম |
| `{date}` | তারিখ |
| `{page}` | এখনকার পাতা নম্বর |
| `{pages}` | মোট পাতা |

উদাহরণ: Header Left = `{title}`, Right = `{author}`; Footer Center = `Page {page} of {pages}`, Right = `{date}`:

![Output: নিজের header ও footer](img/out-header-footer.png)

উদাহরণ: Header = **Off**, Footer = **Off** (পাতার নিচ একদম পরিষ্কার):

![Output: header ও footer ছাড়া](img/out-nohf.png)

## ৫. Signature (স্বাক্ষর)

Signature হলো প্রতিটা note-এর শেষের ছোট নামের অংশ। উপরে একটা লাইন ("Prepared by"-এর মতো) আর হাতের লেখার মতো ফন্টে তোমার নাম থাকে।

![Signature section](img/set-signature.png)

| Setting | করলে কী হয় | Output |
| --- | --- | --- |
| Name at the end of each note | একবার নিজের নাম লেখো | theme-এর নমুনা নামের জায়গায় তোমার নাম আসে |
| Line above the signature | `Written by`, `Prepared by` বা যেকোনো কথা লেখো | নামের উপরে ওই লাইন আসে |
| No signature | টিক দাও | signature অংশটাই চলে যায় |
| Use a signature image… | নিজের সইয়ের PNG ছবি বেছে নাও | তোমার সইয়ের ছবি ছাপা হয়। **Remove image** চাপলে নাম ফিরে আসে |

> [!tip] প্রথমে এটা করো
> PDF-এর শেষে "Your Name" দেখালে প্রথম ঘরে নিজের নাম লিখে দাও। একবার করলেই হবে।

![Output: signature "Written by Asadullah Atik"](img/out-signature.png)

## ৬. Code blocks

![Code blocks section](img/set-code.png)

| Setting | অপশন | কী বদলায় |
| --- | --- | --- |
| Colours | Theme / Dark / Light | কালো box আর উজ্জ্বল রং, বা হালকা box। কালি বাঁচাতে Light নাও |
| Text size | Theme / Small / Normal / Large | code-এর লেখার মাপ |
| Line numbers | টিক | প্রতি লাইনের পাশে ১, ২, ৩ নম্বর |
| Wrap long lines | টিক (default) | লম্বা লাইন পরের লাইনে চলে আসে। টিক তুলে দিলে এক লাইনেই থাকে (পাতার কিনারায় কেটে যেতে পারে) |
| Bar with language name | টিক (default) | উপরের বার, যেখানে তিনটা বিন্দু আর ভাষার নাম (যেমন C++) থাকে। টিক তুললে সাধারণ box |

উদাহরণ: **Colours = Light**, **Text size = Large**, **Line numbers = on**, **Bar = off**:

![Output: হালকা code ও line number](img/out-code.png)

## ৭. Bookmarks and index

![Bookmarks and index section](img/set-bookmarks.png)

| Setting | করলে কী হয় | Output |
| --- | --- | --- |
| PDF bookmarks | টিক (default) | PDF viewer-এর পাশের panel-এ heading-গুলো আসে। পাঠক এক ক্লিকে সেখানে যেতে পারে |
| Alphabetical index at the end | টিক | শেষে একটা **Index** পাতা, A থেকে Z ক্রমে শব্দের তালিকা |
| Index heading | পাতার নাম লেখো | index পাতার নাম বদলে যায় |
| Headings | টিক | তোমার heading-গুলো index-এ আসে |
| **Bold** terms | টিক | তুমি **মোটা** করে লেখা শব্দও index-এ আসে |

উদাহরণ: **Alphabetical index = on**:

![Output: index পাতা](img/out-index.png)

## ৮. Watermark and background

![Watermark and background section](img/set-watermark.png)

| Setting | করলে কী হয় | Output |
| --- | --- | --- |
| Watermark text | `DRAFT`, `CONFIDENTIAL` বা নিজের নাম লেখো | প্রতি পাতায় লেখার পেছনে বড় ঝাপসা শব্দ |
| Use a logo as watermark… | একটা ছবি বেছে নাও | লেখার পেছনে ঝাপসা logo। **Remove logo** চাপলে মুছে যায় |
| Strength | Light / Medium / Strong | watermark কতটা গাঢ় হবে |
| Direction | Diagonal / Straight | তেরছা বা সোজা |
| Page background | Plain / Dots / Grid / Ruled lines / Colour / Image | লেখার পেছনে কাগজের নকশা বা রং |
| Background colour | Colour বাছলে দেখায় | যেকোনো রং বেছে নাও |
| Choose background image… | Image বাছলে দেখায় | তোমার ছবি পুরো পাতা জুড়ে বসে |

Watermark text `DRAFT`, Strength = Strong, Direction = Diagonal:

![Output: DRAFT watermark](img/out-watermark.png)

Page background = Grid:

![Output: grid background](img/out-bg.png)

## ৯. Pages

![Pages section](img/set-pages.png)

| Setting | করলে কী হয় | Output |
| --- | --- | --- |
| **Print-friendly** | টিক | সাদা পাতা, ধূসর রং, গাঢ় ভরাট জায়গা নেই। print-এ কালি বাঁচে। midnight-এর মতো গাঢ় theme-এও কাজ করে |
| **Start a new page before** | Nothing / Each H1 / Each H2 | প্রতিটা `#` (বা `##`) heading নতুন পাতা থেকে শুরু হয় |
| **Keep code blocks and tables in one piece** | টিক | code box বা table কখনো দুই পাতায় ভাঙে না |

> [!note] শুধু এক জায়গায় পাতা ভাঙতে
> একটা জায়গায় পাতা ভাঙতে note-এ আলাদা লাইনে `<!-- pagebreak -->` লেখো।

বাঁয়ে theme **midnight**। ডানে একই theme-এ **Print-friendly** টিক দেওয়া:

![Output: midnight বনাম print-friendly](img/out-print.png)

**Start a new page before = Each H2** (পাতা ১ ও পাতা ২):

![Output: প্রতি H2-এর আগে নতুন পাতা](img/out-pagebreak.png)

## ১০. Summary page (callout এক পাতায় জড়ো করা)

এই setting একটা ধরনের সব callout **এক পাতায় জড়ো করে**, যেমন note-এর সব **Mistake**। revision-এর জন্য দারুণ।

![Summary page section](img/set-summary.png)

| Setting | করলে কী হয় | Output |
| --- | --- | --- |
| Collect callouts on one page | টিক | জড়ো করা callout নিয়ে একটা বাড়তি পাতা |
| Callout types | `[!`-এর পরের নাম লেখো, যেমন `mistake` বা `mistake, warning`। কমা দিয়ে আলাদা করো | শুধু ওই ধরনগুলো জড়ো হয় |
| Page heading | একটা নাম লেখো | summary পাতার নাম |
| Where | At the end / At the start | পাতাটা শেষে বা শুরুতে যায় |

উদাহরণ: types = `mistake`, heading = `Mistakes to remember`, Where = At the end:

![Output: summary পাতা](img/out-digest.png)

## ১১. অনেক note থেকে একটা PDF

![One PDF from many notes section](img/set-merge.png)

**Combine all listed notes into one PDF** টিক দাও (Convert mode-এ)। তালিকার প্রতিটা note একটা **chapter** হয়ে তালিকার ক্রমে একটা PDF-এ ঢোকে।

- **Title** হলো বইয়ের নাম আর ফাইলের নামও।
- ক্রম বদলাতে তালিকায় note-এর পাশের তীর ব্যবহার করো।

## ১২. Save PDFs

![Save PDFs section](img/set-save.png)

| Setting | কী হয় |
| --- | --- |
| Next to each note | `Stack.md` থেকে `Stack.pdf` একই ফোল্ডারে হয় |
| In one folder | সব PDF এক ফোল্ডারে যায়। **Choose folder…** চেপে ফোল্ডার বেছে নাও |
| Include sub-folders when adding a folder | ফোল্ডার add করলে তার ভেতরের sub-folder-এর note-ও যোগ হয় |

## ১৩. Updates

![Updates section](img/set-updates.png)

| Setting | কী হয় |
| --- | --- |
| Check for new versions automatically | app নিজে নতুন version খোঁজে |
| Very long notes: preview only the pages around my cursor | অনেক বড় note-এ লেখা দ্রুত হয়। preview শুধু cursor-এর কাছের পাতাগুলো দেখায়, পুরো note নয় |
| Check now | এখনই update খোঁজে |
| Restart and update | update তৈরি হলে এই বোতাম আসে |

> [!note] শুধু install করা app-এ
> Update কাজ করে install করা app-এ। source থেকে চালালে করে না।

## ১৪. Callout আর "Manage callouts"

**Callout** হলো আইকন আর নাম সহ একটা রঙিন বাক্স, যেমন tip বা mistake। এভাবে লিখতে হয়:

````text
> [!tip] দরকারি টিপ
> Array আগে sort করে নাও।
````

### Built-in callout

| ধরন | নাম |
| --- | --- |
| সাধারণ | note, abstract, info, todo, tip, success, question, warning, failure, danger, bug, example, quote |
| পড়াশোনা ও code | mistake, edge-case, concept, complexity, remember, trick, important, code |

### নিজের callout বানাও

**Write** mode-এ editor-এর toolbar-এর ডানে **Manage callouts** চাপো। একটা panel খোলে। ঘরগুলো ভরো:

| Field | কী লিখবে | উদাহরণ |
| --- | --- | --- |
| Name | `[!`-এর পরে যা লিখবে। ইংরেজি অক্ষর, সংখ্যা, `-` বা `_`। সর্বোচ্চ ২৪ অক্ষর | `idea` |
| Title shown in the PDF | বাক্সের উপরের নাম | `Idea` |
| Colour | চেপে রং বেছে নাও | কমলা |
| Icon | তালিকা থেকে বেছে নাও | Light bulb |

**Add callout** চাপো। ব্যস। এখন তোমার callout **Callout ▾** menu-তে, ভাসমান bar-এর **More ▾**-তে আর `/` menu-তে পাবে।

![Manage callouts panel: বাঁয়ে নতুন callout যোগ, ডানে built-in তালিকা](img/cm-panels.png)

> [!tip] Callout বদলাতে চাইলে
> একই **নামে** আবার add করলে সেটা **update** হয় (panel-এ "Updated …" লেখা আসে)। মুছতে চাইলে **Your callouts** তালিকায় পাশের **Delete** চাপো। built-in callout মোছা যায় না।

এবার note-এ লেখো:

````text
> [!idea] Idea
> Two pointers দিয়ে সমাধান করার চেষ্টা করো।

> [!revise] Revise again
> `(l + r) / 2` এ overflow আছে কিনা দেখো।
````

PDF-এ তোমার দেওয়া রং, আইকন আর নাম আসে:

![Output: নিজের বানানো callout](img/out-callouts.png)

### Quick key (Alt+1 … Alt+9)

একই panel-এর **Quick keys** অংশে ঠিক করা যায় কোন key কোন callout বানাবে।

| Key | কী হয় |
| --- | --- |
| লেখা select করে **Alt+1** | লেখাটা Alt+1-এর জন্য বাছা callout হয়ে যায় (default: Mistake) |
| **Alt+2 … Alt+9** | একই কাজ, ওই নম্বরের জন্য বাছা callout দিয়ে |
| **Alt+0** | শেষবার যে callout ব্যবহার করেছ সেটাই আবার |

Default key: Alt+1 Mistake, Alt+2 Bug, Alt+3 Tip, Alt+4 Note, Alt+5 Example, Alt+6 Question, Alt+7 Warning, Alt+8 Important, Alt+9 Concept। key-র পাশের drop-down দিয়ে যেকোনোটা বদলানো যায়।

### Built-in তালিকা আর CSS ফাইল

নিচে নামলে **Built in** তালিকা পাবে (রং সহ সব তৈরি callout। উপরের ছবির ডান পাশে দেখো)। একদম নিচে:

**Save callout styles (CSS)…** চাপলে একটা ছোট CSS ফাইল save হয়। অন্য কিছু notes app অচেনা callout সাধারণ note হিসেবে দেখায়। ওই app-এর appearance settings-এ এই ফাইলটা CSS snippet হিসেবে চালু করলে সেখানেও একই রং ও আইকন আসবে। md2pdf-এর জন্য এটা **লাগে না**।

settings-এ ফিরতে **← Back** আর panel বন্ধ করতে **Done** চাপো।

## ১৫. রেসিপি: "আমি এটা চাই, তাই এটা করি"

| আমি চাই… | করো |
| --- | --- |
| কালি বাঁচিয়ে print করার PDF | Pages → **Print-friendly**। Code blocks → Colours **Light** |
| শেষে আমার নাম | Signature → নিজের নাম লেখো |
| প্রতি পাতায় নাম আর পাতা নম্বর | Header and footer → **Custom**। Footer Center-এ `Page {page} of {pages}` |
| অনেক note থেকে একটা বই | "One PDF from many notes" → টিক, নাম দাও, note-এর ক্রম ঠিক করো |
| নিজের ভুলগুলোর revision পাতা | Summary page → টিক, types-এ `mistake` |
| কাজ এখনও শেষ হয়নি বোঝাতে | Watermark text `DRAFT` |
| বাংলা লেখার জন্য ভালো ফন্ট | Theme editor → Font **Hind Siliguri (Bangla first)** |
| ফোনে পড়ার জন্য বড় লেখা | Theme editor → Text size ১২ থেকে ১৪ |
| প্রতি chapter নতুন পাতায় | Pages → Start a new page before **Each H1** |
| দ্রুত শেয়ারের ছোট PDF | Cover **Off**, Contents **Off**, Header and footer **Off** |
| code-এ লাইন নম্বর | Code blocks → **Line numbers** |
| নিজের idea-র জন্য আলাদা রঙের বাক্স | Manage callouts → নাম `idea` → Add callout |

## ১৬. কিছু ঠিক না দেখালে

| সমস্যা | কী দেখবে |
| --- | --- |
| Setting বদলালাম কিন্তু কিছু বদলাল না | note নিজেই সেটা ঠিক করে দিচ্ছে, অথবা তুমি **Theme** রেখেছ আর theme-এ ওই অংশ নেই। Theme-এর বদলে **On** বা **Off** দাও |
| শেষে "Your Name" দেখাচ্ছে | Signature-এ নিজের নাম লেখো |
| আমার callout সাধারণ note দেখাচ্ছে | `[!`-এর পরের নাম আর add করা নাম মিলতে হবে, যেমন `[!idea]` |
| Summary পাতা খালি | **Callout types**-এর নাম note-এর callout-এর নামের সাথে মিলতে হবে, যেমন `mistake` |
| Watermark খুব ঝাপসা | Strength → **Strong** |
| সূচিপত্র নেই | Layout → Table of contents → **On** |
| Quick key কাজ করছে না | আগে কিছু লেখা select করো, তারপর Alt+নম্বর চাপো |
| অনেক বড় note-এ preview ধীর | Updates → **Very long notes: preview only the pages around my cursor** টিক দাও |
