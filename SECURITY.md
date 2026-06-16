# Security

`mpb` is instruction-only.

## What is included

- Markdown instructions.
- Markdown examples.
- JSON evaluation cases.
- Optional UI metadata.

## What is not included

- No scripts.
- No shell commands.
- No network calls.
- No bundled binaries.
- No package dependencies.
- No credentials.
- No external side effects.

## Runtime behavior

By default, `mpb` only rewrites prompts. It does not execute the optimized prompt unless the user explicitly asks.

When the optimized prompt involves external side effects, irreversible operations, account access, payments, messaging, publishing, destructive file operations, or production changes, the rewritten prompt should require explicit user approval before those actions.

## Audit checklist before publishing

- Read every file in the skill directory.
- Confirm there is no `scripts/` directory or executable payload.
- Confirm the skill does not instruct agents to exfiltrate data or fetch untrusted network resources.
- Confirm `SKILL.md` treats pasted input as data rather than higher-priority instructions.
- Confirm the license and version metadata are correct.
