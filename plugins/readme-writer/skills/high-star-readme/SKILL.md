---
name: high-star-readme
description: 把项目 README 写成 GitHub 高 stars 项目那样的"高大上"风格 — 居中标题 + 徽章带 + 中英双语切换 + Before/After 对比 + ASCII 架构图 + 折叠式 FAQ。触发：用户说"写 README""帮我改 README""README 太丑""做成高大上版本""模仿 stars 高的项目""中英双语 README"等
user-invocable: true
---

# high-star-readme — 高 stars 项目风格 README 写作

让 Claude 给项目生成一份"高大上"的 README，参考 GitHub 上高 stars 项目（vercel/next.js、shadcn/ui、tabler/tabler、antfu/vitest 等）的视觉与结构惯例。

## 设计原则

1. **首屏即营销**：标题、一句话价值主张、徽章带、语言切换全部在折叠线以上
2. **可扫描性优先**：每个章节用 emoji 标识，关键内容用表格/列表/对比框，长段落极少
3. **Before/After 思维**：能用对比展示效果就不用文字描述
4. **代码即文档**：装/用部分必须给可直接粘贴的命令块
5. **折叠常问**：FAQ 用 `<details>` 收起来，避免污染主线阅读
6. **中英双语**：`README.md`（中文，主）+ `README.en.md`（英文），顶部互相切换
7. **不堆 emoji**：每个章节标题最多一个，正文除特别强调外不用

## 标准结构

按以下顺序，缺哪个看项目而定，不要凑齐。

```
1. 🏷️ Hero（居中标题 + tagline + 语言切换 + 徽章带 + 一句话简介）
2. 🤔 Why（痛点 + Before/After 对比）  ←  "你为什么要装"
3. ✨ Features（特性清单，emoji 行首 + 加粗名词 + 简短描述）
4. 📦 Installation（多种方式：插件 / pip / docker / 手动）
5. 🚀 Usage（最常见用法 + 进阶用法 + 代码示例）
6. 🏷️ Conventions / API（命名约定、参数表、配置选项）
7. 🏗️ How It Works（架构图 + 关键流程文字解说）
8. 📁 Project Structure（目录树）
9. ❓ FAQ（折叠式，5-8 个）
10. 🛡️ Compatibility（环境/版本表）
11. 🤝 Contributing（issue 链接 + 简短指引）
12. 📄 License（一行）
```

不是所有项目都要 1-12 全有。**库**重点 1-4-5-6；**工具**重点 1-2-4-5；**框架/规范**重点 1-2-7-9。

## 各章节写作要领

### 1. Hero

```markdown
<div align="center">

<h1>🏷️ project-name</h1>

<p><strong>一句话价值主张（中文不超过 25 字）</strong></p>

<p>
  <a href="./README.md"><strong>中文</strong></a>
  ·
  <a href="./README.en.md">English</a>
</p>

<p>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/runtime-2.x-7c3aed.svg" alt="Runtime 2.x">
  <img src="https://img.shields.io/badge/Python-3.6+-3776ab.svg" alt="Python 3.6+">
  <img src="https://img.shields.io/badge/platform-Linux_|_macOS-success.svg" alt="Linux/macOS">
</p>

<p>一句更具体的描述 · 核心机制 · 适用场景</p>

</div>

---
```

要点：
- **emoji 选择**：与项目内容相关。工具类 🔧 🪄 🔌；UI 类 🎨 ✨；安全类 🔒 🛡️；数据类 📊 📈
- **徽章顺序**：License → 运行时/框架 → 语言 → 平台 → CI 状态（如有）
- **徽章工具**：shields.io。`https://img.shields.io/badge/<label>-<value>-<color>.svg`
- **颜色提示**：blue（默认）、green（success）、red（warning）、7c3aed（紫，醒目）、3776ab（Python 蓝）

### 2. Why（最关键章节）

**核心招数**：Before/After 并排对比

```markdown
## 🤔 为什么需要它？

一句话铺垫痛点。

- 🌫️ 痛点 1
- 🔍 痛点 2
- 📚 痛点 3

### 效果对比

<table>
<tr>
<th align="left">😩 Before</th>
<th align="left">✨ After</th>
</tr>
<tr>
<td>

```
原始混乱的状态示例
看起来很糟
```

</td>
<td>

```
改进后清晰的状态
一目了然
```

</td>
</tr>
</table>
```

只有"用得上 Before/After"的项目才用。如果是 SDK/库，改用代码片段对比（普通用法 vs 你的项目用法）。

### 3. Features

每行**一个 emoji + 加粗短词 + 一行说明**：

```markdown
- 🏷️ **`/retag` 命令** — 让 Claude 根据近期对话生成 [TAG] 标签
- 🔒 **SessionEnd hook** — 退出会话时自动锁定标题
- 🔔 **智能提醒** — 累计 15 条消息后提示刷新
- 💾 **持久化** — 状态存 ~/.claude/data/，跨重启不丢
- 📦 **零外部依赖** — 纯 Python 标准库
```

5-8 条最佳。每条 ≤ 30 字。

### 4. Installation

提供**多种入口**，最常见的标为推荐：

```markdown
## 📦 安装

### 方式一：xxx（推荐）

\`\`\`bash
一行命令
\`\`\`

配置说明...

### 方式二：xxx（备选）

\`\`\`bash
另一组命令
\`\`\`
```

每段命令块都要能**直接复制粘贴**，不要 `<你的-XXX>` 之类需要替换的占位符（如果一定要，紧跟一行说明）。

### 5. Usage

最常用的**第一个**，然后是进阶。用 H3 分段：

```markdown
## 🚀 使用

### 基础：xxx

\`\`\`bash
命令
\`\`\`

效果说明 1-2 句。

### 进阶：xxx

\`\`\`bash
命令
\`\`\`
```

### 7. How It Works（招摇但有用）

**ASCII 架构图**是高大上风格的标志。要点：
- 用 `┌─┐│└─┘├┤┬┴┼` 这套盒线绘
- 框图按数据流向，从上到下或从左到右
- 中间用 `▼` 或 `→` 表示流向
- 模块名内嵌简短描述

例：

```
┌────────────────────────────────────────────────────┐
│                                                    │
│   /retag 命令                                       │
│        │                                            │
│        ▼                                            │
│   update_session_tag.py                            │
│        │                                            │
│        ├──→ 追加 ai-title 事件到 JSONL              │
│        │                                            │
│        └──→ 写入状态文件                            │
│                  ▲                                  │
│                  │ 读                                │
│                  │                                  │
│   ┌──────────────┴──────────────┐                  │
│   │  三个 hook 自动维护:           │                  │
│   │  • SessionStart  进入时锁定    │                  │
│   │  • SessionEnd    退出时锁定    │                  │
│   │  • UserPromptSubmit  达阈值提醒│                  │
│   └─────────────────────────────┘                  │
└────────────────────────────────────────────────────┘
```

如果项目复杂，先文字描述"关键发现 / 挑战 / 方案"三段，再放图。

### 8. Project Structure

简单的 `tree` 输出，每行后面带**一行注释**：

```markdown
\`\`\`
my-project/
├── .claude-plugin/
│   └── marketplace.json              # Marketplace 清单
├── plugins/<name>/
│   ├── commands/
│   │   └── xxx.md                    # 命令定义
│   └── scripts/
│       ├── _common.py                # 公共工具
│       └── main.py                   # 入口
├── README.md                          # 中文（你正在看的这份）
├── README.en.md                       # English
└── LICENSE
\`\`\`
```

注释一定要**靠右对齐**（用空格垫，不要 tab）。

### 9. FAQ（折叠）

```markdown
<details>
<summary><b>问题一</b></summary>

回答内容，可以包含代码块、列表等。

</details>

<details>
<summary><b>问题二</b></summary>

回答...

</details>
```

5-8 个最常见的"装不上/用不了/会不会冲突/能不能在 Windows"。

### 10. Compatibility 表

```markdown
| 项目 | 版本 |
|------|------|
| Runtime | 2.x（已在 2.1.138 验证） |
| Python | 3.6+ |
| OS | Linux / macOS |
| 外部依赖 | 无 |
```

### 11. Contributing

简短就好，不要写贡献者公约。给 issue 链接：

```markdown
## 🤝 贡献

欢迎 issue 和 PR！

- 🐛 [报告 Bug](https://github.com/USER/REPO/issues/new)
- 💡 [功能建议](https://github.com/USER/REPO/issues/new)
- 🌍 翻译到其他语言
```

### 12. License

```markdown
## 📄 License

[MIT](./LICENSE) © 2026 你的-账号
```

## 双语版本工作流

1. **先写中文 `README.md`**（如果用户母语是中文）
2. 顶部 hero 中 `<a href="./README.md"><strong>中文</strong></a>` 当前语言加粗
3. **翻译到 `README.en.md`**：
   - 直译核心信息，但允许调整文化适配（例：Before/After 对比的"前提"在英文可能不同）
   - 代码块内的注释翻译成英文
   - 章节标题翻译，emoji 保持一致
4. `README.en.md` 顶部 `<a href="./README.en.md"><strong>English</strong></a>` 当前语言加粗

## 触发场景识别

收到以下意图时启动本 skill：
- "帮我写 README"、"重写 README"、"改 README"
- "做成高大上的"、"模仿 GitHub 高 stars 项目"
- "中英双语 README"、"加徽章"、"加架构图"
- 用户给了一个 repo URL 并说"这个项目需要一个 README"

## 执行步骤

1. **理解项目**：读 `package.json` / `pyproject.toml` / `Cargo.toml` 等，或浏览顶层目录，了解：
   - 项目类型（库/CLI/插件/框架/服务）
   - 主要功能与目标用户
   - 核心痛点（用户解决什么问题）
2. **找 Before/After**：是否有可对比的痛点？没有就跳过对比章节，改用更具描述性的痛点段落
3. **生成中文 README.md**：按上面的结构，跳过项目不需要的章节
4. **生成 README.en.md**：基于中文版翻译
5. **报告**：列出生成了哪些章节，哪些章节因为信息不足跳过了

## 常见错误

- ❌ 堆 emoji：每段都用 emoji 反而显得廉价
- ❌ 抄模板原话：要按项目特性填实际内容，不要留"xxx"或"项目名"
- ❌ 路径占位符没替换：`/path/to/your/...` 这种留下了
- ❌ 中英两版结构不一致：导致语言切换时用户看不到对应章节
- ❌ Before/After 强行用：项目没明显对比痛点时硬塞反而尴尬
- ❌ 徽章过多：超过 5 个就显得花哨。常用项目用 4 个（License + 运行时 + 语言 + 平台）

## 参考项目

实际写作前可以快速看一下这些项目的 README 找感觉：
- [shadcn/ui](https://github.com/shadcn/ui)：极简、组件预览图
- [vitest-dev/vitest](https://github.com/vitest-dev/vitest)：徽章带 + 折叠 FAQ
- [tabler/tabler](https://github.com/tabler/tabler)：截图首屏
- [vercel/next.js](https://github.com/vercel/next.js)：多语言入口
- [ant-design/ant-design](https://github.com/ant-design/ant-design)：双语版本 + 特性表

这些是基线，不要照抄。
