<div align="center">

<h1>✨ readme-writer</h1>

<p><strong>A "high-stars-project-style" README generator skill for Claude Code</strong></p>

<p>
  <a href="./README.md">中文</a>
  ·
  <a href="./README.en.md"><strong>English</strong></a>
</p>

<p>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Claude_Code-2.x-7c3aed.svg" alt="Claude Code 2.x">
  <img src="https://img.shields.io/badge/type-Skill-f59e0b.svg" alt="Type: Skill">
  <img src="https://img.shields.io/badge/platform-Linux_|_macOS-success.svg" alt="Linux/macOS">
</p>

<p>A Claude Code plugin · <code>/readme-init</code> command + <code>high-star-readme</code> skill · Bilingual · One shot</p>

</div>

---

## 🤔 Why?

Writing READMEs always hits the same wall:

- 🌫️ **Bland and identical** — Title, install, usage, License, a few lines — same as a 0-star fork
- 🔍 **No reusable template** — You want the look of ★10k+ projects but can't manually copy every layout
- 📚 **Forget every time** — Each new project means redesigning structure, picking badge colors, recalling FAQ collapse syntax
- 🌏 **Bilingual takes two passes** — Chinese done? Now do English. Structures drift apart
- ⏳ **AI writes flatly** — Ask Claude to write a README and you get "# Project Name\n## Installation"

### Before / After

<table>
<tr>
<th align="left">😩 Plain AI output</th>
<th align="left">✨ /readme-init output</th>
</tr>
<tr>
<td>

```markdown
# my-project

A useful tool.

## Installation

\`\`\`
npm install my-project
\`\`\`

## Usage

\`\`\`
my-project --help
\`\`\`

## License

MIT
```

</td>
<td>

```markdown
<div align="center">

<h1>🔧 my-project</h1>

<strong>One-sentence value prop</strong>

中文 · English

[Badge row × 4]

</div>

## 🤔 Why?
[Before/After comparison]

## ✨ Features
- 🚀 **Feature one** — one liner
- 🔒 **Feature two** — one liner
...

## 🏗️ How It Works
[ASCII architecture diagram]

## ❓ FAQ
[Collapsible × 5]
```

</td>
</tr>
</table>

---

## ✨ Features

- 🎨 **High-stars-project template** — Centered hero, badge row, emoji sections, ASCII architecture diagram, all in one
- 🌏 **Bilingual auto-generation** — `README.md` + `README.en.md` in one shot, cross-linked at the top
- 🧠 **Methodology in SKILL.md** — Not a dead template; design principles + per-section writing guidelines; AI tailors per project
- 🎯 **Trigger and go** — `/readme-init` does it all, or just say "write me a README" and Claude picks up the intent
- 📐 **Configurable structure** — 12 standard sections, picked by project type, no padding
- 📦 **Zero deps** — Pure Markdown, no scripts, no network calls

---

## 📦 Installation

### Option 1: Claude Code plugin (recommended)

```bash
git clone https://github.com/dyt27666-oss/repo_readmd_good_write_skills.git ~/readme-writer
```

Add to `~/.claude/settings.json`:

```jsonc
{
  "extraKnownMarketplaces": {
    "readme-writer-marketplace": {
      "source": {
        "source": "directory",
        "path": "/home/your-username/readme-writer"
      }
    }
  },
  "enabledPlugins": {
    "readme-writer@readme-writer-marketplace": true
  }
}
```

> ⚠️ `path` must be an absolute path

Restart Claude Code, type `/readme-init` to verify.

### Option 2: Manual install (bypass plugin system)

```bash
git clone https://github.com/dyt27666-oss/repo_readmd_good_write_skills.git /tmp/rw
mkdir -p ~/.claude/commands ~/.claude/skills/high-star-readme
cp /tmp/rw/plugins/readme-writer/commands/readme-init.md ~/.claude/commands/
cp /tmp/rw/plugins/readme-writer/skills/high-star-readme/SKILL.md ~/.claude/skills/high-star-readme/
```

---

## 🚀 Usage

### Basic: the `/readme-init` command

In any project directory, open Claude Code and type:

```
/readme-init
```

Claude scans the project, identifies its type, and generates a bilingual README in the high-stars style.

### Steer the output

```
/readme-init it's a CLI tool
/readme-init it's a React component library
/readme-init emphasize performance comparisons
```

Claude adapts (CLI emphasizes install; library shows API tables; component library inserts screenshot placeholders, etc.).

### Invoke the skill directly

Skip the slash command and just say:

```
Please use the high-star-readme skill to write a README for this project.
```

Claude loads the SKILL.md and starts working.

---

## 🏗️ How It Works

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│   User intent                                            │
│   ├─ Types /readme-init                                  │
│   └─ Or says "help me write a README"                    │
│                  │                                        │
│                  ▼                                        │
│   ┌────────────────────────────┐                         │
│   │  Claude detects intent      │                         │
│   │  ├─ slash command triggers  │                         │
│   │  └─ Keyword matches desc.   │                         │
│   └────────────┬───────────────┘                         │
│                │                                          │
│                ▼                                          │
│   ┌────────────────────────────┐                         │
│   │  Load high-star-readme     │                         │
│   │  SKILL.md (methodology)    │                         │
│   └────────────┬───────────────┘                         │
│                │                                          │
│                ▼                                          │
│   ┌────────────────────────────┐                         │
│   │  Scan project, identify     │                         │
│   │  type and pain points       │                         │
│   │  ├─ package.json / py / ... │                         │
│   │  ├─ Top-level structure     │                         │
│   │  └─ Existing README (if any)│                         │
│   └────────────┬───────────────┘                         │
│                │                                          │
│                ▼                                          │
│   ┌────────────────────────────┐                         │
│   │  Generate README.md        │                         │
│   │  ├─ Hero + badge row       │                         │
│   │  ├─ Before/After table     │                         │
│   │  ├─ Features / Install     │                         │
│   │  ├─ ASCII architecture     │                         │
│   │  └─ Collapsible FAQ        │                         │
│   └────────────┬───────────────┘                         │
│                │                                          │
│                ▼                                          │
│   ┌────────────────────────────┐                         │
│   │  Translate to README.en.md │                         │
│   │  1:1 structure, cross-link │                         │
│   └────────────────────────────┘                         │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

Core idea: **methodology over template**. SKILL.md is not a fill-in-the-blank form — it's a set of design principles, per-section writing guidelines, trigger scenarios, and common-mistake checklist. Claude tailors and trims by actual project, avoiding the trap of padding 12 sections regardless of fit.

---

## 📁 Project Structure

```
repo-readme-good-writer/
├── .claude-plugin/
│   └── marketplace.json                       # Marketplace manifest
├── plugins/readme-writer/
│   ├── .claude-plugin/
│   │   └── plugin.json                        # Plugin manifest
│   ├── commands/
│   │   └── readme-init.md                     # /readme-init command
│   └── skills/
│       └── high-star-readme/
│           └── SKILL.md                       # Core methodology (500+ lines)
├── README.md                                   # Chinese
├── README.en.md                                # You're reading this
└── LICENSE                                     # MIT
```

---

## ❓ FAQ

<details>
<summary><b><code>/readme-init</code> not available after installing?</b></summary>

Usually Claude Code needs a restart. Quit and relaunch, or run `claude --help` to verify `readme-init` shows in the commands list.

If installed via the plugin system, also check that the `path` in `extraKnownMarketplaces` is absolute and that `enabledPlugins` includes `readme-writer@readme-writer-marketplace`.
</details>

<details>
<summary><b>Generated README too long / too short?</b></summary>

SKILL.md tailors per project — libraries focus on sections 1-4-5-6, tools on 1-2-4-5, frameworks on 1-2-7-9. For shorter output, tell Claude "just Hero + Install + Usage + License". For more, request additional sections by name.
</details>

<details>
<summary><b>Works for non-GitHub repos (GitLab, Gitee)?</b></summary>

Yes. Output is platform-agnostic Markdown; only badge URLs (shields.io) and issue links reference GitHub. Find-and-replace the domain after generation.
</details>

<details>
<summary><b>English only?</b></summary>

Sure. `/readme-init only English` or tell Claude "Chinese only". Either works.
</details>

<details>
<summary><b>Will it overwrite my existing README?</b></summary>

Claude reads the existing README as reference before writing, but whether to overwrite is up to user approval. Commit your current README first (`git add README.md && git commit`) so you can diff easily afterward.
</details>

---

## 🛡️ Compatibility

| Item | Version |
|------|---------|
| Claude Code | 2.x (verified on 2.1.138) |
| Skill protocol | v1 |
| OS | Linux / macOS |
| External deps | None |

---

## 🤝 Contributing

Issues and PRs welcome!

- 🐛 [Report a bug](https://github.com/dyt27666-oss/repo_readmd_good_write_skills/issues/new)
- 💡 [Add section templates or language packs](https://github.com/dyt27666-oss/repo_readmd_good_write_skills/issues/new)
- 🌍 Translate SKILL.md to other languages

---

## 📄 License

[MIT](./LICENSE) © 2026 dyt27666-oss
