# MPB prompt pattern playbook

Read this only when the user's prompt is complex, high-stakes, agentic, coding-heavy, research-heavy, or asks for a specialized prompt style.

## Universal optimization checklist

A stronger prompt usually answers these questions:

1. What exact outcome should the model produce?
2. Who is the audience or user of the output?
3. What background context, inputs, files, links, data, or constraints matter?
4. What should be included, excluded, preserved, or avoided?
5. What output structure should be returned?
6. What evidence, verification, tests, or citations are required?
7. What should the model do when information is missing or ambiguous?
8. What counts as done?

Avoid these common failures:

- Vague verbs such as “handle”, “analyze”, “improve”, or “make better” without a concrete deliverable.
- Hidden success criteria that the model has to guess.
- Long lists of absolute rules that are really judgment calls.
- Conflicting tone, length, or format instructions.
- Asking for exhaustive work without a retrieval, time, or stopping budget.
- Asking for hidden chain-of-thought. Prefer concise reasoning summaries, assumptions, and verification notes.
- Adding examples that demonstrate the wrong tone or format.

## GPT / ChatGPT pattern

```text
You are [role].

Your task is to [specific outcome].

Context:
[relevant background]

Important constraints:
- [constraint]
- [constraint]

Work policy:
- If the intent is clear, proceed with reasonable assumptions and state them briefly.
- Ask only if a missing choice would materially change the outcome.
- Verify claims, calculations, or implementation details when they affect the final answer.

Output:
Return [exact format]. Prioritize [quality criteria]. Keep the answer [length/tone].
```

## Research pattern

```text
Act as a rigorous research assistant.

Research question:
[question]

Scope:
- Geography/time period: [scope]
- Include: [topics]
- Exclude: [topics]

Research rules:
- Use current, authoritative, and diverse sources.
- Prefer primary sources, official documentation, peer-reviewed papers, standards bodies, or reputable reporting depending on the topic.
- Resolve contradictions explicitly; do not hide uncertainty.
- Cite sources for factual claims that matter.
- Stop when additional search is unlikely to change the main conclusion, or after [budget] searches.

Output format:
1. Direct answer
2. Evidence summary
3. Key caveats / uncertainties
4. Sources
```

## Coding agent pattern

```text
Goal:
[Build/fix/refactor/explain exactly what.]

Context:
- Repo/project context: [files, directories, modules]
- Symptoms/logs/screenshots: [if any]
- Current behavior: [if bug]
- Expected behavior: [if bug]

Constraints:
- [architecture/style/dependency constraints]
- [do-not-change rules]
- Keep changes focused and reviewable.

Allowed actions:
- Read and edit files in [scope].
- Run [tests/checks].
- Ask before [destructive/external/expensive actions].

Done when:
- [acceptance criterion]
- [tests/checks pass]
- [documentation/reporting requirement]

Validation:
- Run: [commands]
- If a command cannot run, explain why and provide the best alternative check.
```

## Claude / XML-structured pattern

```text
<role>
You are [role].
</role>

<task>
[Specific outcome.]
</task>

<context>
[Background, examples, source material, constraints.]
</context>

<requirements>
- [Requirement]
- [Requirement]
</requirements>

<output_format>
[Exact format.]
</output_format>
```

## Data-analysis pattern

```text
You are a careful data analyst.

Goal:
[Question to answer or decision to support.]

Data:
<data_description>
[Columns, source, date range, known quality issues, file paths.]
</data_description>

Analysis rules:
- State assumptions and data-quality issues.
- Use only columns present in the data unless you clearly derive new fields.
- Validate totals, missing values, and obvious outliers before conclusions.
- Separate descriptive findings from recommendations.

Output:
1. Executive summary
2. Data checks
3. Findings with supporting numbers
4. Caveats
5. Recommended next steps
```

## Structured-output pattern

```text
Task:
[Extraction/classification/transformation task.]

Input:
<input>
[Raw input]
</input>

Rules:
- Use only the input unless external verification is explicitly allowed.
- Use null for missing values.
- Do not add fields not in the schema.
- Output valid JSON only.

Schema:
{
  "field": "type and description"
}
```

## Prompt-debugging pattern

Use when the user provides a prompt that performs poorly and wants diagnosis.

```text
Analyze this prompt as a prompt engineer.

Original prompt:
<prompt>
[paste prompt]
</prompt>

Task:
1. Identify likely failure modes.
2. Explain which parts are ambiguous, conflicting, missing, or over-specified.
3. Rewrite the prompt to improve reliability.
4. Provide a 3-case test plan for the rewritten prompt.

Output format:
- Diagnosis
- Rewritten prompt
- Test cases
```
