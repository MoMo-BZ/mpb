# mpb — Make Prompt Better

`mpb` is an instruction-only Agent Skill that turns rough prompts into clear, copy-ready prompts for ChatGPT, GPT, Codex, Claude Code, and compatible AI agents.

It fixes the “first mile” of AI collaboration: unclear intent, missing context, vague output format, absent success criteria, and unsafe tool boundaries.

## What it does

`mpb` takes a weak prompt and returns:

1. The inferred real intent.
2. Key assumptions or missing information.
3. A copy-ready optimized prompt.
4. A short explanation of the main improvements.

It does **not** execute the optimized prompt unless the user explicitly asks it to.

## 30-second demo

Input:

```text
mpb：帮我写一个营销方案
```

Output shape:

```text
你是资深增长营销顾问。

目标：
为 [产品/服务] 制定一份面向 [目标用户] 的营销方案，帮助其在 [时间范围] 内实现 [核心目标]。

背景：
- 产品/服务：[填写]
- 目标用户：[填写]
- 市场/地区：[填写]
- 预算：[填写]
- 当前渠道：[填写]

要求：
- 先说明关键假设。
- 给出 3 个可执行营销方向。
- 每个方向包含目标、渠道、执行步骤、预算占比、预期指标和风险。
- 不要泛泛而谈；所有建议必须能在 30 天内开始执行。

输出格式：
1. 核心策略摘要
2. 用户与定位
3. 3 个营销方向表格
4. 30 天执行计划
5. 指标与复盘方式
```

## Package contents

```text
mpb/
├── SKILL.md                         # Main skill instructions
├── README.md                        # Install, demo, usage, positioning
├── LICENSE                          # MIT license
├── SECURITY.md                      # Safety statement
├── agents/openai.yaml               # Optional Codex/OpenAI UI metadata
├── assets/copy-ready-template.md    # Blank prompt template
├── examples/mpb-examples.md         # Before/after examples
├── references/methodology.md        # Source-backed design notes
├── references/prompt-patterns.md    # Specialized prompt patterns
```

## Install

### Codex / OpenAI Agent Skills

Personal install:

```bash
mkdir -p "$HOME/.agents/skills"
cp -R mpb "$HOME/.agents/skills/mpb"
```

Repository install:

```bash
mkdir -p .agents/skills
cp -R mpb .agents/skills/mpb
```

Invoke with:

```text
$mpb 优化这段 prompt：...
```

### Claude Code

Personal install:

```bash
mkdir -p "$HOME/.claude/skills"
cp -R mpb "$HOME/.claude/skills/mpb"
```

Project install:

```bash
mkdir -p .claude/skills
cp -R mpb .claude/skills/mpb
```

Invoke with:

```text
/mpb 优化这段 prompt：...
```

### OpenAI API skill upload

Upload the zip package as one top-level skill folder:

```bash
curl -X POST 'https://api.openai.com/v1/skills' \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -F 'files=@./mpb_skill_v1.1.0.zip;type=application/zip'
```

## Usage examples

```text
mpb：把这个 prompt 改成适合 Codex 的任务说明：修一下登录 bug。
```

```text
$mpb prompt only: Improve this research prompt and require citations.
```

```text
/mpb 优化并执行：帮我设计一个 7 天英语学习计划。
```

## Security

`mpb` is instruction-only.

- No scripts.
- No shell commands.
- No network access.
- No external side effects.
- No bundled binaries.
- The skill only rewrites prompts unless the user explicitly asks to execute the improved prompt.

Review `SECURITY.md` before publishing to a public registry.

## Quality targets

A good `mpb` output should:

- Infer the real task behind the prompt.
- Preserve the user's language and intent.
- Add only useful structure, not prompt bloat.
- Include constraints, output format, and success criteria.
- Add validation for coding, research, factual, data, and agentic work.
- Avoid hidden chain-of-thought requests.
- Separate user-provided raw input from instructions.

## License

MIT. See `LICENSE`.
