<div align="center">

<h1>✨ Readme-writer</h1>

<p><strong>给 Claude Code 加一个"高 stars 项目风格" README 生成技能</strong></p>

<p>
  <a href="./README.md"><strong>中文</strong></a>
  ·
  <a href="./README.en.md">English</a>
</p>

<p>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Claude_Code-2.x-7c3aed.svg" alt="Claude Code 2.x">
  <img src="https://img.shields.io/badge/type-Skill-f59e0b.svg" alt="Type: Skill">
  <img src="https://img.shields.io/badge/platform-Linux_|_macOS-success.svg" alt="Linux/macOS">
</p>

<p>一个 Claude Code 插件 · <code>/readme-init</code> 命令 + <code>high-star-readme</code> skill · 中英双语 · 一次生成</p>

</div>

---

## 🤔 为什么需要它？

写 README 总卡在同一个困境：

- 🌫️ **千篇一律**：标题、安装、用法、License，几行带过——和 GitHub 上 ★0 的 fork 一个样
- 🔍 **找不到样板**：想模仿 ★10k+ 项目的视觉，但每个都不一样，挨个抄太累
- 📚 **写一次忘一次**：每个新项目都要重新想结构，从徽章颜色到 FAQ 折叠语法
- 🌏 **双语版本要重写两遍**：中文版搞完还要翻英文，结构容易错位
- ⏳ **AI 写出来还是流水账**：让 Claude 写 README，它给你"# Project Name\n## Installation" 那种

### 效果对比

<table>
<tr>
<th align="left">😩 普通 AI 生成</th>
<th align="left">✨ /readme-init 生成</th>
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

<strong>一句话价值主张</strong>

中文 · English

[徽章带 × 4]

</div>

## 🤔 为什么需要它？
[Before/After 对比表]

## ✨ 特性
- 🚀 **特性一** — 一句话
- 🔒 **特性二** — 一句话
...

## 🏗️ 工作原理
[ASCII 架构图]

## ❓ FAQ
[折叠式 5 条]
```

</td>
</tr>
</table>

---

## ✨ 特性

- 🎨 **高 stars 项目模板** — 标题居中、徽章带、emoji 章节、ASCII 架构图，一应俱全
- 🌏 **中英双语自动生成** — 一次性输出 `README.md` 与 `README.en.md`，顶部互链
- 🧠 **方法论写进 SKILL.md** — 不是死模板，是设计原则 + 各章节写作要领，AI 按情况裁剪
- 🎯 **触发即用** — `/readme-init` 一条命令搞定，或者让 Claude 自动识别"写 README"意图
- 📐 **结构可配置** — 12 节标准结构，按项目类型挑用，不堆砌
- 📦 **零依赖** — 纯 Markdown 文件，无脚本无网络请求

---

## 📦 安装

### 方式一：Claude Code 插件（推荐）

```bash
git clone https://github.com/dyt27666-oss/repo_readmd_good_write_skills.git ~/readme-writer
```

在 `~/.claude/settings.json` 里加：

```jsonc
{
  "extraKnownMarketplaces": {
    "readme-writer-marketplace": {
      "source": {
        "source": "directory",
        "path": "/home/你的用户名/readme-writer"
      }
    }
  },
  "enabledPlugins": {
    "readme-writer@readme-writer-marketplace": true
  }
}
```

> ⚠️ `path` 必须是绝对路径

重启 Claude Code，输入 `/readme-init` 验证。

### 方式二：手动安装（不走插件机制）

```bash
git clone https://github.com/dyt27666-oss/repo_readmd_good_write_skills.git /tmp/rw
mkdir -p ~/.claude/commands ~/.claude/skills/high-star-readme
cp /tmp/rw/plugins/readme-writer/commands/readme-init.md ~/.claude/commands/
cp /tmp/rw/plugins/readme-writer/skills/high-star-readme/SKILL.md ~/.claude/skills/high-star-readme/
```

---

## 🚀 使用

### 基础：`/readme-init` 命令

在任意项目目录下打开 Claude Code，输入：

```
/readme-init
```

Claude 会自动浏览项目结构、识别类型，按"高 stars 风格"生成中英双语 README。

### 进阶：指定项目类型

```
/readme-init 这是一个 CLI 工具
/readme-init 这是一个 React 组件库
/readme-init 重点突出性能对比
```

Claude 会按你给的方向调整风格（CLI 类强调安装、库类强调 API 表、组件库放截图等）。

### 直接 invoke skill

不想用 slash command，也可以直接让 Claude：

```
请用 high-star-readme skill 给当前项目写一份 README
```

Claude 会调用 Skill 工具加载 SKILL.md 然后开始工作。

---

## 🏗️ 工作原理

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│   用户意图                                                │
│   ├─ 输入 /readme-init                                   │
│   └─ 或者说"帮我写 README"                                │
│                  │                                        │
│                  ▼                                        │
│   ┌────────────────────────────┐                         │
│   │  Claude 识别意图            │                         │
│   │  ├─ slash command 直接触发  │                         │
│   │  └─ 关键词匹配 description  │                         │
│   └────────────┬───────────────┘                         │
│                │                                          │
│                ▼                                          │
│   ┌────────────────────────────┐                         │
│   │  载入 high-star-readme      │                         │
│   │  SKILL.md（方法论）         │                         │
│   └────────────┬───────────────┘                         │
│                │                                          │
│                ▼                                          │
│   ┌────────────────────────────┐                         │
│   │  浏览项目，识别类型与痛点    │                         │
│   │  ├─ package.json / py 等    │                         │
│   │  ├─ 顶层目录结构             │                         │
│   │  └─ 现有 README（如有）     │                         │
│   └────────────┬───────────────┘                         │
│                │                                          │
│                ▼                                          │
│   ┌────────────────────────────┐                         │
│   │  按结构生成 README.md       │                         │
│   │  ├─ Hero + 徽章带           │                         │
│   │  ├─ Before/After 对比       │                         │
│   │  ├─ 特性 / 安装 / 用法       │                         │
│   │  ├─ ASCII 架构图             │                         │
│   │  └─ FAQ 折叠                 │                         │
│   └────────────┬───────────────┘                         │
│                │                                          │
│                ▼                                          │
│   ┌────────────────────────────┐                         │
│   │  翻译生成 README.en.md      │                         │
│   │  结构 1:1 对应，顶部互链     │                         │
│   └────────────────────────────┘                         │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

核心思路：**方法论 > 模板**。SKILL.md 不是死模板，而是设计原则 + 各章节写作要领 + 触发场景 + 常见错误清单。Claude 根据项目实际情况裁剪与填充，避免凑齐 12 节硬撑。

---

## 📁 文件结构

```
repo-readme-good-writer/
├── .claude-plugin/
│   └── marketplace.json                       # Marketplace 清单
├── plugins/readme-writer/
│   ├── .claude-plugin/
│   │   └── plugin.json                        # 插件清单
│   ├── commands/
│   │   └── readme-init.md                     # /readme-init 命令
│   └── skills/
│       └── high-star-readme/
│           └── SKILL.md                       # 核心方法论（500+ 行）
├── README.md                                   # 中文（你正在看的这份）
├── README.en.md                                # English
└── LICENSE                                     # MIT
```

---

## ❓ FAQ

<details>
<summary><b><code>/readme-init</code> 装完不可用？</b></summary>

通常是 Claude Code 没有重启。退出再进入，或运行 `claude --help` 看 commands 列表里是否有 `readme-init`。

如果插件机制装的，再检查 settings.json 的 `extraKnownMarketplaces` 里 `path` 是不是绝对路径、`enabledPlugins` 是否包含 `readme-writer@readme-writer-marketplace`。
</details>

<details>
<summary><b>生成的 README 太长/太短？</b></summary>

SKILL.md 设计的就是按项目实际情况裁剪——库重点 1-4-5-6 节，工具重点 1-2-4-5 节，框架重点 1-2-7-9 节。如果你想更精简，告诉 Claude "只要 Hero + 安装 + 用法 + License" 即可；想更详细就指定额外章节。
</details>

<details>
<summary><b>能用在非 GitHub 仓库吗（GitLab、Gitee）？</b></summary>

可以。生成出来的 Markdown 是平台无关的，唯一可能要改的是 badge 链接（shields.io）和 issue 链接。生成完后用编辑器搜索替换 GitHub 域名即可。
</details>

<details>
<summary><b>只想要英文版可以吗？</b></summary>

可以。`/readme-init only English` 或直接告诉 Claude "只生成英文版"。同理"只生成中文版"也行。
</details>

<details>
<summary><b>会覆盖现有 README 吗？</b></summary>

Claude 在写前会读现有 README 作为参考，但是否覆盖取决于用户授权。建议你先 `git add README.md && git commit` 一下当前版本，再让它生成新版，方便 diff 对比。
</details>

---

## 🛡️ 兼容性

| 项目 | 版本 |
|------|------|
| Claude Code | 2.x（已在 2.1.138 验证） |
| Skill 协议 | v1 |
| 操作系统 | Linux / macOS |
| 外部依赖 | 无 |

---

## 🤝 贡献

欢迎 issue 和 PR！

- 🐛 [报告 Bug](https://github.com/dyt27666-oss/repo_readmd_good_write_skills/issues/new)
- 💡 [新增章节模板或语言](https://github.com/dyt27666-oss/repo_readmd_good_write_skills/issues/new)
- 🌍 翻译 SKILL.md 到其他语言

---

## 📄 License

[MIT](./LICENSE) © 2026 dyt27666-oss
