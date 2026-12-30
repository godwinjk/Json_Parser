# Advanced JSON Studio

![Build](https://github.com/godwinjk/Json_Parser/workflows/Build/badge.svg)
[![Version](https://img.shields.io/jetbrains/plugin/v/10650-json-parser.svg)](https://plugins.jetbrains.com/plugin/10650-json-parser)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/10650-json-parser.svg)](https://plugins.jetbrains.com/plugin/10650-json-parser)

> 🧭 **Your favourite editor, your choice.** Advanced JSON Studio works the same in **IntelliJ IDEs**, **VS Code** (and Cursor, Windsurf, Kiro) and **your browser**, with one licence key for all three. Switch editors and keep your tools.
>
> 🌐 **[advancedjsonstudio.com](https://advancedjsonstudio.com)** · [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/10650-advanced-json-studio) · [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=GodwinJoseph.advanced-json-studio) · [Open VSX](https://open-vsx.org/extension/GodwinJoseph/advanced-json-studio)

📖 **[Frequently Asked Questions →](FAQ.md)**

---

# Advanced JSON Studio v2027.1.1

The Intelligent JSON Workspace for IntelliJ

**JSON Parser** has evolved. We are proud to introduce **Advanced JSON Studio**—a complete engineering environment
designed to handle everything from massive API responses to broken configuration files. It’s the last JSON tool you’ll
ever need.

<kbd>Auto-Parse</kbd> <kbd>Pretty-Print</kbd> <kbd>Validator</kbd> <kbd>Local-Load</kbd> <kbd>Web-Fetch</kbd> <kbd>
Persistence</kbd> <kbd>Tabs</kbd> <kbd>Rename-Tabs</kbd> <kbd>Open-In-Editor</kbd> <kbd>Tree-View</kbd> <kbd>
Graph-View</kbd> <kbd>JSONPath</kbd> <kbd>
JMESPath</kbd> <kbd>Autocomplete</kbd>
<kbd>JWT-Decode</kbd> <kbd>JWT-Verify</kbd> <kbd>YAML</kbd> <kbd>XML</kbd> <kbd>TOML</kbd> <kbd>Properties</kbd> <kbd>
CBOR</kbd> <kbd>BSON</kbd> <kbd>Export</kbd>
<kbd>Schema-Inference</kbd> <kbd>Minifier</kbd> <kbd>Sorting</kbd> <kbd>Stats-Bar</kbd> <kbd>Diff-Checker</kbd> <kbd>
Mock-Data</kbd> <kbd>Repair</kbd> <kbd>Dart</kbd> <kbd>Kotlin</kbd> <kbd>Cloud-CodeGen</kbd> <kbd>
Tip-of-the-Day</kbd> <kbd>Schema-Validator</kbd> <kbd>CSV-Table</kbd> <kbd>Flatten</kbd> <kbd>Unflatten</kbd> <kbd>Base64-Decode</kbd> <kbd>Rich-Pretty-Print</kbd> <kbd>Code-to-JSON</kbd> <kbd>GraphQL-Formatter</kbd> <kbd>GraphQL-Introspection</kbd> <kbd>GraphQL-Query-Runner</kbd> <kbd>New-Look</kbd> <kbd>Tool-Search</kbd> <kbd>Large-Files</kbd> <kbd>NDJSON</kbd> <kbd>AI-Assistant-Tools (MCP)</kbd> <kbd>AJS-Chip</kbd> <kbd>Open-in-Web</kbd>

> ## Important Update: Advanced JSON Studio is moving to a Freemium Model
>
> Advanced JSON Studio is evolving. To ensure this tool remains a high-quality, professional-grade asset for the
> ecosystem, I am transitioning the plugin to a freemium model.
>
> For the past several years, I have been the sole developer building and maintaining this project as a gift to the
> community. However, for the plugin to reach a truly sustainable state—one that guarantees rapid bug fixes, long-term
> support, and continuous innovation—it requires a model that supports the development efforts. This shift is a
> necessary
> step to transform a passion project into a stable, professional ecosystem that you can rely on for your daily
> workflow.
>
> #### What stays Free?
> The core features you’ve always relied on remain accessible at no cost. I believe in keeping the essentials available
> to everyone:
>
> 1. Core JSON Parsing: Fast, reliable tree views and data exploration.
> 2. Basic Search & Filter: Essential tools to find what you need in large files.
>
> #### The Premium Hood
> To support the project's growth, advanced and newly added features will now require a subscription. These include:
>
> 1. Advanced Export Options: Enhanced XML and custom format conversions.
> 2. High-Performance Layouts: New, complex graph algorithms for massive datasets.
>
> #### A Generous Daily Allowance
> I want to ensure that students and casual users are never fully blocked. I have implemented a generous daily free
> usage limit for premium features. This means you can still access advanced tools every day; your access is simply
> restricted once the daily threshold is met, rather than being locked away behind a hard wall.
>
> Thank you for being part of this journey. Your support directly allows me to dedicate the time needed to keep this
> plugin bug-free, modern, and powerful. Together, we are building a more sustainable future for the developer
> community.
>
> _— Godwin_

## 🚀 What's New in v2027.1.1

- **Removed**: AI repair. Repair now always runs on your computer, and works offline
- Bug fixes

## 🚀 What's New in v2027.1.0

- **Large files use less memory**: branches you close in the tree give theirs back when it is needed, and open again on a click
- **Long lists go on**: "Show the next 10,000" replaces the end at 10,000 rows, without reading from the start
- **`ajs open orders.json --view graph`** in a terminal shows the file here. The link it uses carries a one-time code, never the file's name
- **Fixed long numbers**: JMESPath now tells ids of 17 digits and more apart, jq says so when it can't, and decimals with many digits are no longer rounded
- **Fixed conversions**: XML is always one valid document, Properties keep empty lists and objects, TOML says when it leaves out a null, and a schema fits all items of a list, not only the first
- **Fixed**: a view chosen by an AI assistant, such as a graph, now opens in the new document instead of changing the one before it
- **Fixed**: the free 7-day trial from JetBrains now unlocks every Pro feature. Before, the plugin did not recognise it
- **Settings → License** shows what Pro gives, the free trial, and the prices
- **Fixed**: with a paid licence, Settings → License lets you remove your key or enter another one, which frees the seat of the old key
- **Changed**: a reminder about Pro and reviews for free users, every three days. It replaces the daily one, and stays until you answer or close it

## 🚀 What's New in v2027.0.2

- **Smart next step**: the chip that suits your JSON is highlighted, such as a table for a list or a graph for nested data. Worked out on your computer; it learns from what you click
- **AI assistants (MCP)**: new tools to format and repair, convert (YAML, XML, CSV, TOML, properties) and turn code into JSON; `json_studio_open` can show JSON straight away as a graph, table, tree or schema
- **Changed**: AI assistant tools now share one daily free allowance instead of using each feature's own. Opening JSON, reading your tab and inspecting a file stay free; Pro has no limit
- **New app, `ajs`**: the same JSON tools in your terminal and for Claude Code, Codex and Gemini CLI, with no IDE open: advancedjsonstudio.com/cli
- **A skill for Claude Code, Codex and Gemini CLI**: one instruction file that tells them when to use the JSON tools. The plugin offers it now and then until you add it or say no; it is also in the Tools menu
- **4 seats instead of 3** in the larger plan and in Lifetime, at the same price
- **Better tips of the day**: 10 instead of 32, only the most useful tools, such as large files, AI assistants (MCP) and the API client
- **Slim messages**: small news from us shows as one slim line you can close for good, instead of a balloon; its button can open the tool it is about
- **Links that open a tool**: `jetbrains://idea/json-studio/open?tool=large-file` (through JetBrains Toolbox). A link can only open a tool; it never carries your data
- **Fixed**: the folder button opens large files in the large-file viewer instead of doing nothing
- **Fixed**: Unflatten rebuilds lists, and Flatten keeps empty objects and lists
- **Fixed**: errors when opening GraphQL or Compare from the tool list

## 🚀 What's New in v2027.0.1

**✨ A New Look (switch back any time)**
- A slim header, a rail of tool groups and **one searchable tool list** (⌘⇧T / Ctrl+Shift+T) replace the rows of menus
- **Compare, API client and Mock data** open right in the panel; their results open as a new document
- **JSON, GraphQL, Code and JWT documents** from the **+** on the tab strip
- **Next steps** after each result, and free uses left today in the status line
- A one-line notice when a free allowance runs out, instead of a pop-up
- Widen the tool window for a **tool sidebar** and input and output side by side
- **Open this tool on the web** from the globe in the header (only the page, never your data)
- **Seasonal touches**: a holiday greeting, a small symbol on the logo on big days, and a short animation; turn them or the animation off in Settings → General
- Prefer the old layout? Settings → General → untick **Use the new look**

**💸 Plans and Offers**
- New direct plans for one person: **1 seat** or **3 seats** (any mix of IntelliJ, VS Code and the web app), monthly or yearly, or **Lifetime** on 3 seats, paid once; compare them at [advancedjsonstudio.com/pricing](https://advancedjsonstudio.com/pricing/)
- Entering a key takes one seat; removing it frees the seat. Existing keys keep working
- Any current offer now shows on **Settings → License**, no pop-ups

**🏷️ AJS Chip: JSON Spotted Everywhere (free)**
- JSON in **Run/Debug consoles and Logcat** gets a small **AJS** chip and colour, even pretty-printed — click it to open
- The same chip marks JSON strings in your code
- Debugger: right-click a variable → **Open in AJS** — objects, lists and maps become JSON
- Toggle each under Settings → JSON Detection; recolour under Color Scheme → Advanced JSON Studio

**📦 Large File & NDJSON Streaming**
- Open JSON files of hundreds of MB or several GB **instantly** — nothing is loaded into memory
- A JSON document shows its own keys as a tree that fills in while the file is read, with a Pretty preview
- NDJSON and top-level arrays show a record list that grows during the scan — **click a record to open it in a new tab**
- Big HTTP/URL responses stream to disk and open in the viewer

**🔍 Smarter Diff**
- **Ignore key & array order** — compare JSON by meaning, not by order
- Load either side from a **file or URL**; both sides are editable and auto-format

**🤖 AI Assistant Tools (MCP)**
- Claude, Cursor, Junie and other AI assistants connected to the IDE (2025.2+) can now **use Advanced JSON Studio**
- They can open JSON for you, read your current tab, explore files of any size, query, diff and infer schemas

**🎁 Free Tier**
- Formatting, repair, the tree, Base64, Flatten, Properties, JWT, Save and Rich Pretty Print are **free**
- Conversions and data tools (YAML, XML, TOML, CSV, Query, Diff, Schema, Graph) have a **few free uses a day**, and so do the premium tools (Large File Streaming, Diff ignore-order and load-from-file, Cloud Code Gen, HTTP Client, GraphQL); the other tools have a generous daily allowance

---

## 🚀 What's New in v2026.1.10

**Quick Access Toolbar**

- The output toolbar now shows your **three most recently used tabs** for one-click access — no more digging through group menus for the formats you use every day
- Placed at the end of the toolbar so it never shifts the group buttons and overflows gracefully on narrow tool windows
- Starts with Pretty, Tree, and YAML; reshuffles automatically as you work

**Per-Tab Key Sorting**

- New **Sort keys** toggle in the output toolbar — sorts object keys alphabetically for the current tab only
- Each tab keeps its own sort state; nothing is persisted, so every session starts unsorted
- Replaces the global "Sort keys alphabetically" checkbox in Settings

---
## 🚀 What's New in v2026.1.9

## 🔷 GraphQL Query Variables

- New **Variables panel** in the GraphQL Introspection tab — write parameterised queries with `$variable` syntax and supply their values as JSON
- Toggle the panel on/off with the **Variables** button above the query editor — hidden by default to keep the workspace clean
- Variables are sent as a proper `variables` object in the GraphQL HTTP payload alongside the `query` field
- Variable content is persisted across IDE restarts, so your test data is always ready

---

## 🚀 What's New in v2026.1.8

## 🔑 JWT Tab

- New dedicated **JWT tab** — decode and inspect JSON Web Tokens directly inside the plugin
- View header, payload, and signature in a clean, structured layout

## 💳 Polar Direct Purchase

- Buy a Pro licence directly via **Polar** — one key for IntelliJ, VS Code, the web app and the terminal, with 4 seats or Lifetime if you like
- Access the purchase link and licence activation from the new **Licence tab** in the Settings dialog

---

## 🚀 What's New in v2026.1.7

## ℹ️ About Tab

- New **About tab** inside the plugin — view version info, licence status, and links to the marketplace, privacy policy, and support in one place

## 🔐 Secure Licence Storage

- Licence keys are now stored in the **IDE's built-in secure credential store** — no more plain-text persistence

## 📄 Licence & Privacy Policy Updated

- Licence terms updated to reflect the freemium model
- Privacy policy updated with clearer data-handling practices

---

## 🚀 What's New in v2026.1.6

## 💻 Code → JSON

- New **Code tab** converts code literals directly to JSON — paste a snippet and get clean, formatted JSON instantly
- **Python** — dicts, lists, tuples, `True`/`False`/`None`, numeric underscores (`1_000_000`), `#` line comments, assignment stripping (`data = {...}`)
- **JavaScript** — unquoted keys, single-quoted strings, `undefined → null`, trailing commas, `//` and `/* */` comments, declaration stripping (`const`, `let`, `var`)
- **TypeScript** — everything JavaScript supports, plus `interface`/`type` block stripping, type annotations, template literals, `NaN`/`Infinity` mapping
- Language selector in the toolbar — switch between Python, JavaScript, and TypeScript instantly
- Auto-parses 400 ms after you stop typing

## 🔷 GraphQL Introspection & Query Runner

- New **Introspection tab** — connect to any live GraphQL endpoint and fetch the full schema automatically
- Browse the entire schema: types, fields, arguments, enums, interfaces, and directives in a readable tree view
- **Schema tab** — view the raw SDL of the fetched schema
- **Query Runner** — write and execute GraphQL queries directly against your connected endpoint
- Results load into the Response tab with full JSON formatting

## 🔷 GraphQL Formatter

- New **GraphQL tab** formats and validates GraphQL documents using **graphql-java**
- Supports queries (with variables, aliases, fragments), mutations, subscriptions, and full SDL
- Produces canonical, consistently indented output — re-formatting is idempotent
- Invalid GraphQL shows a clear inline error message

---

## 🚀 What's New in v2026.1.5

## 🔒 Privacy Mode — Now Persistent

- Privacy Mode preference is now **saved across IDE restarts** — enable it once and it stays on
- Control it from the **Settings → Privacy & Data** tab
- Settings dialog redesigned with three tabs: **General**, **Rich Editor**, **Privacy & Data**

## 🎨 Icon Refresh

- Updated plugin and tool-window icons

## 🐛 Bug Fixes

- Various stability improvements

---

## 🚀 What's New in v2026.1.4

## 🔍 JSON Schema Validator

- New **Schema Validator** tab with a full schema authoring and validation workflow
- **List mode** — errors displayed as a clean, scrollable result list with line references
- **Annotated mode** — validation errors highlighted inline directly in the Pretty tab output
- **Save, edit, and delete** named schemas — persistent across sessions, instantly switchable via dropdown
- **Add new schema** from scratch or paste any existing JSON Schema
- Schema editor panel is collapsible to give more space to results

## 📊 CSV Table View

- New **CSV tab** converts JSON arrays into a sortable, scrollable **JTable** — no more raw text
- Intelligently handles all JSON shapes: arrays of objects, primitive arrays, arrays of arrays, and mixed types
- Nested objects and arrays inside cells are shown as compact JSON strings
- **Download button** saves the current view as a properly escaped `.csv` file (RFC-4180 compliant)
- Row and column count shown in the footer

## 🔠 Base64 Auto-Detection

- Paste any **Base64-encoded JSON** string into the input editor — the parser detects and decodes it automatically
- No separate tab or button needed; decoded JSON flows through the full pipeline like any other input
- Detected format label shows **"Detected Base64"** to confirm the decoding step
- **Base64 Encode tab** encodes the current JSON to a Base64 string for copying or sharing

## 📐 Flatten / Unflatten

- **Flatten tab** — converts nested JSON into flat dot-notation key–value pairs (e.g. `user.address.city`)
- **Unflatten tab** — rebuilds a nested JSON object from flat dot-notation keys
- Both tabs support arrays using index notation (e.g. `items.0.name`)

## 🎨 Rich Pretty Print

- The **Pretty tab** now renders live visual decorations directly in the editor gutter and inline:
- **Color swatches** — hex (`#ff6b35`), `rgb()`, and `hsl()` values show a live color square in the gutter
- **Image thumbnails** — image URLs and `data:image/` URIs show a 16px thumbnail; click it to open a full preview popup
- **Link icons** — HTTP(S) URLs get a globe icon in the gutter
- **Calendar icons** — ISO date-only strings (e.g. `"2024-01-15"`) get a calendar gutter icon
- **Clock icons** — ISO datetimes and Unix timestamps on time-related keys get a clock gutter icon
- **UUID badges** — UUID values get a `#` gutter badge
- **Inlay hints** — Unix timestamps and ISO datetimes show a human-readable date hint; large numbers, file sizes, durations, and byte counts get formatted inline hints
- All decorations are individually toggleable in **Parser Settings → Rich Editor Decorations**

---

## 🔒 Privacy Mode

- Toggle the **Privacy Mode** shield icon next to the detected format label to block all cloud calls
- A green animated border strokes clockwise around the parser as visual confirmation
- **Cloud code generation**, GraphQL requests and our own servers are blocked; repair always runs on your computer
- Your preference is **saved across restarts** — enable it once and it stays on
- Also configurable from **Settings → Privacy & Data**

## 🌐 HTTP Client Upgrades

- **PUT** and **PATCH** methods now supported with request body
- New **cURL tab** — paste a curl command and execute it safely without any shell involvement

## 🗂️ Tab Improvements

- **Close button (✕)** on every tab with hover highlight; last tab is protected from closing
- Tab rename now enforces 2–30 character limit with inline validation

---

## 🚀 What's New in Previous Versions

Stop wrestling with malformed data. Elevate your development workflow with these powerful new capabilities:

## 🧠 Intelligent Parsing & Repair

* **Live Auto-parse**: Results update instantly as you type—no "Process" button required.
* **Repair**: Automatically fix malformed JSON, on your computer.
* **Multi-Format Support**: Seamlessly handle JSON5, JSON, YAML, XML, and TOML in a single unified interface.

## 🔄 Instant Conversions

* Transform your data structures with one click:
* **To Code**: Generate 12 different languages with precision.
* **To Config:** Export to YAML, XML, TOML, or .properties.
* **To Binary**: Convert to CBOR or BSON instantly.
* **Schema Inference**: Automatically generate a JSON Schema from any structure.

## 🛠️ Professional Engineering Tools

* **JSONPath & JMESPath**: Query your data with live autocomplete support.
* **Structural Diff**: Compare two JSON documents side-by-side with smart highlighting.
* **Data Generation**: Create realistic dummy JSON for testing (customize structure, depth, and size).
* **Web Retrieval**: Fetch JSON from URLs with support for custom headers.
* **Local File Access**: Effortless loading via the new dedicated sidebar.

## 🎨 Productivity Features

* **Session Management**: Work across multiple isolated tabs; sessions are restored automatically on restart.
* **Advanced Formatting**: Custom indentation (1–8 spaces), alphabetical sorting, and one-click Minify/Uglify.
* **Visual Navigation**: Explore complex objects using the intuitive Tree View and Graph View.
* **Live Statistics**: Real-time tracking of key count, nesting depth, object/array counts, and file size.

----
Thank you for upgrading to **Advanced JSON Studio**. If you find this tool helpful, please consider leaving a review on
the JetBrains Marketplace!

## Features

<!-- Plugin description -->
**Open, repair, search, compare and convert JSON without leaving your IDE.** From one broken API response to a file of several GB.

**Try every Pro feature free for 7 days.** Formatting, validation, repair and the tree view stay free.

**What people use it for**

- **Open huge JSON files**: hundreds of MB or several GB, NDJSON too. The first rows show right away and the tree fills in as the file is read, without loading it all into memory.
- **Repair broken JSON**: missing quotes and brackets, trailing commas and comments. Repair works offline.
- **Open JSON from where you already see it**: click the small **AJS** chip in Run and Debug consoles, Logcat and your code, or choose **Open in AJS** on a variable in the debugger.
- **Give your AI assistant JSON tools**: Claude, Cursor, Junie and others connected to the IDE (MCP) can search, query, compare and repair JSON, including files too large to paste into a chat.
- **Compare by meaning**: a side-by-side diff that can ignore the order of keys and arrays.

**Everything in one tool window**

- **View**: pretty print, tree with live search, graph, CSV table, statistics, colour and date hints
- **Query**: JSONPath and JMESPath, with autocomplete
- **Convert**: JSON, JSON5, YAML, XML, TOML, Properties, CSV, CBOR, BSON and Base64; Python, JavaScript and TypeScript objects to JSON
- **Generate code**: TypeScript, Zod, JavaScript, Kotlin, Java, Python, Go, C#, Rust, Swift, Dart and Ruby
- **JSON Schema**: create one from your data, and validate against it
- **APIs**: HTTP client, cURL, GraphQL queries and schema browser
- **More**: JWT decode and verify, flatten and unflatten, minify, sort keys, mock data

**Private by design**: your JSON is read on your computer. Cloud code generation is optional and sends only field names and types; **Privacy Mode** switches it off. [What the plugin sends](https://advancedjsonstudio.com/privacy/).

**Free and Pro**

- **Free**: formatting, validation, repair, tree view, JWT and Base64, and a free daily allowance of most other tools.
- **Pro**: no daily limits, monthly or yearly. The 7-day trial starts in the plugin under **Settings → License**.

Works in IntelliJ IDEA, Android Studio, WebStorm, PyCharm, GoLand, PhpStorm, Rider and other JetBrains IDEs, version 2025.2 or newer. In English, Japanese, Korean and Chinese.

[Website and guides](https://advancedjsonstudio.com) · [Report a problem](https://github.com/godwinjk/Json_Parser/issues)

<!-- Plugin description end -->

## Features

- [x] Auto-parse on input change
- [x] Pretty print JSON
- [x] Validate JSON
- [x] Load JSON from local (dedicated sidebar button)
- [x] Retrieve JSON from web — GET/POST with custom headers
- [x] JSON data persistence (saved locally, restored on restart)
- [x] **Privacy Mode** — persistent privacy toggle; blocks cloud code generation, GraphQL requests and our own servers; animated green border indicator; preference saved across restarts
- [x] Multiple tabs with per-tab close button (last tab protected)
- [x] Rename tabs by double-clicking (2–30 character validation)
- [x] Open parser as a full editor tab (pop-out from tool window)
- [x] Tree model view with live search and JSONPath copy
- [x] Graph View with expandable dialog
- [x] JSONPath & JMESPath query with autocomplete suggestions
- [x] JWT decode — header, payload, signature verification (HMAC / RSA / ECDSA)
- [x] Convert to YAML
- [x] Convert to XML
- [x] Convert to TOML (arrays of objects use correct `[[table]]` syntax)
- [x] Convert to Properties
- [x] Convert to CBOR
- [x] Convert to BSON
- [x] Download / save converted files locally
- [x] Infer JSON Schema
- [x] Minify JSON
- [x] Custom indentation size and key sorting
- [x] Live statistics bar (keys, depth, objects, arrays, nulls, size)
- [x] Side-by-side JSON diff checker
- [x] Generate dummy/fake JSON data
- [x] JSON repair, on your computer
- [x] Cloud-based code generation powered by **Quicktype** — TypeScript, JavaScript, TypeScript + Zod, Python, Java, Kotlin, Swift, Go, C#, Rust, Ruby, Dart (blocked in Privacy Mode)
- [x] HTTP Client with GET, POST, PUT, PATCH, DELETE — plus a cURL tab (safe, shell-free curl parsing)
- [x] Tip of the day — in-app feature discovery bubble
- [x] Open JSON string from editor via intention action
- [x] Inline JSON hints in source files
- [x] Localization — UI available in Japanese, Korean, and Chinese (Simplified)
- [x] **JSON Schema Validator** — validate against saved schemas; List and Annotated result modes; save/edit/delete schemas
- [x] **CSV Table View** — JSON arrays rendered as a sortable JTable; download as .csv
- [x] **Base64 auto-detection** — paste Base64 JSON and it decodes automatically; Base64 Encode tab for the reverse
- [x] **Flatten / Unflatten** — dot-notation flat pairs ↔ nested JSON
- [x] **Rich Pretty Print** — gutter color swatches, image thumbnails, clock/calendar/UUID icons; inlay hints for timestamps, sizes, durations and large numbers
- [x] **Code → JSON** — convert Python, JavaScript, and TypeScript literals to JSON; strips `interface`/`type` declarations, handles template literals, `undefined`/`NaN`/`Infinity → null`; auto-converts as you type
- [x] **GraphQL Formatter** — format and validate GraphQL SDL, queries, mutations, subscriptions via graphql-java; auto-formats as you type
- [x] **GraphQL Introspection** — connect to a live endpoint, fetch the full schema, browse types, fields, enums, interfaces, and directives
- [x] **GraphQL Query Runner** — execute queries with variables against a connected endpoint; results flow into the full JSON tooling pipeline
- [x] **About tab** — version info, licence status, privacy policy link, and marketplace/support quick links in one place
- [x] **Secure licence storage** — licence keys stored in the IDE's built-in credential store
- [x] **New Look** — searchable tool list (⌘⇧T / Ctrl+Shift+T), tool groups rail, in-panel Compare / API client / Mock data, next steps, wide-window sidebar; Classic layout still available
- [x] **Large File & NDJSON Streaming** — GB-size JSON opens instantly; live tree, Pretty preview and record list; big HTTP responses stream to disk
- [x] **AI Assistant Tools (MCP)** — AI assistants in the IDE (2025.2+) can open, read, query, diff, search and infer schemas for your JSON
- [x] **AJS Chip** — JSON spotted in Run/Debug consoles, Logcat, code strings and the debugger; one click opens it
- [x] **Smarter Diff** — ignore key & array order; load sides from a file or URL
- [x] **Open in Web** — open the current tool in the web app (page only, never your data)
- [x] **Seat licences** — 1 seat, 4 seats or Lifetime; each install uses a seat, freed when you remove the key

## Installation

- Using IDE built-in plugin system:
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Marketplace</kbd> > <kbd>Search for "Advance Json
  Studio"</kbd> >
  <kbd>Install Plugin</kbd>

- Manually:
  Download the [latest release](https://github.com/godwinjk/Json_Parser/releases/latest) and install it manually using
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>⚙️</kbd> > <kbd>Install plugin from disk...</kbd>

[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://paypal.me/godwinj)

❤️❤️❤️❤️❤️

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/S6S0176OVQ)

## Functions example

<img src="assets/pretty.gif" width="400">
<img src="assets/input.gif" width="400">
<img src="assets/repair.gif" width="400">
<img src="assets/tree.gif" width="400">
<img src="assets/yaml.gif" width="400">
<img src="assets/query.gif" width="400">
<img src="assets/minify.gif" width="400">
<img src="assets/schema.gif" width="400">
<img src="assets/softwrap.gif" width="400">
<img src="assets/diff.gif" width="400">
<img src="assets/dummy.gif" width="400">
<img src="assets/add_tabs.gif" width="400">
<img src="assets/close_tab.gif" width="400">
<img src="assets/load_file.gif" width="400">
<img src="assets/load_url.gif" width="400">
<img src="assets/json_fn.gif" width="400">
<img src="assets/json_tabs.gif" width="400">
<img src="assets/retreive_web.gif" width="400">
<img src="assets/parse_from_anywhere.gif" width="400">
<img src="assets/load_from_file.gif" width="400">
<img src="assets/json_gen_dart.gif" width="400">
<img src="assets/kotlin_gen.gif" width="400">
<img src="assets/dart_settings.gif" width="400">
<img src="assets/kotlin_settings.gif" width="400">

## Support My Work

If you've found this project helpful or valuable, consider supporting its development!
Your contributions help me dedicate more time to improving the project, adding features, and maintaining it for the
community.
Every donation, no matter the size, makes a difference and is deeply appreciated. ❤️

## Changelog

### Version 2027.1.1

- Removed: AI repair. Repair now always runs on your computer, and works offline
- Bug fixes

### Version 2027.1.0

- Large files use less memory: branches you close in the tree give theirs back when it is needed, and open again on a click
- Long lists go on: "Show the next 10,000" replaces the end at 10,000 rows, without reading from the start
- `ajs open orders.json --view graph` in a terminal shows the file here. The link it uses carries a one-time code, never the file's name
- Fixed long numbers: JMESPath now tells ids of 17 digits and more apart, jq says so when it can't, and decimals with many digits are no longer rounded
- Fixed conversions: XML is always one valid document, Properties keep empty lists and objects, TOML says when it leaves out a null, and a schema fits all items of a list, not only the first
- Fixed: a view chosen by an AI assistant, such as a graph, now opens in the new document instead of changing the one before it

### Version 2027.0.2

- Smart next step: the chip that suits your JSON is highlighted, such as a table for a list or a graph for nested data. Worked out on your computer; it learns from what you click
- AI assistants (MCP): new tools to format and repair, convert (YAML, XML, CSV, TOML, properties) and turn code into JSON; `json_studio_open` can show JSON straight away as a graph, table, tree or schema
- Changed: AI assistant tools now share one daily free allowance instead of using each feature's own. Opening JSON, reading your tab and inspecting a file stay free; Pro has no limit
- New app: `ajs`, the same JSON tools in your terminal and for Claude Code, Codex and Gemini CLI, with no IDE open: advancedjsonstudio.com/cli
- A skill for Claude Code, Codex and Gemini CLI: one instruction file that tells them when to use the JSON tools. The plugin offers it now and then until you add it or say no; it is also in the Tools menu
- 4 seats instead of 3 in the larger plan and in Lifetime, at the same price
- Better tips of the day: 10 instead of 32, only the most useful tools, such as large files, AI assistants (MCP) and the API client
- Small news from us shows as one slim line you can close for good, instead of a balloon; its button can open the tool it is about
- Links that open a tool: `jetbrains://idea/json-studio/open?tool=large-file` (through JetBrains Toolbox). A link can only open a tool; it never carries your data
- Fixed: the folder button opens large files in the large-file viewer instead of doing nothing
- Fixed: Unflatten rebuilds lists, and Flatten keeps empty objects and lists
- Fixed: errors when opening GraphQL or Compare from the tool list

### Version 2027.0.1

- Needs IDE 2025.2 or newer; on older IDEs, version 2026.1.10 keeps working
- Ready for IntelliJ IDEA 2026.3

**A New Look (switch back any time)**

- A slim header, a rail of tool groups and one searchable tool list (⌘⇧T / Ctrl+Shift+T) replace the rows of menus
- Compare, API client and Mock data open right in the panel; their results open as a new document
- JSON, GraphQL, Code and JWT documents from the **+** on the tab strip
- Next steps after each result, and free uses left today in the status line
- A one-line notice when a free allowance runs out, instead of a pop-up; Upgrade opens Settings → License
- Widen the tool window for a tool sidebar and input and output side by side
- Open this tool on the web from the globe in the header (only the page, never your data)
- Seasonal touches: a holiday greeting, a small symbol on the logo on big days, and a short animation; turn them or the animation off in Settings → General
- Prefer the old layout? Settings → General → untick **Use the new look**

**Plans and Offers**

- New direct plans for one person: 1 seat or 3 seats (any mix of IntelliJ, VS Code and the web app), monthly or yearly, or Lifetime on 3 seats, paid once, at advancedjsonstudio.com/pricing
- Entering a key takes one seat; removing it frees the seat. Existing keys keep working
- Any current offer shows on Settings → License, from the remote config; no more offer pop-ups

**AJS Chip: JSON Spotted Everywhere (free)**

- JSON printed to Run/Debug consoles and Android Studio's Logcat gets a small **AJS** chip and a soft colour — one-line or pretty-printed across lines; click the chip to open it in Json Studio
- The same chip now marks JSON strings in your code
- Debugger: right-click a variable or watch → **Open in AJS** opens a JSON string, or turns any object, list or map into JSON
- Turn each one on or off under Settings → JSON Detection; change the colours under Editor → Color Scheme → Advanced JSON Studio

**Large File & NDJSON Streaming**

- Open JSON files of hundreds of MB or several GB instantly — nothing is loaded into memory
- A JSON document shows its own keys as a tree that fills in while the file is read, with a Pretty preview of the start
- NDJSON files and top-level arrays show a numbered record list that grows during the scan — click a record to open it in a new tab with every feature available
- Search inside large files; works from Load from File, the JSON Parser action and Load from URL
- Big HTTP/URL responses stream to disk and open in the viewer; pasted text over 5 MB is refused instead of freezing the IDE

**Smarter Diff**

- **Ignore key & array order** — compare JSON by meaning, so reordered keys or items are not reported as changes
- Load either side from a file or a URL; both sides are editable and auto-format

**AI Assistant Tools (MCP)**

- Claude Code, Claude Desktop, Cursor, Junie and other AI assistants connected to the IDE's MCP server (IDE 2025.2+) can now use Advanced JSON Studio
- Assistants can open JSON for you in the tool window, read the tab you are looking at, inspect, page through and search JSON files of any size, run jq/JSONPath/JMESPath, diff ignoring order, and infer schemas

**Removed**

- The old built-in Dart/Kotlin class generator (File → New → "Dart/Kotlin from JSON", Alt+L); use the Code tab's generator instead

**Free Tier**

- Basic conversions (Base64, Flatten, Properties, YAML, XML, JWT, Save) and Rich Pretty Print are free
- Most other tools have a generous daily allowance; the premium tools (Large File Streaming, Diff ignore-order and load-from-file, Cloud Code Gen, HTTP Client, GraphQL) have a few free uses a day

### Version 2026.1.10

**Quick Access Toolbar**

- The output toolbar now shows your **three most recently used tabs** for one-click access — no more digging through group menus for the formats you use every day
- Placed at the end of the toolbar so it never shifts the group buttons and overflows gracefully on narrow tool windows
- Starts with Pretty, Tree, and YAML; reshuffles automatically as you work

**Per-Tab Key Sorting**

- New **Sort keys** toggle in the output toolbar — sorts object keys alphabetically for the current tab only
- Each tab keeps its own sort state; nothing is persisted, so every session starts unsorted
- Replaces the global "Sort keys alphabetically" checkbox in Settings

### Version 2026.1.9

**GraphQL Query Variables**

- New **Variables panel** in the GraphQL Introspection tab — toggle on/off via the Variables button above the query editor
- Hidden by default to keep the tool window uncluttered; slides in as a split panel below the query editor when enabled
- Variables are sent as a proper `variables` JSON object in the GraphQL HTTP request body
- Variables content is persisted across IDE restarts alongside the query and endpoint URL

### Version 2026.1.8

**JWT Tab**

- New dedicated **JWT tab** for decoding and inspecting JSON Web Tokens
- Displays header, payload, and signature in a structured, readable layout

**Polar Direct Purchase**

- Pro licence now available via **Polar**, next to the JetBrains Marketplace
- Buy link and licence key activation accessible from the **Licence tab** in the Settings dialog

### Version 2026.1.7

**About Tab & Secure Storage**

- New **About tab** inside the plugin — shows version info, licence status, privacy policy link, and quick links to the marketplace and support
- **Secure storage** for licence key — keys are now stored using the IDE's built-in credential store instead of plain-text persistence
- **Licence** terms and privacy policy updated to reflect the freemium model and data-handling practices

### Version 2026.1.6

**GraphQL Introspection & Query Runner**

- New **Introspection tab** — connect to any live GraphQL endpoint and fetch the full schema automatically
- Browse the entire schema: types, fields, arguments, enums, interfaces, and directives
- **Schema tab** — view the raw SDL of the fetched schema
- **Query Runner** — write and execute GraphQL queries with variables directly against your connected endpoint
- Results load into the Pretty tab for full JSON tooling support

**Code → JSON**

- New **Code tab** converts code literals directly to JSON — paste a snippet and get clean, formatted JSON instantly
- Supports Python dicts/lists/tuples, JavaScript objects/arrays, and TypeScript exports
- Language selector in the toolbar — auto-detects language as you type

**GraphQL Formatter**

- New **GraphQL tab** formats and validates GraphQL SDL, queries, mutations, and subscriptions via graphql-java
- Canonical indented output — idempotent re-formatting guaranteed
- Invalid input shows a clear inline error message

### Version 2026.1.4

**JSON Schema Validator**

- New Schema Validator tab with a full schema authoring and validation workflow
- **List mode** — errors displayed as a scrollable list with JSON path and line references
- **Annotated mode** — validation errors highlighted inline in the Pretty tab using gutter markers and inlay annotations
- Save, edit, rename and delete named schemas — schemas are persisted across sessions and instantly switchable via dropdown
- Schema editor panel is collapsible; **Validate** button triggers on-demand validation

**CSV Table View**

- New CSV tab converts JSON arrays into a sortable, scrollable JTable — alternating row colours for readability
- Handles all JSON shapes: arrays of objects, primitive arrays, arrays of arrays, and mixed-type arrays
- Nested objects and arrays inside cells render as compact JSON strings
- **Download** button saves the current view as a properly escaped `.csv` file (RFC-4180 compliant)
- Row and column count shown in the footer

**Base64 Auto-Detection**

- Pasting a Base64-encoded JSON string into the input editor is now automatically detected and decoded — no extra step required
- Decoded JSON flows through the full parse pipeline; format label shows **"Detected Base64"**
- **Base64 Encode** tab encodes the current JSON to a Base64 string for copying or sharing

**Flatten / Unflatten**

- **Flatten tab** — converts nested JSON into flat dot-notation key–value pairs (e.g. `user.address.city`)
- **Unflatten tab** — rebuilds a nested object from flat dot-notation keys; arrays use index notation (e.g. `items.0.name`)

**Rich Pretty Print**

- The Pretty tab now shows live visual decorations in the gutter and inline:
  - **Color swatches** for hex, `rgb()`, and `hsl()` values
  - **Image thumbnails** for image URLs and `data:image/` URIs; click to open a full-size preview popup
  - **Globe icons** for HTTP(S) URLs
  - **Calendar icons** for ISO date-only strings; **Clock icons** for ISO datetimes and Unix timestamps
  - **UUID `#` badges** for UUID values
  - **Inlay hints** — human-readable dates for timestamps, formatted hints for large numbers, file sizes, and durations
- All decoration types are individually toggleable in **Parser Settings → Rich Editor Decorations** (Pro feature)

**New Tips (21–30)**

- Added 10 new tips covering Base64 decoding, Flatten/Unflatten, CSV table, Schema Validator, and Rich Pretty Print decorations

### Version 2026.1.3

**Local Mode**

- Added a **Local Mode** toggle (shield icon) in the parser toolbar, placed next to the detected format label
- When enabled, a green animated border draws clockwise around the entire parser widget to give clear visual feedback
- Local Mode blocks AI-powered JSON repair from sending data to the cloud — local heuristic repair still works fully offline
- Local Mode blocks cloud-based code generation — a clear warning is shown when the feature is attempted
- State is session-only and never persisted to disk — Local Mode is always off on restart
- Localized: all Local Mode UI strings are part of the plugin's localization system (Japanese, Korean, Chinese)

**HTTP Client**

- Added **PUT** and **PATCH** methods with request body support
- Added a **cURL** tab — paste any curl command and execute it safely without touching a shell (no command injection risk)
- cURL parser supports: `-X`, `-H`, `-d`/`--data-raw`/`--data-binary`, `-u` (Basic Auth), line continuation (`\`), single/double quote handling

**Tab Improvements**

- Added a **close button (✕)** on each tab — hover shows highlighted icon, click closes the tab
- The last tab is now protected and cannot be closed
- Tab rename dialog now validates input: names must be 2–30 characters; OK button stays disabled until the requirement is met

**Localization — Japanese, Korean, Chinese**

- The entire plugin UI is now available in Japanese, Korean, and Chinese (Simplified) in addition to English
- The language follows your IDE locale automatically — no configuration required

**Open in Editor**

- Pop the parser out of the tool window into a standalone editor tab — gives you full screen space when the tool window
  feels cramped
- The current tab's name and content are carried over automatically
- Editor tabs are fully independent — input, parse, repair, generate code, all features work the same

**Tip of the Day**

- Floating bubble overlaid on the output panel surfaces one tip per session
- 20 tips covering every major feature — cycles automatically across sessions
- Navigate tips manually with ‹ › arrows, dismiss with ✕, or check "Don't show again" to silence permanently
- Re-enable tips anytime from Parser Settings

**TOML Bug Fix**

- Fixed broken output for JSON arrays — arrays of objects now use correct `[[table]]` array-of-tables syntax instead of
  invalid inline `[{...}]` notation
- Root-level arrays are wrapped under the key `items` with an explanatory comment (TOML does not support bare root
  arrays by spec)

**Tab Rename Fix**

- Double-click to rename a tab now works correctly on IntelliJ 2025.1 and 2026
- Fixed by attaching the listener directly to each tab label rather than the container (which stopped receiving events
  in 2025.1)

### Version 2026.1.2

**JWT Support**

- Paste any JWT token — header and payload are automatically decoded and displayed as formatted JSON
- Signature verification for HMAC (HS256/384/512), RSA (RS256/384/512) and ECDSA (ES256/384/512)
- Enter your HMAC secret or PEM public key directly in the panel; result shown with colour-coded status

**CBOR & BSON**

- Two new output tabs — convert any JSON to CBOR or BSON binary and inspect the hex dump
- Byte size shown in the header comment

**Graph View**

- Interactive node-graph visualisation of JSON structure
- Expand into a full-screen dialog for large datasets

**Code Generation (Powered by Quicktype)**

- Cloud-based code generation using the acclaimed **Quicktype** engine
- Supports 12 languages: **TypeScript, JavaScript, TypeScript + Zod, Python, Java, Kotlin, Swift, Go, C#, Rust, Ruby,
  Dart**
- Language selector, custom type name, and advanced settings panel
- Generated file is written directly into the chosen project directory

**Open JSON from Editor**

- Intention action detects JSON strings embedded in code (single-line or triple-quoted)
- Click the lightbulb or use Alt+Enter → "Open in JSON Parser"
- Inline inlay hint appears on lines containing JSON strings

### Version 2026.1.1

A massive update packed with new tools for power users.

**Query**

- JSONPath and JMESPath query engine built right into the parser
- Live autocomplete — suggestions come from your actual JSON keys as you type
- Inline help popup with syntax reference and examples for both query languages

**Views**

- YAML tab — convert any JSON to YAML instantly with syntax highlighting
- Schema tab — infer a JSON Schema from your JSON structure automatically
- Minify tab — collapse JSON to a single line
- Statistics bar — key count, nesting depth, object/array counts, and file size at a glance

**HTTP Client**

- Full HTTP client dialog replacing the basic URL input
- Supports GET/POST with custom headers table and request body
- Response loads into a new tab automatically

**JSON Diff**

- Side-by-side editable diff viewer using IntelliJ's native diff engine
- Inline line-level highlighting — same as git merge view
- Auto-formats pasted JSON on the right side

**Dummy JSON Generator**

- Generate realistic fake JSON for testing — no external library required
- Choose Object or Array, set property count (1–100), nesting depth (1–10), and array size

**Tab Persistence**

- Sessions saved and restored across IDE restarts (up to 10 tabs)
- Tab content auto-saved on every parse

**Tree Search**

- Search bar above the tree view — filters and highlights matching nodes
- Shows JSONPath of the selected node in a label below the tree

**Onboarding Tutorial**

- Interactive tutorial with GIFs for every feature
- Auto-shows on first install, accessible anytime from the sidebar

**Quality of Life**

- Auto-parse — results update as you type, no need to press Parse
- Load from file or URL opens a new tab automatically
- Custom indentation size (1–8 spaces) and alphabetical key sorting
- Sort keys now correctly sorts nested objects recursively
- Settings moved to sidebar for quick access
- Dart freezed code generation fixed — correct `_$ClassName` mixin and `fromJson` generation
- `JsonPersistence` boolean setters fixed — settings now persist correctly across restarts
- File chooser opens at project root instead of home directory
- Toolbar creation warning resolved by setting `targetComponent`

### Version 1.9.4

1. Adding repair using AI(You can disable it in settings)

### Version 1.9.3

1. Improved dart code generation

### Version 1.9.2

1. Bug fixes
2. Added the code generation button on main parser

### Version 1.9.1

1. Improvements

### Version 1.9.0

1. Official Farewell to Java
2. New Repair function added for malformed JSON

### Version 1.8.5

Support for version 253

### Version 1.8.3

1. Bug Fixes
2. Code generation for dart issues fixed

### Version 1.8.2

1. Automation added

### Version 1.8.1

1. Added open menu for Json files in "Open In" menu
2. Changed generate menu item to last
3. Minor bug fixes`

### Version 1.8.0 🎉

You wll love this.

Json parser now support code generation. Yes you heard it right. Json Parser now support
code generation from Kotlin and Dart.

### Version 1.7.4

Added a bunch of features to JSON parser. Now you can retrieve JSON from web and also you can load from your local
system.

1. Retrieve from Web. You can add header too in the next line separated with colon symbol. Each header key value pair
   should be in the next line.
2. Load from your local system

### Version 1.7.3

1. Compatibility issue resolved

### Version 1.7.2

1. Unquoted fields and single quoted fields now supported
2. YAML comments and normal comments will not throw error anymore
3. Deprecation fixes
4. Runtime error fixed

### Version 1.7.1

1. Tree view bug fixes

### Version 1.7

1. Significant Change in tree view.
2. Major bug fixes

### Version 1.6.1

1. Updated for new latest version support

### Version 1.5

1. Now you can directly open JsonParser window from logcat or console window. No need to copy and paste from multiple
   window.
2. Tree structure updated with child number and object number for arrays.
3. Copy to clipboard added.

### Version 1.4

1. Multiple tabs added
2. Rate/ donate tab issue fixed
3. Menu item added under Edit menu (ctrl shift alt J)

### Version 1.3

1. Bug fixes

### Version 1.2

Added 3 options

- Pretty print
- Raw
- Tree

### Version 1.2.1

1. Error message if not a valid json
2. Bug fixes

### Version 1.1

Support for all platforms.

### Version 1.0

Parse VALID JSON string only.

[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://paypal.me/godwinj)

❤️❤️❤️❤️❤️

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/S6S0176OVQ)

## Features

- [x] Dart code generation
- [x] Kotlin code generation
- [x] Retrieve Json from web
- [x] Load Json from local
- [x] Pretty print Json
- [x] Validate Json
- [x] Single click formatting from logcat or console window
- [x] Open Json Files in tool window
- [x] Tree model view, so user can easily hide or expand particular object

## Installation

- Using IDE built-in plugin system:
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Marketplace</kbd> > <kbd>Search for "Json Parser"</kbd> >
  <kbd>Install Plugin</kbd>

- Manually:
  Download the [latest release](https://github.com/godwinjk/Json_Parser/releases/latest) and install it manually using
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>⚙️</kbd> > <kbd>Install plugin from disk...</kbd>

[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://paypal.me/godwinj)

❤️❤️❤️❤️❤️

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/S6S0176OVQ)

## Functions example

<img src="assets/json_fn.gif" width="400">
<img src="assets/json_tabs.gif" width="400">
<img src="assets/retreive_web.gif" width="400">
<img src="assets/parse_from_anywhere.gif" width="400">
<img src="assets/load_from_file.gif" width="400">
<img src="assets/json_gen_dart.gif" width="400">
<img src="assets/kotlin_gen.gif" width="400">
<img src="assets/dart_settings.gif" width="400">
<img src="assets/kotlin_settings.gif" width="400">

## Support My Work

If you’ve found this project helpful or valuable, consider supporting its development!
Your contributions help me dedicate more time to improving the project, adding features, and maintaining it for the
community.
Every donation, no matter the size, makes a difference and is deeply appreciated. ❤️


[![](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://paypal.me/godwinj)

❤️❤️❤️❤️❤️

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/S6S0176OVQ)
