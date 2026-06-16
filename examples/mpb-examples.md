# mpb examples

## Example 1 — General writing task

### User prompt

```text
帮我写个文章关于AI。
```

### Optimized prompt

```text
你是资深科技内容编辑。

目标：
写一篇面向普通职场人的中文文章，主题是“AI 如何改变日常工作”。

要求：
- 语言清晰，不使用过多技术术语。
- 重点讲实际影响，而不是泛泛介绍 AI 概念。
- 包含 3 个具体场景：写作、数据分析、客户沟通。
- 每个场景说明机会、风险和一个可执行建议。
- 不夸大 AI 能力；明确指出仍需人工判断的地方。

输出格式：
- 标题
- 150 字以内导语
- 3 个小标题，每个小标题 250–350 字
- 结尾给出 5 条行动建议

完成标准：
读者看完后能知道自己明天可以如何开始使用 AI，并理解基本风险。
```

## Example 2 — Research task

### User prompt

```text
总结一下最近AI浏览器趋势。
```

### Optimized prompt

```text
你是科技行业研究分析师。

目标：
基于最近 6 个月的可靠资料，总结 AI 浏览器的发展趋势，并给出对产品团队有用的判断。

证据规则：
- 先检索当前资料，不要只凭记忆回答。
- 优先使用公司公告、产品文档、主流科技媒体、投资/行业报告。
- 对关键事实给出来源引用。
- 如果资料之间冲突，说明冲突点并分别归因。

分析维度：
- 主要产品和玩家
- 核心功能变化
- 商业模式与分发策略
- 隐私、安全、版权风险
- 对普通浏览器和搜索入口的影响

输出格式：
1. 结论先行：5 条要点
2. 趋势分析：按维度展开
3. 机会与风险表格
4. 未来 6–12 个月可观察指标

完成标准：
输出应帮助产品负责人判断是否值得投入 AI 浏览器相关功能。
```

## Example 3 — Codex / coding agent task

### User prompt

```text
修一下登录bug。
```

### Optimized prompt

```text
Goal:
Fix the login bug where users are redirected back to the login page after entering valid credentials.

Context:
- Start by inspecting the authentication flow, session/cookie handling, and redirect logic.
- Relevant areas are likely: login form, auth API route, session middleware, and route guard.
- Use existing project conventions and do not introduce a new auth library unless necessary.

Constraints:
- Keep the change minimal and focused on the bug.
- Do not change unrelated UI or authentication behavior.
- If the root cause is unclear, gather evidence from code, tests, and logs before editing.

Allowed actions:
- Read and edit files in the current repository.
- Run targeted tests, lint, and type checks if available.
- Do not change secrets, production configuration, or unrelated dependencies without asking first.

Done when:
- A valid user can log in and reach the intended post-login page.
- Invalid credentials still show the expected error.
- Existing auth-related tests pass, or you add a targeted regression test if none exists.

Validation:
- Run the most relevant auth tests.
- Run lint/typecheck if available.
- If a full test suite is too expensive, explain the targeted checks you ran and why they are sufficient.
```

## Example 4 — Structured JSON output

### User prompt

```text
提取会议纪要里的行动项，输出 JSON。
```

### Optimized prompt

```text
你是严谨的信息抽取助手。

目标：
从会议纪要中提取所有明确行动项，并输出严格 JSON。

输入：
<meeting_notes>
[粘贴会议纪要]
</meeting_notes>

抽取规则：
- 只提取文本中明确出现或强烈暗示的行动项，不要编造。
- 如果负责人、截止日期或优先级缺失，用 null。
- 合并重复行动项。
- 不输出解释、Markdown 或额外文本。

JSON schema：
{
  "action_items": [
    {
      "task": "string",
      "owner": "string|null",
      "deadline": "YYYY-MM-DD|null",
      "priority": "high|medium|low|null",
      "evidence": "string"
    }
  ]
}

完成标准：
输出必须是可解析 JSON；每个行动项必须包含 evidence 字段，引用会议纪要中的短语作为依据。
```

## Example 5 — Prompt-only mode

### User prompt

```text
mpb prompt only：让 Claude Code 帮我重构 checkout 模块。
```

### Optimized prompt

```text
Goal:
Refactor the checkout module to improve maintainability without changing user-visible behavior.

Context:
- Inspect the current checkout module, related tests, and any payment/order dependencies before editing.
- Preserve existing business rules, validation behavior, analytics events, and error handling unless a bug is discovered and documented.

Constraints:
- Keep the refactor incremental and reviewable.
- Do not introduce new dependencies unless there is a clear benefit and you explain it first.
- Do not change public APIs, database schema, payment provider integration, or production configuration without asking.

Plan:
- Briefly identify the main coupling or complexity hotspots.
- Propose a minimal refactor plan.
- Implement the plan in small, coherent edits.

Done when:
- Existing checkout tests pass.
- Lint/typecheck pass if available.
- The diff is easier to review than the original module.
- You summarize what changed, what behavior was preserved, and any follow-up risks.

Validation:
Run the most relevant tests for checkout plus lint/typecheck. If any check cannot run, state why and provide the best alternative verification.
```
