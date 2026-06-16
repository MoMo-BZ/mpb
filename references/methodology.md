# mpb methodology notes

These notes explain the design choices behind `mpb`. Normal use does not require reading this file.

## Design principles

### 1. Package prompt optimization as an Agent Skill

Agent Skills are directories anchored by `SKILL.md`, with required YAML frontmatter and optional `references/`, `assets/`, and other resources. `mpb` follows this structure and stays instruction-only.

Sources:
- https://agentskills.io/specification
- https://developers.openai.com/codex/skills
- https://developers.openai.com/api/docs/guides/tools-skills
- https://code.claude.com/docs/en/skills

### 2. Optimize triggering through the description

Skill hosts often load only `name` and `description` during discovery, so `mpb` front-loads trigger words such as `mpb`, `make the prompt better`, `optimize this prompt`, `优化提示词`, `Codex`, `Claude Code`, and `structured output`.

Sources:
- https://agentskills.io/skill-creation/optimizing-descriptions
- https://developers.openai.com/codex/skills

### 3. Keep prompts outcome-first, not process-heavy

OpenAI's GPT-5.5 prompt guidance emphasizes shorter, outcome-oriented prompts that define what good looks like, what constraints matter, what evidence is available, and what the final answer should contain. `mpb` therefore avoids large “ritual” prompt stacks and writes compact task contracts.

Sources:
- https://developers.openai.com/api/docs/guides/prompt-guidance
- https://developers.openai.com/api/docs/guides/prompt-engineering

### 4. Avoid hidden chain-of-thought requests

`mpb` asks for concise rationale, assumptions, checks, and verification notes rather than hidden reasoning traces. This keeps optimized prompts compatible with modern reasoning models and safer for user-facing contexts.

Sources:
- https://developers.openai.com/api/docs/guides/prompt-guidance

### 5. Use verification for coding and agent tasks

Codex documentation recommends giving enough context for verification, including reproduction steps, validation checks, linting, tests, and review criteria. `mpb` adds `Done when` and `Validation` to coding-agent prompts by default.

Sources:
- https://developers.openai.com/codex/prompting
- https://developers.openai.com/codex/learn/best-practices
- https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide

### 6. Use clear structure for Claude-style prompts

Anthropic's prompt engineering docs recommend clear and direct instructions, explicit output formats, examples when helpful, and structured prompts. `mpb` uses Markdown sections and XML-style tags when a prompt mixes instructions, examples, and raw input.

Sources:
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
- https://code.claude.com/docs/en/skills

### 7. Treat context as scarce

Anthropic frames context engineering as selecting and maintaining the right information in the model context. `mpb` keeps `SKILL.md` moderate, moves optional rationale into `references/`, and tells agents when to load supporting files.

Source:
- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

### 8. Evaluate skills, not just examples

The Agent Skills evaluation guidance recommends realistic test prompts, expected outputs, baseline comparisons, and iteration. `mpb` includes `evals/evals.json` for output quality and `evals/trigger-evals.json` for activation accuracy.

Sources:
- https://agentskills.io/skill-creation/evaluating-skills
- https://agentskills.io/skill-creation/best-practices

### 9. Use common phrasing when meaning is preserved

`mpb` prefers plain, common, domain-appropriate wording. This is a conservative design choice: it improves readability and reduces ambiguity without relying on “magic phrase” prompt hacks.

Sources:
- https://developers.openai.com/api/docs/guides/prompt-guidance
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

## Why no scripts?

`mpb` does not need code execution. Its work is conceptual prompt rewriting. Keeping it instruction-only reduces supply-chain risk, makes the package easier to audit, and avoids external side effects.

Security-related source:
- https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
