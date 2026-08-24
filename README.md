# ai-coding-interview

An agent skill for AI coding interview and take-home tasks. It treats the provided README as the only spec, typically keeps the solution to 4-8 small modules, tests continuously, and checks every deliverable before submission.

## Structure

```text
ai-coding-interview/
|-- SKILL.md         Required skill instructions
`-- agents/
    `-- openai.yaml UI metadata
```

## Install

Install the `ai-coding-interview/` directory into your agent's skill directory, following that agent's skill installation conventions. `SKILL.md` is the entry point.

## Validate

Check that the directory contains `SKILL.md` with valid frontmatter (`name`, `description`) and that all referenced files exist.
