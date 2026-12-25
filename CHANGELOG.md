# Changelog

All notable changes to thirdeye are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Until 1.0, a minor
version may change the log format, the head protocol or the command line.

## v0.0.6 — 2026-12-26

### Fixed

- Antigravity CLI 1.6 renamed its file tools, and thirdeye no longer
  recognized them: reads were not recorded, and edits appeared as writes
  with no line range. Both the new and the old names are now read. An edit
  that changes several places in one call has no line range, because
  Antigravity no longer reports one.

### Agents

- Turns from Antigravity CLI show their prompt, which it sends since 1.6.
- Verified against the current versions on Linux: Claude Code 2.1.358,
  Codex CLI 0.180.0, OpenCode 2.6.7, pi 1.11.0, GitHub Copilot CLI 1.0.129,
  Antigravity CLI 1.6.4 and Grok Build 1.0.116.

### Project

- Dependencies updated.

## v0.0.5 — 2026-11-20

### Viewer

- A new look: a thin frame naming the workspace, the agent and the policy;
  a mark for the turn in progress; each file's name and directory in
  aligned columns, a coloured letter for what the agent did, and how long
  ago. A file that changed on disk after the agent read it is marked `⚠`.
- Within a turn, flagged files come first, then the files the agent
  changed, then the rest, most recent first.
- An open file takes the whole pane when the pane is narrower than 100
  columns. Long lines wrap under the text, not under the line numbers.
- `?` shows every key and what each mark means.
- Colours follow the terminal: 24-bit where it says it has them, its own
  palette otherwise, and none when `NO_COLOR` is set.

### Fixed

- On Windows, `thirdeye install` could not run an agent's CLI installed with
  npm (`claude` from `npm install -g`): it started the extensionless shell
  script npm puts beside the `.cmd`, which Windows cannot run. It now
  starts the `.exe`, `.cmd` or `.bat`, in that order.
- `install.ps1` no longer reports failure after a successful install. Its
  last command could fail on purpose (`git` outside a repository), and
  under `irm | iex` that exit code was read as the script's.
- On Windows, `thirdeye self update` failed when run from PowerShell 7
  (`Get-FileHash` "not recognized"): the Windows PowerShell it starts
  inherited PowerShell 7's module path and found none of its own modules.

## v0.0.4 — 2026-11-20

Published as a pre-release and never made Latest: installing it on fresh
machines found `thirdeye self update` failing on Windows. Its changes are in
v0.0.5, with that fixed.

## v0.0.3 — 2026-11-19

No change to the binary: upgrading from 0.0.2 is optional.

### Project

- thirdeye has a logo, and its page on
  [www.livid.work](https://www.livid.work/projects/thirdeye/) now follows
  the repository: each release updates its description and logo there.

## v0.0.2 — 2026-11-10

### Fixed

- On Windows, a package manager can now upgrade thirdeye while an agent
  session is running. The daemon and Claude Code's MCP server used to hold
  `thirdeye.exe` for the whole session, so `winget upgrade` failed with
  "Access is denied" and left the package half-removed. They now run from a
  copy kept per build under `%LOCALAPPDATA%\thirdeye-data\bin`, and copies of
  older builds are deleted once nothing runs them.

  Upgrading *from* 0.0.1 still needs every agent session closed first: those
  sessions run 0.0.1's daemon from the installed file.

## v0.0.1 — 2026-11-09

The first release.

### Agents

- Claude Code, Codex CLI, OpenCode, pi, GitHub Copilot CLI, Antigravity CLI
  and Grok Build. thirdeye records reads, edits with their line ranges,
  writes, searches, files written or deleted by shell commands, and turns.
- A `flag` tool for every agent, with a skill that tells the agent when to
  use it, so that it can point you at a file with a reason.

### Viewer

- A terminal viewer that lists the session's files by turn, ranked by how
  much the agent did with each, and opens a file at the lines the agent
  touched or shows its diff.
- It opens by itself beside the agent: a pane in tmux, Zellij and WezTerm, a
  window in kitty's tab, and a separate window in Ghostty, Alacritty, GNOME
  Terminal and Windows Terminal. A policy decides when it may open, and the
  human can hide it until the next edit, the next turn or the session's end.

### Installation

- `install.sh` and `install.ps1`, which check the archive's SHA-256.
- `thirdeye install`, `uninstall`, `doctor` and `refresh`, which wire
  thirdeye into each agent's own configuration, and remove exactly what they
  added.
- `thirdeye self update` and `thirdeye self uninstall`.
- systemd user units on Linux; on Windows, the hook starts the daemon itself.

### Platforms

- Linux, with or without systemd, and WSL 2.
- Windows 10, for Claude Code in Windows Terminal, Zellij and WezTerm.
