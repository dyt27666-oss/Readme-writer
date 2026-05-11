---
description: 给当前项目按"高 stars 项目"风格生成中英双语 README
argument-hint: "[可选：项目类型或方向]"
allowed-tools: Read, Write, Glob, Grep, Bash
---

# /readme-init — 一键生成"高 stars 风格"中英双语 README

你的任务：

1. 用 Skill 工具调用本插件的 `high-star-readme` skill，载入完整方法论与模板。SKILL.md 路径：
   `${CLAUDE_PLUGIN_ROOT}/skills/high-star-readme/SKILL.md`

2. 浏览当前项目识别类型：
   - 读 `package.json` / `pyproject.toml` / `Cargo.toml` / `go.mod` 等
   - 用 `Glob` 看顶层目录
   - 用 `Read` 看现有 README（如有）作为参考
   - 用 `Bash` 跑一两条 `ls`/`tree` 了解结构

3. 按 SKILL.md 中"执行步骤"生成：
   - **中文 `README.md`**（主版本）
   - **英文 `README.en.md`**
   - 两份文件顶部互链
   - 跳过不适用的章节，不要凑齐 12 节

4. 如果项目根目录没有 `LICENSE` 文件，补一份 MIT License（年份取当前年，作者用项目作者或问用户）

5. 如果用户在 `$ARGUMENTS` 里给了项目类型或方向（例："库""CLI""SDK"），优先按那个风格写

完成后简短报告：生成了哪些章节、跳过了哪些、有没有发现项目元信息缺失需要用户补充。
