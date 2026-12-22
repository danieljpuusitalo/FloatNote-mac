# FloatNote for macOS

A lightweight floating desktop notepad that stays out of your way — until you need it.

FloatNote is a minimal scratchpad designed for fast thoughts, reminders, and fragments of ideas without breaking your flow. Built with Electron as a single-file app. This is the macOS port of [FloatNote](https://github.com/danieljpuusitalo/FloatNote).

---

## Install

Download **FloatNote-1.2.0-arm64.dmg** from the [latest release](https://github.com/danieljpuusitalo/FloatNote-mac/releases/latest), open it, and drag FloatNote to your Applications folder.

> **First launch:** macOS will warn about an unidentified developer since the app isn't code-signed. Right-click the app → **Open** → click **Open** again. This is only needed once.

---

## Features

**Rich Text Editor** (v1.2)
- **Inline formatting** — Bold (`⌘B`), Italic (`⌘I`), Underline (`⌘U`), Strikethrough (`⌘⇧S`)
- **Headings** — Type `# `, `## `, `### ` for title/heading/subheading, or select text and press `⌘H`
- **Bullet lists** — Type `- ` or press `⌘L` (works on multi-line selections)
- **Numbered lists** — Type `1. ` to start; Enter auto-increments, empty Enter exits
- **Checklists** — Type `[] ` to start, or `⌘⇧L` to toggle; click checkboxes for strikethrough
- **Tab indent** — `Tab` / `⇧Tab` to indent/outdent any list item (up to 3 levels)
- **Inline code** — Wrap text in backticks: `` `code` ``
- **Smart paste** — Pastes as plain text by default; `⌘⇧V` for rich paste
- **Full undo/redo** — `⌘Z` / `⌘Y` works across all formatting operations

**Checklist Tab** (v1.1)
- Per-task priority flags (high/medium/low)
- Deadline assignment with calendar picker and overdue alerts
- Sort by date added or priority
- Clean list button to clear completed tasks

**Core**
- Floating always-on-top window with native macOS traffic light buttons
- Two categories: Professional and Personal (notes + checklist)
- Dashboard with completion stats and productivity chart (daily/cumulative)
- Stoic & existentialist quote rotation (60+ quotes)
- Onboarding with name and accent colour (purple, blue, green, pink, gold)
- Persistent storage across sessions

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌘B` | Bold |
| `⌘I` | Italic |
| `⌘U` | Underline |
| `⌘⇧S` | Strikethrough |
| `⌘H` | Heading from selection |
| `⌘L` | Toggle bullet list |
| `⌘⇧L` | Toggle checklist |
| `Tab` / `⇧Tab` | Indent / outdent list item |
| `⌘Z` | Undo |
| `⌘Y` | Redo |

| Typing shortcut | Result |
|---|---|
| `# ` | Title |
| `## ` | Heading |
| `### ` | Subheading |
| `- ` | Bullet point |
| `1. ` | Numbered list |
| `[] ` | Checklist item |
| `` `text` `` | Inline code |

---

## Build from Source

```bash
git clone https://github.com/danieljpuusitalo/FloatNote-mac.git
cd FloatNote-mac
npm install
npm start
```

Build the macOS installer (must be run on macOS):

```bash
npm run build
```

---

## Version History

### v1.2 — Rich Text Editor (macOS Port)
- Ported from Windows FloatNote with native macOS conventions
- Native traffic light window controls (close/minimize/fullscreen)
- ⌘ key shortcuts throughout (replacing Ctrl)
- Apple system fonts (SF Pro Text, SF Mono)
- macOS window lifecycle (dock reactivation, stay alive on window close)
- Apple Notes-style rich text editing with full inline formatting
- Markdown-style auto-detect shortcuts for headings, lists, checklists, and code
- Numbered lists with auto-increment and renumbering
- Checklist items with checkbox toggle inside the notes editor
- Tab indent/outdent for all list types (3 levels)
- Plain text paste by default, rich paste with ⌘⇧V
- Custom undo/redo stack for consistent ⌘Z across all operations
- Multi-line ⌘L bullet toggle

---

## Philosophy

FloatNote is intentionally simple. One HTML file. No frameworks. No dependencies beyond Electron. If it starts to feel like a full note-taking platform, something has gone wrong.

---

## License

MIT License

Author: [Daniel Uusitalo](https://danieluusitalo.com)
