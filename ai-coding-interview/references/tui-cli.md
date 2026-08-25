# TUI / CLI Tasks

Read when the README asks for a terminal UI, interactive command-line tool, CLI, or multi-terminal system.

## Contract First

- Copy exact commands, flags, prompts, menu labels, output text, and exit behavior from the README.
- Separate the required flow from bonus features; finish the required flow first.
- Add a non-interactive mode when the README allows it (stdin/args to stdout/exit code) so hidden tests can run it.

## Module Shape

- Keep the state machine separate from rendering and storage.
- Typical modules are entry/main, state machine, view/renderer, and storage/persistence.
- Prefer simple text menus unless the README names a framework; follow a named framework if the README requires one.

## Hidden-Test Checklist

- Input: EOF, empty, invalid, case, whitespace, unknown flags, missing args, repeated commands.
- Output: exact text and order, newlines, stderr vs stdout, no color codes when not a TTY, no debug logs on stdout.
- Exit: clean quit, nonzero on error, no hanging while waiting for stdin.
- State: allowed transitions only, repeated actions idempotent, state survives restart.
- Concurrency: multiple clients/terminals share state safely and no updates are lost.

## Common Scenarios

- Ordering flow (order -> preparing -> pickup -> payment): model it as a state machine and render from state.
- Editor-like tools (video/audio/text): commands mutate a model; render and persist the model.
- Utility CLIs: subcommands, flags, stdin pipes, exact output and exit codes.

## Verify

- Run the app the way the judge will: pipe stdin, run subcommands, capture stdout/stderr and exit code.
- Test every listed transition, invalid input, restart persistence, and quit behavior.
