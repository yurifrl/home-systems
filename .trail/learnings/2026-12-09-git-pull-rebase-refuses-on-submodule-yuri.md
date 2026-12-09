---
title: git pull --rebase refuses on submodule-bump commits while submodule recursion is on
author: Yuri
date: 2026-12-09
branch: main
id: l-ac707e2d
scope: repo
status: active
src: agent
---

## Decided
- This superproject sets repo-local `submodule.recurse=false`, with `fetch.recurseSubmodules=true` to keep prefetching submodule refs.
- Reason: with recursion on, `git pull --rebase` dies with "cannot rebase with locally recorded submodule modifications" whenever any local-only commit changes a submodule pointer — routine here, since submodule bumps under `.submodules/` are normal commits in this repo. The guard lives in git-pull only (`submodule_touches_in_range` over the rebase range); plain `git fetch` + `git rebase` never had it.

In the code:
- `.git/config`: `submodule.recurse=false`, `fetch.recurseSubmodules=true` (global `submodule.recurse=true` stays).
- Typical trigger commit: bump of `.submodules/nixos` (e.g. fbe9664c).

## Tried and ruled out
- Committing the submodule bump first, then pulling with a perfectly clean tree: still dies — the guard inspects the commit range, not worktree state.
- One-off `git pull --rebase --no-recurse-submodules`: works once, error returns on the next submodule-bump pull.

## Watch out
- After a rebase that moves a submodule pointer, update submodules explicitly (`git submodule update --init` or via nostos); pull no longer does it.
- `git checkout`/`git switch` no longer auto-update submodule worktrees in this repo — submodule states (e.g. nixos pinned on a branch) now only change when asked.
