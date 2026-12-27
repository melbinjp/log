---
title: Hookless shadow-Git checkpoints without touching git log
description: A Rust daemon watches repositories with notify and writes shadow Git snapshots into refs/checkpoints/* using an isolated GIT_INDEX_FILE.
date: 2026-12-27
slug: hookless-shadow-git-checkpoints
---
Coding tools, editors, and shell scripts often edit files outside any single agent hook loop.
Saving progress with normal Git commits clutters `git log`, and running `git add` in the background collides with `.git/index.lock` whenever a developer runs Git at the same time.

To separate automatic recovery points from normal Git history, I published [checkpoint-daemon](https://github.com/melbinjp/checkpoint-daemon) (`chk` and `chkd`, MIT license, commit [`ab98398`](https://github.com/melbinjp/checkpoint-daemon/commit/ab98398)).

## Isolated shadow snapshots

`chkd` watches registered repositories through the OS filesystem watcher (`notify`), debounces edits, and writes deduplicated tree snapshots under `refs/checkpoints/*` (or per-worktree `refs/checkpoints/wt-<slug>/*`).

Instead of touching `.git/index`, `src/git_shadow.rs` allocates a temporary `GIT_INDEX_FILE` inside `.git`, clears it with `git read-tree --empty`, and populates it via `git update-index --add --replace -z --stdin`.
It then writes a tree and commit object under `refs/checkpoints/*` and deletes the temporary index.
`HEAD`, staged user changes, and `git log` do not change.

Alongside the shadow refs, the tool atomically writes `.checkpoints/STATE.md` (capped under 4 KB) with the last verified working ref, failed verification attempts, and rollback commands.
Opting a repository in with `chk watch <repo_dir>` appends `.checkpoints/` to local `.git/info/exclude` instead of editing tracked `.gitignore`, so `git status` stays clean.

## Tested safety boundaries

Four failure modes are covered directly in `tests/integration.rs` and `src/redact.rs`:

1. **Symlinks and Windows junctions:** `is_safe_regular_file` walks every path component with `symlink_metadata`, rejects symlinks and Windows `FILE_ATTRIBUTE_REPARSE_POINT` directories, and checks that the canonical path stays inside the repository. `windows_junction_to_secrets_dir_is_never_snapshotted` creates an `mklink /J` junction to `secrets/` and confirms nothing behind it enters the snapshot tree.
2. **Sensitive paths and secret redaction:** `src/redact.rs` skips `.env*`, `secrets/`, and key files while still snapshotting benign files such as `.env.example` and `design/tokens.json`. Before writing `STATE.md` or shadow commit messages, `redact_secrets` scrubs tokens, PEM blocks, database URIs, and key-value secrets.
3. **Rollback ref validation:** `rollback_ref_validation_blocks_option_injection_and_non_checkpoint_refs` verifies that `validate_checkpoint_ref` rejects option flags (`--delete`), normal branches (`main`, `HEAD`), and traversal paths (`refs/checkpoints/../heads/main`).
4. **Dry-run rollback by default:** `chk rollback . --last-working` prints a dry-run diff without modifying files; `--apply` saves a safety backup ref before restoring the target tree.

## Measured local numbers and the Windows tradeoff

Measured on Windows (NT 10.0.26300.0, AMD64, Intel Core Ultra 5 125H) with `cargo build --release` (`opt-level = 3`, `lto = "thin"`, `strip = true`, `rustc 1.100.1`, `git 2.49.0.windows.1`):

- `chk.exe` release binary size: 2,483,200 bytes (2.37 MB)
- `chkd.exe` release binary size: 1,951,744 bytes (1.86 MB)
- `.checkpoints/STATE.md` size on a 10-file test repository: 1,339 bytes
- `chk snapshot` end-to-end median latency across 5 runs on that 10-file repository: 5,233.3 ms (runs ranged from 4,638.2 ms to 6,138.5 ms)

That 5.2-second Windows latency is the main tradeoff.
Each snapshot spawns child `git.exe` processes (`ls-files`, `read-tree`, `update-index`, `write-tree`, `commit-tree`, `update-ref`), and Windows process startup dominates wall time.
For debounced background snapshots in `chkd`, that delay is acceptable, while manual `chk snapshot` calls feel slow compared to an in-process Git library.

## Reproducing locally

Both Linux and Windows checks pass in CI ([run 52136948477](https://github.com/melbinjp/checkpoint-daemon/actions/runs/52136948477)).
To test locally:

```powershell
cargo test
chk watch .
chk run -C . -- cargo test
chk rollback . --last-working
```
