# md2pdf by Asadullah Atik — MarkDown note → Modern PDF

Obsidian-এর `.md` note থেকে **colorful, stylish, customizable PDF** বানানোর নিজস্ব CLI টুল।
কোড (syntax highlight), callout, math, mermaid diagram, table, task list, বাংলা লেখা, signature — সব সাপোর্ট করে।

```
md2pdf note.md                       → note.pdf
md2pdf note.md -t sunset --toc       → থিম + সূচিপত্র সহ
md2pdf note.md --signature "Atik"    → শেষে তোমার signature
```

---

## 1. Setup (একবারই)

লাগবে: **Node.js 18+** এবং **Chrome বা Edge** (Windows-এ Edge আগে থেকেই থাকে, টুল নিজে খুঁজে নেয়)।

```bash
cd md2pdf
npm install
npm link            # এরপর যেকোনো জায়গা থেকে `md2pdf` কমান্ড চলবে
```

`npm link` না চাইলে: `node bin/md2pdf.js note.md`

Chrome/Edge না পেলে: `md2pdf note.md --chrome "C:\Program Files\Google\Chrome\Application\chrome.exe"`

---

## 1.5 Desktop app (terminal ছাড়াই)

```bash
npm install        # প্রথমবার (Electron নামাতে একটু সময় লাগে)
npm run app        # app খোলে
```

- **Chrome/Edge লাগে না।** app-এর ভেতরে Electron-এর নিজের Chromium দিয়ে PDF হয়।
- `.md` ফাইল বা পুরো folder **window-তে drag & drop** করো, অথবা *Add notes / Add folder*।
- বাঁ দিকে note বাছলে মাঝখানে **হুবহু PDF-এর preview** দেখায়। ডান দিকের যেকোনো setting বদলালে, বা editor-এ note সেভ করলে preview নিজে নিজে নতুন হয়।
- Theme বাছলে app-এর রংও সেই theme-এর রঙে বদলে যায়।
- **Theme editor:** *Edit this theme* চাপলে app-এর ভেতরেই রং, heading style, font, লেখার size, code block-এর রং বদলানো যায় — preview সাথে সাথে বদলায়। Built-in theme সরাসরি বদলায় না; আগে তোমার নিজের কপি (*My themes*) তৈরি হয়, সেটাই edit হয়।
- **Dropdown menu:** ডান পাশের settings-এর প্রতিটা অংশ (Theme, Layout, Code blocks…) শিরোনামে চাপলে খোলে/বন্ধ হয়; ডানে ▾ তীর থাকে (খোলা থাকলে ▴)। শুধু Theme ডিফল্টে খোলা থাকে; কোনটা খোলা সেটা মনে রাখে।
- **একাধিক note → একটা PDF:** *One PDF from many notes* চালু করো। প্রতিটা note একটা chapter হয়, ক্রম list-এর ক্রম (▲▼ দিয়ে বদলাও)। Contents-এ chapter ও page number আসে। Preview-ও merged PDF দেখায়।
- **Summary page:** *Collect callouts on one page* চালু করলে সব `> [!mistake]` callout (আর যে type লিখবে) এক পাতায় জমা হয় — কোন heading থেকে এসেছে ও কত নম্বর পাতায় আছে সহ।
- **Write mode (app-এর ভেতরেই note লেখা):** উপরের *Write* চাপো। বাঁ পাশে editor, ডান পাশে live PDF preview। Note সাধারণ `.md` ফাইল হিসেবে তুমি যেখানে চাও সেখানে save হয় (*Save as…* দিয়ে ফাইল বেছে নাও), তাই Obsidian-এও একই ফাইল খোলা যায়।
  - **Full screen লেখা:** Write mode-এ editor পুরো window জুড়ে থাকে। পাশে PDF দেখতে চাইলে উপরের *Preview* চাপো, আবার চাপলে সরে যায়। *Settings* বোতাম দিয়ে ডান পাশের setting-ও আনা/সরানো যায়। Preview বন্ধ থাকলে app কিছু render করে না, তাই লেখা দ্রুত থাকে। পছন্দ মনে রাখে।
  - **Text select করলেই** ভাসমান bar আসে: Bold, Italic, Code, আর এক ক্লিকে *Mistake / Bug / Tip / Note*; *More ▾* থেকে বাকি সব (Question, Example, Edge Case, Concept…)। `> [!mistake]` হাতে লিখতে হয় না।
  - **`/` লিখলে** menu আসে: callout, table, code block, checkbox list, heading, divider, page break।
  - **Toolbar:** H1–H3, bold, italic, strikethrough, code, highlight, link, bullet, numbered, ☑ checkbox, quote, table, code block, divider, page break। ফাইল: Ctrl+S (save), Ctrl+Shift+S, Ctrl+O, Ctrl+N, Ctrl+P (PDF বানাও)।
  - **Shortcut (সব তালিকা দেখতে *Shortcuts* চাপো):** Ctrl+B/I/E/K, Ctrl+1/2/3 (heading), Ctrl+Shift+X (checkbox), Ctrl+Shift+L (bullet), Ctrl+Shift+O (number), Ctrl+Shift+Q (quote), Ctrl+Shift+M (code block), Ctrl+Shift+T (table), Ctrl+Shift+D (strikethrough), Ctrl+Shift+H (highlight), Alt+↑/↓ (লাইন সরানো)। বোতামের উপর mouse রাখলেও shortcut লেখা দেখায়।
  - **Callout shortcut:** text select (বা লাইনে cursor রেখে) **Alt+1 … Alt+9** চাপলে সেই callout হয়। কোন নম্বরে কোন callout সেটা *Manage callouts → Quick keys*-এ বদলানো যায় (ডিফল্ট: 1 Mistake, 2 Bug, 3 Tip, 4 Note, 5 Example, 6 Question, 7 Warning, 8 Important, 9 Concept)। **Alt+0** আগেরবার ব্যবহার করা callout আবার বসায়; toolbar-এর *↻ নাম* বোতামেও একই কাজ হয়।
  - **Select করলে যে callout গুলো সামনে আসে:** প্রথমে শেষবার ব্যবহার করা (↻ চিহ্ন), তারপর তুমি সবচেয়ে বেশি ব্যবহার করো এমন ৩টা। যত ব্যবহার করবে তত তোমার মতো সাজবে।
  - **Table:** Tab = পরের cell (cell-এর লেখা select হয়, সরাসরি লিখে বদলানো যায়), Shift+Tab = আগের cell, Enter = নিচের row। শেষ cell-এ Tab বা শেষ row-তে Enter দিলে নতুন row আসে; খালি শেষ row-তে Enter দিলে table থেকে বেরিয়ে যায়। Cursor table-এর ভেতরে থাকলে ভাসমান bar আসে: *+ Row, − Row, + Column, − Column* ও column-এর alignment (বাঁ/মাঝ/ডান)। Table সবসময় সোজা করে সাজানো থাকে (fixed-width font-এ), table ছেড়ে গেলেও নিজে সোজা হয়ে যায়।
  - **Autosave ও recovery:** লেখার ২ সেকেন্ড পর পর একটা safety copy আলাদা জায়গায় রাখা হয় (উপরে *Draft kept safe 10:42*)। app crash করলে বা বিদ্যুৎ গেলে পরেরবার খুললেই জিজ্ঞেস করে *Recover / Discard / Decide later*। Save করলে বা ইচ্ছে করে বন্ধ করলে safety copy মুছে যায়।
  - **Revert:** save করা note-এ unsaved বদল থাকলে *Revert* আসে — চাপলে শেষ save করা অবস্থায় ফেরে, আর Ctrl+Z দিলে তোমার বদলগুলো ফিরে আসে।
  - **PDF বানানো:** *Make PDF* (Ctrl+P) প্রথমবার জিজ্ঞেস করে PDF কোথায় রাখবে (Save dialog); এরপর একই জায়গায় নতুন করে লিখে দেয়। অন্য জায়গায় রাখতে *PDF as…* (Ctrl+Shift+P)। কোনো জায়গায় লেখার permission না থাকলে (বা PDF অন্য program-এ খোলা থাকলে) কারণ লিখে দেখায় এবং সাথে সাথে অন্য জায়গা বাছতে দেয়।
  - **ছবি:** screenshot copy করে লেখায় `Ctrl+V` করো, অথবা ছবির ফাইল editor-এ drag করো। ছবিটা note-এর পাশের `attachments` ফোল্ডারে জমা হয় আর লেখায় `![[image-….png]]` বসে (Obsidian-এও একই কাজ করে, PDF-এও আসে)। Note save না করা থাকলে আগে save করতে বলে। একই নামের ছবি থাকলে ওভাররাইট করে না (`pic-1.png` হয়)।
  - **Outline:** *Outline* বোতামে বাঁ পাশে heading-এর তালিকা আসে; চাপলে সেখানে যায়, cursor যে অংশে সেটা চিহ্নিত থাকে। নিচের লাইনে শব্দসংখ্যা, আনুমানিক PDF পাতা ও পড়ার সময় (text select করলে "12 of 340 words selected")।
  - **`[[` লিখলে** vault-এর (বা note-এর ফোল্ডারের) সব note-এর নাম suggest করে, `![[` লিখলে ছবির নাম। Enter দিলে `[[নাম]]` পুরো হয়ে যায়।
  - **Smart paste:** text select করে URL paste করলে সেটা link হয়ে যায় (`[text](url)`)। কোড (C++/Java/JS/Python ইত্যাদি, ৩+ লাইন) paste করলে নিজে code block হয়ে যায় (Ctrl+Z দিলে সাধারণ text হয়ে ফেরে)। সাধারণ লেখা বা list-এ কিছু বদলায় না।
  - **Find ও Replace:** `Ctrl+F` (match case, regexp, replace all সহ)। **Focus mode:** *Focus* বোতাম বা `F11` — শুধু লেখা থাকে, বাকি সব লুকায়, বর্তমান লাইন ছাড়া বাকিগুলো হালকা; `Esc` দিয়ে ফেরো।
  - **নিজের callout:** *Manage callouts* → নাম (যেমন `idea`), রং, icon দিলেই সেটা menu-তে যোগ হয় এবং PDF-এ সেই রঙে আসে। *Save Obsidian styles* দিয়ে একটা `.css` পাও — সেটা vault-এর `.obsidian/snippets/` ফোল্ডারে রেখে Settings → Appearance → CSS snippets-এ চালু করলে Obsidian-এও একই রং ও icon দেখায়।
  - সুরক্ষা: save না করে বন্ধ করতে গেলে জিজ্ঞেস করে; ফাইল অন্য program-এ (যেমন Obsidian) বদলালে নিজে reload হয়, আর তোমার unsaved লেখা থাকলে দুটো থেকে একটা বেছে নিতে দেয়।
  - Convert mode-এর তালিকার প্রতিটা note-এ *Edit* বোতাম আছে — চাপলে সেটা Write mode-এ খোলে।
- **Theme editor ও Callouts পাতা থেকে ফেরা:** উপরে বাঁ দিকে *← Back* (বা Esc) চাপলে আবার settings-এ ফেরে।
- **Theme মুছা/বদলানো:** *My themes*-এর কোনো theme-এর উপর mouse নিলে *Edit* ও *Delete* আসে (Delete দুই ধাপে — ভুলে মুছবে না)। অন্য theme যেটার উপর দাঁড়িয়ে আছে সেটা মোছা যায় না।
- **Bookmarks ও Index:** PDF-এর বাঁ পাশের panel-এ heading-এর tree (bookmarks) আসে। *Alphabetical index* চালু করলে শেষে heading ও **bold** শব্দের বর্ণানুক্রমিক সূচি আসে (বাংলা শব্দসহ), page number সহ।
- **Watermark ও background:** প্রতি পাতায় হালকা লেখা (যেমন DRAFT) বা logo; পাতার background — dots, grid, ruled lines, রং বা ছবি।
- **Print-friendly:** এক ক্লিকে সাদা পাতা, ধূসর রং, হালকা code block — printing-এ কালি বাঁচে।
- **Page break:** প্রতি H1/H2-এর আগে নতুন পাতা, code block/table না ভাঙা, আর note-এর ভেতরে `<!-- pagebreak -->` লিখলে সেখানে পাতা ভাঙে।
- **Code block:** রং (Theme / Dark / Light), লেখার size, line number, লাইন wrap, উপরের language bar — সব app-এই বদলানো যায়।
- *Convert* চাপলে সব note-এর PDF হয় (merge চালু থাকলে একটাই PDF) (note-এর পাশে, অথবা তোমার বাছা একটা folder-এ)। প্রতিটার পাশে *Open* / *Show* আছে। কোনো note-এ সমস্যা থাকলে কারণ লেখা থাকে।
- তোমার setting গুলো app নিজেই মনে রাখে।

**Windows-এ installer (.exe) বানাতে:** `npm run dist` → `dist/` folder-এ installer তৈরি হয়। (এটা আমি এখানে চালিয়ে পরীক্ষা করিনি, তোমার Windows মেশিনে প্রথমবার চালালে কোনো সমস্যা হলে আমাকে error-টা দিও।)

**App-এর নাম ও icon:** window-এর নাম *md2pdf by Asadullah Atik*, icon `desktop/assets/icon.svg` (বদলাতে চাইলে সেটা আর `build/icon.ico`, `build/icon.png` বদলাও)। Installer-এর shortcut-এও এই নাম আসে। Windows-এ `signAndEditExecutable:false` থাকায় `.exe` ফাইলের নিজের icon বসে না (Developer Mode চালু করে ওটা `true` করলে বসে), কিন্তু app খুললে window ও taskbar-এ icon দেখায়।

CLI আর desktop app **একই কোড** (`src/api.js`) ব্যবহার করে, তাই দুই জায়গায় PDF একই রকম হয়।

---

### Side panel (v1.9.0)
- **Settings** আর **Outline** এখন window-এর পাশে আইকন হয়ে থাকে। আইকনে ক্লিক করলে panel পাশ থেকে মসৃণভাবে ঢোকে, আবার ক্লিক করলে পাশে লুকিয়ে যায়।
- Convert pad-এর Settings-ও একই ভাবে চলে। কোন panel খোলা থাকবে তা মনে থাকে।
- Callout manager / Theme editor খুললে ডান panel নিজেই খোলে; Back দিলে settings-এ ফেরে। Focus mode (F11)-এ আইকন-panel লুকানো থাকে।
- Template ও Snippet সরানো হয়েছে।

### দ্রুত ও স্থির (v1.9.0)
- PDF বানানোর hidden window বারবার না বানিয়ে পুনর্ব্যবহার হয় (৪০ সেকেন্ড বসে থাকলে মুছে মেমোরি ফেরত)।
- Preview চলার সময় নতুন লেখা এলে মাঝের পুরনো request বাদ যায়, শুধু সর্বশেষটা render হয়।
- বড় note-এ preview দেরিতে (২–৩ সেকেন্ড) চলে, যাতে typing আটকায় না।
- **v1.9.6:** বড় note (শতশত পাতা) দ্রুত: একই Mermaid diagram বারবার আঁকে না, TOC-র পাতা-নম্বর মাপার প্রথম ধাপ হালকা হয় (bookmark/tag/header ছাড়া)। পাতা-নম্বর আগের মতোই নির্ভুল।
- **v1.9.5:** `equation A: $$x^2+y^3+8=1160$$` — লাইনে লেখার সাথে `$$…$$` থাকলে equation এখন একই লাইনে বসে। শুধু `$$…$$` একা লাইনে থাকলে আগের মতো মাঝখানে বড় করে বসে।
- **v1.9.4:** PDF window ও worker-এর সংখ্যা কম্পিউটারের CPU/RAM দেখে ঠিক হয় (ছোট laptop-এ ১–২টা), যাতে app নিজে ভারী না হয়। প্রতিটা preview/convert-এর সময় `%APPDATA%\md2pdf-notes\perf.log` ফাইলে লেখা হয়; ধীর লাগলে ওই ফাইলটা পাঠালে কারণ ধরা যাবে।
- **v1.9.3:** window বন্ধ করলে app পুরোপুরি বন্ধ হয় (আগে hidden PDF window-এর কারণে process থেকে যেতে পারত, তখন পরের বার app খুলত না)। Mermaid diagram বদলায়নি এমন হলে cache থেকে আসে, তাই preview প্রায় দ্বিগুণ দ্রুত। app খোলার পর একটা PDF window আগে থেকেই তৈরি থাকে।
- **Multi-thread (v1.9.1):** markdown → HTML এবং TOC-র পাতা-নম্বর পড়া আলাদা worker thread-এ হয় (সর্বোচ্চ ৩টা), তাই window জমে না। PDF বানানো ৩টা hidden window-তে একসাথে চলে; অনেক note একসাথে convert করলে ৩টা করে সমান্তরালে হয়। কোনো worker ক্র্যাশ করলে কাজটা নিজে থেকেই সাধারণ ভাবে চলে।
- Vault-এর ফাইল-তালিকা ক্যাশ হয় (বিশাল folder/ড্রাইভ রুটে ২ সেকেন্ডের বেশি খোঁজে না); TOC-ছাড়া note একবারই build হয়।

- **v1.10.1:** H1/H2/H3, To-do, List, Quote বোতাম বা shortcut চাপলে cursor আর `#`-এর আগে যায় না; লেখার জায়গাতেই থাকে (লাইনের শুরুতে থাকলে চিহ্নের ঠিক পরে যায়)।
- **v1.10.2:** বড় নোটে (৬০+ page) Write mode-এর preview এখন শুধু cursor-এর আশেপাশের ৩–৪ page দেখায় (আসল page number সহ), তাই প্রতিবার পুরো ৪৫০ page বানাতে হয় না (~৩ সেকেন্ড বনাম ~৯)। Convert/PDF সবসময় পুরো নোট। TOC থাকলে page number এক print-এই ঠিক হয়। ছবি tmp ফাইলে যায় (HTML ২৮MB→২.৪MB), mermaid diagram cache disk-এ থাকে। ৫০০০ নোটের vault-এ search ~১.৭ সেকেন্ড, UI আটকায় না।
- **v1.10.3:** Write mode-এ text select করলে ভেসে ওঠা bar-এর callout button (Mistake, Bug, Tip, Note) আগে প্রায় অদৃশ্য দেখাতো; এখন স্পষ্ট পড়া যায়।
- **v1.10.4:** Write mode-এর preview এখন ডিফল্টভাবে পুরো note দেখায় (৪৮০ page হলে ৪৮০ page-ই)। Settings → Updates-এর নিচের চেকবক্সে "Very long notes: preview only the pages around my cursor" চালু করলে আগের মতো শুধু cursor-এর আশেপাশের কয়েক page দেখাবে (দ্রুত, কিন্তু পুরো note না)।

### Installer, আইকন ও Auto-update (v1.10.0)
- `npm run dist` → `dist/` ফোল্ডারে **md2pdf-by-Asadullah-Atik-Setup-<version>.exe** তৈরি হয়। ইনস্টল করলে Desktop ও Start menu-তে তোমার আইকনসহ shortcut বসে, আর app-এর `.exe`-তেও ওই আইকন থাকে (`scripts/after-pack.js` লিখে দেয়)।
- **Auto-update** কাজ করে শুধু Setup দিয়ে ইনস্টল করা app-এ, আর এর জন্য একবার GitHub সেটআপ লাগে:
  1. GitHub-এ একটা **public** repository বানাও, নাম `md2pdf`।
  2. `package.json` খুলে `build.publish.owner`-এ `YOUR_GITHUB_USERNAME`-এর জায়গায় তোমার GitHub username বসাও।
  3. GitHub → Settings → Developer settings → Personal access tokens থেকে `repo` অনুমতিসহ একটা token বানাও। PowerShell-এ: `setx GH_TOKEN "তোমার_token"` (তারপর terminal নতুন করে খোলো)।
  4. নতুন version করতে `package.json`-এ `version` বাড়াও (যেমন 1.10.1), তারপর `npm run release`। এটা Setup ফাইল ও `latest.yml` GitHub Release-এ তুলে দেয়।
  5. ইনস্টল করা app খোলার ১৫ সেকেন্ড পরে (এবং প্রতি ৬ ঘণ্টায়) নতুন version খোঁজে, নিজে নামায়, আর Settings → **Updates**-এ "Restart and update" বোতাম দেখায়।
- GitHub সেটআপ না করলে app কিছুই করে না, Settings-এ শুধু লেখা থাকে "Updates are not set up yet"।
- Windows একটু সতর্ক করতে পারে ("Unknown publisher"), কারণ app-এ paid code-signing certificate নেই। এতে আপডেট আটকায় না।

### Vault browser (v1.10.0)
- বাঁ পাশের **ফোল্ডার আইকন** (দুই mode-এই) ক্লিক করলে panel পাশ থেকে ঢোকে। **Choose…** দিয়ে তোমার Obsidian vault (বা যেকোনো notes-এর ফোল্ডার) বেছে নাও; মনে থাকে।
- **গাছ:** ফোল্ডার খুললে ভেতরের note দেখায় (`.obsidian`, `attachments` লুকানো)।
- **Search:** নামে এবং note-এর লেখার ভেতরে খোঁজে (নাম-মিলগুলো আগে)।
- **Tags:** `tags: [a, b]` এবং লেখার ভেতরের `#tag` দুটোই পড়ে। কোনো tag-এ ক্লিক করলে শুধু সেই note-গুলো দেখায়, আর **Add all to Convert** দিয়ে সবগুলো একসাথে Convert-এ নেওয়া যায়।
- Note-এ ক্লিক করলে: Write mode-এ editor-এ খোলে; Convert mode-এ তালিকায় যোগ হয়। Outline আর Vault একই পাশে, একসাথে একটাই খোলা থাকে।

## 2. ব্যবহার

```bash
md2pdf note.md                          # note.pdf (একই ফোল্ডারে)
md2pdf note.md -o out/binary-search.pdf # নির্দিষ্ট জায়গায়
md2pdf ./notes -o ./pdf                 # ফোল্ডারের সব .md একসাথে (একটাই Chrome চালু হয়, তাই দ্রুত)
md2pdf ./vault -r -o ./pdf              # sub-folder সহ; ./pdf-এর ভেতরে একই folder কাঠামো বানায়
md2pdf note.md -t midnight              # থিম বদলাও
md2pdf note.md --toc                    # Table of Contents
md2pdf note.md --cover                  # কভার পেজ
md2pdf note.md --signature "Atik"       # নাম দিয়ে signature
md2pdf note.md --signature-image sig.png# হাতের signature-এর ছবি
md2pdf note.md --page Letter --landscape
md2pdf ./notes -r --watch               # note/theme সেভ করলেই নিজে নিজে PDF আপডেট
md2pdf --list-themes
md2pdf --version
```

**Watch mode:** যে note সেভ করবে শুধু সেটারই PDF নতুন হয় (Chrome খোলা থাকে বলে প্রায় সাথে সাথে)। folder দিলে নতুন note বানালেও ধরে নেয়।
theme ফাইল (এবং সেটার `extends` করা theme) বদলালে সব note আবার হয়। ছবি বদলালে note একবার সেভ করো।

### Contents-এ page number, আর header / footer / লেখা বদলানো

- `--toc` দিলে সূচিতে প্রতিটি heading-এর **পাতা নম্বর** (dotted লাইন সহ) আসে। নম্বর অনুমান নয়: প্রথমে PDF বানিয়ে দেখা হয় heading আসলে কোন পাতায় পড়েছে, তারপর সঠিক নম্বর বসিয়ে আবার বানানো হয় (তাই TOC থাকলে একটু বেশি সময় লাগে)। না চাইলে `--no-toc-pages`।
- **Header / footer** (বাঁ, মাঝ, ডান): নিজের লেখা দাও, `{title}` `{author}` `{date}` `{page}` `{pages}` ব্যবহার করা যায়।

```bash
md2pdf note.md --footer-left "Algorithms · {title}" --footer-right "পৃষ্ঠা {page} / {pages}"
md2pdf note.md --header-right "{title}" --no-footer
md2pdf note.md --toc --toc-title "সূচিপত্র" --cover --cover-subtitle "Revision notes" --signature-label "লিখেছেন"
```

- Desktop app-এ এগুলো ডান পাশের *Layout*, *Header and footer* আর *Signature* অংশে আছে: Header/Footer-এ **Theme / Custom / Off** বেছে নাও। *Custom* চাপলে বাক্সগুলো theme-এর বর্তমান লেখা দিয়ে ভরা থাকে, সেখান থেকে বদলাও।
- `md2pdf.config.json`-এ বা theme ফাইলে: `"footer": { "left": "{title}", "right": "{page} / {pages}" }`, `"header": {...}`, `"tocTitle"`, `"coverSubtitle"`, `"signaturePrefix"`।

### একাধিক note → একটা PDF, summary page, code block (CLI)

```bash
md2pdf ch1.md ch2.md ch3.md --merge --merge-title "DSA notes" --toc          # তিনটা note = একটা PDF, তিনটা chapter
md2pdf ./notes -r --merge -o ./pdf --digest                                   # সব Mistake callout শেষে এক পাতায়
md2pdf note.md --digest mistake,warning --digest-title "ভুল থেকে শেখা" --digest-start
md2pdf note.md --code-style light --code-size large --line-numbers --no-wrap --no-code-header
```

Config ফাইলেও এগুলো লেখা যায়: `"merge": true`, `"mergeTitle"`, `"digest": {"types": ["mistake"], "title": "…", "position": "end"}`, `"code": {"style": "light", "lineNumbers": true, "fontSize": "large"}`।

### Index, watermark, background, print-friendly, page break (CLI)

```bash
md2pdf note.md --index --toc                       # শেষে বর্ণানুক্রমিক index
md2pdf note.md --watermark "DRAFT" --watermark-opacity light
md2pdf note.md --background dots                   # none | dots | grid | lines | color | image
md2pdf note.md --print-friendly --keep-together --page-break h2
md2pdf note.md --no-bookmarks                      # bookmarks ডিফল্টে চালু
```

### ঘনঘন ব্যবহারের অপশন একবারই লিখে রাখো

```bash
md2pdf --init-config      # ./md2pdf.config.json বানায়
```

```json
{ "theme": "sunset", "toc": true, "signature": "Atik", "out": "./pdf", "recursive": true,
  "inputs": ["./notes"] }
```

এরপর শুধু `md2pdf` লিখলেই চলে। command line-এ কিছু দিলে সেটাই আগে (config-এর মান বদলে যায়)।
config-এর ভেতরের relative path config ফাইলের folder থেকে ধরা হয়। অজানা key পেলে warning দেয়।

Built-in থিম: `aurora` (default), `sunset`, `forest`, `midnight` (dark), `paper` (প্রিন্টের জন্য)।
`examples/previews/` ফোল্ডারে প্রতিটার নমুনা PDF আছে।

---

## 3. নিজের মতো করে Style / Color বদলানো

```bash
md2pdf --init-theme my          # my.theme.json তৈরি হবে (সব অপশন সহ পুরো কপি)
md2pdf --init-theme my -t sunset  # sunset থিম থেকে শুরু করতে
```

`my.theme.json` এডিট করো, তারপর: `md2pdf note.md -t my.theme.json` (বা `-t my`, ফাইলটা current folder-এ থাকলে)।
`--watch` দিয়ে চালালে theme ফাইল সেভ করার সাথে সাথে PDF আপডেট হয়, রঙ বেছে নিতে সুবিধা।

থিম ফাইলে **শুধু যেটা বদলাতে চাও সেটুকু** লিখলেই চলে, বাকিটা default থেকে আসে। অন্য থিম থেকে শুরু করতে `"extends": "sunset"` লেখো।

```json
{
  "extends": "aurora",
  "colors": { "primary": "#14b8a6", "secondary": "#a855f7" },
  "signature": { "enabled": true, "name": "Atik", "title": "CSE Student" }
}
```

### অপশনের তালিকা

| Section | Key | কী করে |
| --- | --- | --- |
| `colors` | `primary`, `secondary` | মূল gradient (title banner, table header, h2 bar, link ইত্যাদি) |
| | `accent`, `text`, `muted`, `background`, `surface`, `border`, `link`, `highlight` | অন্যান্য রঙ। **hex রঙ (`#rrggbb`) ব্যবহার করো** |
| | `inlineCodeBg`, `inlineCodeText` | `inline code`-এর রঙ |
| `headings` | `style` | h2 সাজ: `"bar"`, `"underline"`, `"plain"` |
| | `h1`..`h4`, `h1Size`..`h4Size` | heading-এর রঙ ও সাইজ |
| `code` | `background`, `text`, `headerBackground`, `headerText`, `border`, `radius` | কোড ব্লকের রঙ |
| | `syntax` | `keyword`, `string`, `number`, `comment`, `function`, `type`, `variable`, `operator`, `meta`, `attr`, `builtin` |
| | `windowDots`, `wrap`, `ligatures` | উপরের তিনটা বিন্দু, লম্বা লাইন ভাঙা, `<=` → `≤` ligature (default বন্ধ) |
| `callouts` | `<type>`: `{color, icon, label}` | যেকোনো callout type; নিচে দেখো |
| `fonts` | `body`, `heading`, `code`, `signature` | font stack |
| | `baseSize`, `lineHeight` | লেখার সাইজ (`"10.5pt"`) ও লাইন-স্পেস |
| | `extraFiles` | নিজের ফন্ট ফাইল যোগ: `[{"family":"My Font","path":"fonts/my.woff2","weight":"400"}]` |
| `page` | `size`, `landscape`, `margin` | `A4`/`A5`/`Letter`/`Legal`/`A3` |
| `titleBlock` | `enabled`, `textColor` | front-matter `title` থেকে রঙিন banner |
| `cover` | `enabled`, `title`, `subtitle`, `author`, `date`, `textColor` | কভার পেজ |
| `toc` | `enabled`, `title`, `depth` | সূচিপত্র |
| `header` / `footer` | `enabled`, `left`, `center`, `right`, `accentBar`, `line` | `{title}`, `{author}`, `{page}`, `{pages}` ব্যবহার করা যায় |
| `signature` | দেখো নিচে | |

---

## 4. Signature

```json
"signature": {
  "enabled": true,
  "name": "Atik",
  "title": "CSE Student",
  "prefix": "Prepared by",
  "image": "assets/my-signature.png",
  "date": true,
  "placement": "both",
  "align": "right",
  "footerText": "— {name}"
}
```

- `image` দিলে হাতের signature-এর ছবি বসে (PNG/SVG, transparent background সবচেয়ে ভালো); না দিলে `name` হাতের লেখার মতো ফন্টে (Caveat) বসে।
- `placement`: `"end"` (note-এর শেষে), `"footer"` (প্রতি পেজের footer-এ ছোট করে), `"both"`।
- `date`: `true` = আজকের তারিখ, `false` = কোনো তারিখ নেই, অথবা নিজের লেখা `"26 November 2026"`।
- CLI থেকে এককভাবে: `--signature "Atik"`, `--signature-image sig.png`, `--no-signature`।

---

## 5. Obsidian-এর কী কী সাপোর্ট করে

| Syntax | PDF-এ কী হয় |
| --- | --- |
| ```` ```cpp ```` কোড ব্লক | রঙিন syntax highlight + ভাষার নাম; ```` ```cpp title="x.cpp" ```` দিলে ফাইলের নামও দেখায় |
| `> [!mistake] Title` | রঙিন callout box (`+`/`-` fold চিহ্ন থাকলেও সব খোলা দেখায়), nested callout চলে |
| `$x^2$` ও `$$ ... $$` | KaTeX দিয়ে math |
| ```` ```mermaid ```` | থিমের রঙে diagram |
| `[[Note]]`, `[[Note\|alias]]` | link-এর মতো রঙিন লেখা |
| `#tag`, front-matter `tags:` | pill আকারে tag |
| `==highlight==` | হলুদ highlight |
| `![[image.png\|300]]`, `![alt\|300](a.png)` | ছবি (vault-এর যেকোনো ফোল্ডার থেকে খুঁজে নেয়) |
| `- [x] task` | সুন্দর checkbox |
| `%% comment %%` | PDF-এ আসে না |
| table, footnote, `<details>`, `<kbd>` | সাপোর্ট করে |
| front-matter | `title`, `subtitle`, `author`, `date`, `tags`, `toc: true`, `cover: true` |

### Built-in callout type
`note`, `abstract`, `info`, `todo`, `tip`, `success`, `question`, `warning`, `failure`, `danger`, `bug`, `example`, `quote`,
এবং engineering note-এর জন্য বাড়তি: **`mistake`**, **`edge-case`**, **`concept`**, **`complexity`**, **`remember`**, **`trick`**, **`important`**, **`code`**।

**নিজের নতুন type** বানাতে থিমে লেখো, তারপর note-এ `> [!my-type]` ব্যবহার করো:

```json
"callouts": {
  "interview": { "color": "#0ea5e9", "icon": "star", "label": "Interview" }
}
```

`icon` হতে পারে: `pencil info lightbulb alert clipboard check x help bug list flame quote zap target book clock pin star code ban`, অথবা যেকোনো emoji (`"💡"`)।

---

## 6. Obsidian থেকেই এক ক্লিকে চালানো (ঐচ্ছিক)

Community plugin **"Shell commands"** ইনস্টল করে একটা কমান্ড যোগ করো:

```
md2pdf "{{file_path:absolute}}"
```

তারপর Obsidian-এর command palette বা hotkey থেকে চালালে current note-এর PDF note-এর পাশেই তৈরি হবে।
(variable-এর নাম plugin-এর নিজস্ব ডকুমেন্টেশনে দেখে নিও; ভার্সন ভেদে সামান্য আলাদা হতে পারে।)

---

## 7. সমস্যা হলে

- **`EPERM … "F:\"` (note কোনো drive-এর একদম root-এ থাকলে):** v1.7.1-এ ঠিক করা হয়েছে। আগে PDF-এর folder (`F:\`) "বানাতে" গিয়ে Windows আপত্তি করত। এখন যে folder আগে থেকেই আছে তাকে আর বানানোর চেষ্টা করা হয় না।

| সমস্যা | সমাধান |
| --- | --- |
| `Could not find Chrome` | Chrome/Edge ইনস্টল করো অথবা `--chrome <path>` দাও |
| ছবি আসছে না (`image not found`) | `--vault <vault-folder>` দাও, অথবা ছবির নাম ঠিক আছে কিনা দেখো |
| mermaid-এ "Syntax error" | ওই ```` ```mermaid ```` ব্লকের কোড ঠিক করো (Obsidian-এও এটা এরর দেখায়) |
| বাংলা লেখা ভাঙা | Hind Siliguri ফন্ট বান্ডিল করা আছে; অন্য বাংলা ফন্ট চাইলে `fonts.extraFiles`-এ যোগ করে `fonts.body`-র শুরুতে তার নাম বসাও |
| signature একা শেষ পেজে চলে যাচ্ছে | `signature.size` / `imageHeight` ছোট করো, অথবা `placement: "footer"` ব্যবহার করো |

---

## ফাইল কাঠামো

```
bin/md2pdf.js      CLI (আর্গুমেন্ট, config, watch, রিপোর্ট)
src/api.js         collectInputs / convertMany / renderNote (দুই-পাস TOC) — CLI এবং desktop app একই কোড ব্যবহার করে
src/toc-pages.js   PDF-এর লিংক থেকে heading-এর আসল পাতা নম্বর বের করে
desktop/main.js    Electron main process (settings, theme, preview, convert, live watch)
desktop/electron-renderer.js   Electron-এর Chromium দিয়ে PDF (Chrome ছাড়া)
desktop/preload.js UI ↔ system-এর একমাত্র সেতু
desktop/ui/        window-এর UI (index.html, style.css, app.js)
desktop/editor/    Write mode-এর editor-এর source (CodeMirror); `npm run build:editor` দিলে desktop/ui/editor.bundle.js তৈরি হয়
desktop/assets/    app icon (icon.svg, icon.png);  build/ → Windows installer icon
src/markdown.js    Obsidian syntax (callout, wikilink, tag, math, mermaid, code)
src/theme.js       default theme, CSS তৈরি, callout/icon
src/build.js       front-matter, TOC, cover, signature, merge, summary page → HTML
src/pdf.js         Chrome দিয়ে PDF, header/footer
themes/*.json      built-in থিম
fonts/             বান্ডিল করা ফন্ট (Inter, JetBrains Mono, Hind Siliguri, Caveat — সব OFL license)
examples/          নমুনা note ও প্রিভিউ PDF
```
