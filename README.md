# ai-coding-interview

A Codex skill for AI coding interview and take-home tasks. It treats the provided README as the only spec, keeps the solution to 2-4 small modules, tests continuously, and checks every deliverable before submission.

## Structure

```text
ai-coding-interview/
|-- SKILL.md         Required skill instructions
`-- agents/
    `-- openai.yaml UI metadata
```

## Install

```bash
python "$CODEX_HOME/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo <owner>/<repo> --path ai-coding-interview
```

## Validate

```bash
python "$CODEX_HOME/skills/.system/skill-creator/scripts/quick_validate.py" ai-coding-interview
```
