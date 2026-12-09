# Agent Skills

A collection of high-productivity AI agent skills following the open [Agent Skills](https://skills.sh) standard. These skills extend AI coding agents (such as Claude Code, Gemini CLI, Cursor, Codex, Windsurf, OpenCode, and others) with specialized workflows for git automation, pull request management, visual demo capture, and GitHub media attachments.

---

## Skills Included

| Skill | Description | Key Tools / Dependencies |
| :--- | :--- | :--- |
| [`address-pr`](skills/address-pr/SKILL.md) | Triages unresolved PR review comments, verifies them against the codebase, implements fixes, commits/pushes, replies with commit SHAs, and resolves fixed threads. | GitHub MCP or `gh` CLI |
| [`create-pr`](skills/create-pr/SKILL.md) | Analyzes branch commits/diffs, extracts ticket identifiers, captures/attaches demo media for user-visible changes, and crafts structured, high-level pull requests. | GitHub MCP or `gh` CLI; optional `demo-capture`, `github-attach` |
| [`deliver-task`](skills/deliver-task/SKILL.md) | Delivers a single task end-to-end from a prompt, local plan, GitHub Issue, or Linear ticket through verified implementation, before/after demo verification, atomic commits, and an open or updated PR. | `git`; optional `demo-capture`, `make-commit`, `create-pr`, `update-pr`, `gh`, Linear |
| [`demo-capture`](skills/demo-capture/SKILL.md) | Capture retina screenshots (PNG) and video recordings across Web, iOS Simulator, and Android Emulator headlessly. | Playwright, `xcrun simctl`, `adb`, `ffmpeg` |
| [`github-attach`](skills/github-attach/SKILL.md) | Upload images and video assets to GitHub issues/PRs via `gh --attach` or headless browser composer harvest. | GitHub CLI (`gh >= 2.99`) or Playwright |
| [`make-commit`](skills/make-commit/SKILL.md) | Breaks down working tree changes into granular, atomic Conventional Commits with clean scope separation. | `git` |
| [`orchestrate-epic`](skills/orchestrate-epic/SKILL.md) | Coordinates a multi-ticket epic across child Orca worktrees in SDLC waves, maintains a temp markdown tracker, and opens PRs for review. | `orca` CLI (`orchestration` skill); optional Linear, `gh`, `make-commit`, `create-pr` |
| [`update-pr`](skills/update-pr/SKILL.md) | Inspects incremental delta changes against an existing PR, refreshes demo media for changed visible flows, handles base retargeting, and updates the title and high-level summary. | GitHub MCP or `gh` CLI; optional `demo-capture`, `github-attach` |

---

## Installation

You can install any skill directly using the [`skills` CLI](https://skills.sh):

### 1. Install All Skills
```bash
# Add to current project
npx skills add nthungdev/agent-skills

# Or install globally across all coding agents on your machine
npx skills add nthungdev/agent-skills -g
```

### 2. Install a Specific Skill
```bash
# Install only make-commit
npx skills add nthungdev/agent-skills@make-commit -g

# Install demo-capture and github-attach
npx skills add nthungdev/agent-skills@demo-capture -g
npx skills add nthungdev/agent-skills@github-attach -g
```

### 3. Updating Installed Skills
Keep your skills up to date with the latest improvements:
```bash
npx skills update -g
```

---

## Usage & Examples

Once installed, skills trigger automatically from matching requests, or explicitly with `/<skill-name>` in agents that support skill slash commands.

### Single-task end-to-end delivery (`deliver-task`)

- **From an approved plan or clear prompt** (no ticket required):
  ```text
  /deliver-task Implement the CSV export plan we just discussed, verify it visually, and open a PR
  ```
- **From a GitHub Issue or Linear ticket**:
  ```text
  /deliver-task Work #123 end-to-end and attach before/after screenshots to the PR
  ```

### Multi-ticket epics (`orchestrate-epic`)

- **Default Linear epic** (max 2 concurrent child worktrees, full SDLC loop):
  ```text
  /orchestrate-epic Run the remaining tickets in CRA-772
  ```
- **Custom concurrency and scaled-down SDLC**:
  ```text
  Orchestrate CRA-772 with max 3 workers. Skip separate security review on docs-only tickets.
  ```
- **Without Linear** (prompt task list or GitHub Issues):
  ```text
  Orchestrate these tasks in parallel waves targeting main, and open a PR for each:
  1. Add CSV export endpoint
  2. Add export button to reports table (stack on task 1 if shared files overlap)
  ```

### Single-branch git and PR flow

- **Commit changes atomically** (`make-commit`):
  ```text
  Commit my current changes into atomic Conventional Commits
  ```
- **Open a PR with demo capture** (`create-pr`, `demo-capture`, `github-attach`):
  ```text
  Open a PR for this branch and attach screenshots of the updated settings modal
  ```
- **Address review feedback** (`address-pr`):
  ```text
  /address-pr Fix the unresolved review comments on PR #42
  ```
- **Refresh an open PR after more commits** (`update-pr`):
  ```text
  Update the PR title and summary after my latest commits
  ```

### Standalone demo capture and media upload

- **Record a web or mobile walkthrough** (`demo-capture`):
  ```text
  Capture a headless demo screenshot and video of the checkout flow on localhost:3000
  ```
- **Attach assets to an existing issue or PR** (`github-attach`):
  ```text
  Upload ./tmp/demo.mp4 and ./tmp/after.png to PR #42
  ```

---

## Prerequisites & Setup

### Environment Variables & Authentication

1. **GitHub CLI / MCP**:
   - For `address-pr`, `create-pr`, `update-pr`, and `github-attach` (Path A):
     - Authenticate GitHub CLI: `gh auth login`
     - Verify with: `gh auth status`
   - Or configure your agent's GitHub MCP server with `GITHUB_PERSONAL_ACCESS_TOKEN`.

2. **Playwright (for `demo-capture` & `github-attach` web fallback)**:
   - Requires Node.js (v18+) and Playwright.
   - You can install Playwright in your project or in a dedicated scratch directory:
     ```bash
     mkdir -p ~/.demo-capture && cd ~/.demo-capture && npm init -y && npm install playwright
     ```

3. **FFmpeg (for video transcoding)**:
   - Recommended for web/iOS video conversion to compatible H.264 MP4:
     ```bash
     brew install ffmpeg
     ```

4. **Orca CLI & Orchestration (for `orchestrate-epic`)**:
   - **Required**: Orca (`orca` CLI) with the built-in `orchestration` skill for managing child worktrees and worker runs.
   - **Optional**: Linear (`orca-linear` or Linear MCP) or GitHub Issues (`gh`), plus `make-commit` and `create-pr` from this repo (the skill falls back to prompt task lists, `git`, and `gh pr create` when those are absent).

---

## Directory Structure

```text
agent-skills/
├── LICENSE
├── README.md
└── skills/
    ├── address-pr/
    │   └── SKILL.md
    ├── create-pr/
    │   └── SKILL.md
    ├── deliver-task/
    │   └── SKILL.md
    ├── demo-capture/
    │   ├── SKILL.md
    │   ├── examples/
    │   │   └── demo.config.json
    │   └── scripts/
    │       ├── capture-android.sh
    │       ├── capture-ios.sh
    │       ├── capture.js
    │       └── ocr.swift
    ├── github-attach/
    │   ├── SKILL.md
    │   └── scripts/
    │       ├── fit-size.js
    │       └── upload-to-github.js
    ├── make-commit/
    │   └── SKILL.md
    ├── orchestrate-epic/
    │   └── SKILL.md
    └── update-pr/
        └── SKILL.md
```

---

## License

[MIT](LICENSE) © Hung Nguyen
