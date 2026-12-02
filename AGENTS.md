# AGENTS.md

Replace every [bracketed] note, and delete this line, before you publish this file.

Instructions for AI coding agents working in this repository. People can read it too; README.md stays the guide for humans.

## Setup

```sh
[your install command, for example: npm install]
```

## Checks to run before you propose a change

A change that fails any of these is not ready.

```sh
[your test command, for example: npm test]
[your lint command, for example: npm run lint]
```

## How this project is laid out

- `[src/]`: [application code].
- `[tests/]`: [tests; every change to the application code comes with a test here].
- `[docs/]`: [documentation for users].
- Never change: [folders an agent must leave alone, such as generated code or vendored libraries].

## Rules

- Keep each change to one task. Do not reformat or refactor code the task does not touch.
- Do not add a dependency without saying why in the pull request.
- Never commit secrets, keys or personal data. Use [your example config file, for example `.env.example`] instead.
- If the task is unclear, stop and ask in the issue rather than guessing.

## Pull requests

- Link the issue the change closes.
- Say which checks you ran and paste their result.
- Say which parts were written with an AI tool. A person reviews every change before it is merged.
