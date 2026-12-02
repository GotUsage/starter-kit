# Starter kit for an open-source project

These files help contributors, and the AI tools they use, pick a task, make a change and get it reviewed. They go with the Run a project playbook: https://gotusage.org/playbooks/run-a-project

| File | Where it goes | What it does |
|---|---|---|
| `AGENTS.md` | The root of your repository | Tells coding agents how to set up, which checks to run and which rules to follow. |
| `CONTRIBUTING.md` | The root, `docs` or `.github` folder | Tells people how to pick a task, make a change and get it reviewed. GitHub links to it when someone opens an issue or a pull request. |
| `.github/pull_request_template.md` | Keep this path | GitHub fills every new pull request with it: the issue, the checks run and what an AI tool wrote. |
| `.github/ISSUE_TEMPLATE/starter-task.md` | Keep this path | Appears when you click "New issue", with the `good first issue` label already applied. |

## Set it up

1. Copy the files into your repository and keep their paths.
2. Replace every [bracketed] note in `AGENTS.md`, `CONTRIBUTING.md` and the pull request template. The starter-task template keeps its brackets: you fill them in for each new issue.
3. Check that the `good first issue` label exists under Issues, then Labels. If it doesn't, create it; GitHub won't add a label that doesn't exist.
4. Commit the files to your default branch. GitHub reads the templates only from there.
5. Delete this file.
