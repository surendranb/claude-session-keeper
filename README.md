# claude-session-keeper

Snapshot every running [Claude Code](https://docs.claude.com/en/docs/claude-code) (`claude`) CLI session across your terminal tabs to a JSONL file, then re-open them in new Terminal.app or iTerm2 tabs/windows with `claude --resume`.

Browser-style "restore my tabs" — for Claude Code on macOS.

## Why

When you quit Terminal or iTerm with multiple Claude Code conversations running, the processes die — but the transcripts are still on disk under `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl`, and Claude Code can resume any of them with `claude --resume <session-id>`.

This tool finds the session id of every running `claude` you have open, captures it (plus useful metadata so you can decide what to restore), and re-launches them.

## Requirements

- macOS (uses `lsof`, `osascript`, `stat -f %B`)
- Python 3.9+ (stock `python3` on recent macOS works)
- Claude Code installed (the `claude` CLI on `PATH`)
- Terminal.app or iTerm2

## Install

```sh
git clone https://github.com/surendranb/claude-session-keeper.git
cd claude-session-keeper
mkdir -p ~/.claude/bin
cp claude-session-save claude-session-list claude-session-restore ~/.claude/bin/
chmod +x ~/.claude/bin/claude-session-*
echo 'export PATH="$HOME/.claude/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

## Usage

Before quitting your terminal:

```sh
claude-session-save
```

Finds every running `claude` CLI process, resolves its session id, and writes a snapshot to `~/.claude/saved-sessions/<timestamp>.jsonl`, with `latest.jsonl` symlinked to it.

After re-opening your terminal, list and restore:

```sh
claude-session-list                       # show what's in latest.jsonl
claude-session-list -f                    # full detail per session
claude-session-list -a                    # every snapshot ever taken

claude-session-restore                    # restore all (tabs in one window)
claude-session-restore -w                 # one new window per session
claude-session-restore -i                 # interactive picker
claude-session-restore 1 4 7              # restore by 1-based index
claude-session-restore 5779 31036         # restore by session-id prefix
claude-session-restore -n 1 4             # -n for dry-run
```

## What's captured per session

Each line of the snapshot is a JSON object with:

| field | what it is |
|---|---|
| `cwd` | working directory of the claude process |
| `session_id` | UUID matching the session jsonl filename |
| `pid` | process id at snapshot time |
| `resumed` | true if launched via `--resume` |
| `started_at` | when the conversation first began (ISO local) |
| `last_active` | timestamp of the most recent entry |
| `duration` | wall-clock span of the conversation, e.g. `6d 21h` |
| `turns` | count of real user prompts (excludes tool results) |
| `title` | first user message, sanitised + truncated |
| `last_prompt` | most recent user message |
| `git_branch` | last `gitBranch` recorded in the jsonl |
| `model` | most recent assistant model used |
| `permission_mode` | most recent `permissionMode` |
| `size_bytes` | session jsonl size on disk |

Sample list output:

```
[3] /Users/me/code/marketing-os
    5779c1ed…  •  79 turns  •  started 12d ago  •  last 5d ago  •  ~6d 21h  •  branch: main
    Title: I've a very important project for you. There are two different directories...
    Last:  what branch are we in?
```

## How it identifies sessions

For each `claude` CLI process (`argv[0] == "claude"` — naturally excludes the Claude.app desktop helpers):

1. Reads its working directory via `lsof -p <pid> -a -d cwd`.
2. If launched as `claude --resume <uuid>`, that's the session id.
3. Otherwise picks the `.jsonl` in `~/.claude/projects/<encoded-cwd>/` whose creation time (`stat -f %B`) is closest to the process's start time. Reliable for both bare `claude` and `claude --continue`, and disambiguates multiple tabs sharing one cwd.

Encoding for the project dir: every `/` in the cwd becomes `-` (so `/Users/foo/proj` maps to `~/.claude/projects/-Users-foo-proj/`).

## Permissions

The first time `claude-session-restore` opens a Terminal tab, macOS will prompt to grant **Terminal → System Events** Automation access (needed for ⌘T to spawn a new tab). Approve it in System Settings → Privacy & Security → Automation.

iTerm2 uses its own scripting API and doesn't need the System Events shortcut.

## Caveats

- **Run `save` while sessions are still alive.** Once you quit the terminal app, the processes are gone and the cwd↔session pairing can no longer be reconstructed from disk alone.
- **macOS only.** The session-discovery logic relies on macOS-specific `lsof`, `ps lstart`, and `stat -f %B`. AppleScript paths only target Terminal.app and iTerm2.
- The snapshot isn't auto-updated when sessions advance — re-run `save` whenever you want a fresh picture.
- The session that runs `save` is itself in the snapshot; if you blanket-restore later, it'll re-resume the conversation that ran `save`. Exclude it with index/prefix args if you don't want that.

## Files

- `claude-session-save` — snapshot live sessions to `~/.claude/saved-sessions/<ts>.jsonl`
- `claude-session-list` — pretty-print a snapshot
- `claude-session-restore` — re-open snapshot rows in new Terminal/iTerm tabs

## License

MIT. See [LICENSE](LICENSE).
