---
name: sync-fork-build
description: >-
  Sync the pvolkov/lawnchair fork with LawnchairLauncher upstream, summarize
  new commits, and optionally build a nightly APK with local PRs on
  local/build-with-prs. Use when the user asks to sync the fork, update from
  upstream/original, list what's new, or build an APK with their PRs and a
  fresh base (Russian or English: синхронизируй форк, что нового, собери apk).
---

# Sync fork + changelog (+ optional nightly APK)

## Remotes and branches

| Remote / branch | Role |
|---|---|
| `upstream` | `https://github.com/LawnchairLauncher/lawnchair.git` |
| `origin` | `https://github.com/pvolkov/lawnchair.git` (fork) |
| `16-dev` | clean tracking of `upstream/16-dev` |
| `local/clean-16-dev` | clean mirror of upstream tip |
| `local/build-with-prs` | upstream + user's PR stack (default build branch) |

If `upstream` is missing: `git remote add upstream https://github.com/LawnchairLauncher/lawnchair.git`

## Modes

Infer from the user message:

1. **Sync only** — sync + Russian summary of what's new (no APK).
2. **Sync + build** — sync, summary, then nightly APK.
3. **Build only** — if already synced / user only asks for APK: build from current `local/build-with-prs`.

Phrases like «синхронизируй… и собери apk» → mode 2.

## Shell notes (Windows)

- Shell is **PowerShell**: chain with `;`, not `&&`.
- Multi-branch `git push origin A B C` may need Smart Mode approval — retry with the approval flag if blocked.
- Do **not** commit or push the user's unrelated WIP unless they ask.

## Sync workflow

Copy and track:

```
Progress:
- [ ] Fetch
- [ ] Stash WIP if needed
- [ ] FF 16-dev + local/clean-16-dev
- [ ] Merge upstream into local/build-with-prs
- [ ] Submodule update if needed
- [ ] Restore stash
- [ ] Push origin
- [ ] Summarize (RU)
- [ ] Build APK (if requested)
```

### 1. Fetch and inspect

```powershell
git fetch upstream; git fetch origin
git branch --show-current
git status -sb
git rev-list --left-right --count 16-dev...upstream/16-dev
git log --oneline HEAD..upstream/16-dev
git log --format="%h %s%n%b---" HEAD..upstream/16-dev
git diff --stat <old-upstream-tip>..upstream/16-dev
```

If already at tip and sync-only: say so briefly and stop (unless build was requested).

### 2. Protect local WIP

If `git status` shows modified/untracked that would block checkout/merge:

```powershell
git stash push -m "wip before upstream sync"
```

Pop after merge. Resolve conflicts carefully; keep fork-specific About/updater changes.

### 3. Update branches

```powershell
git checkout 16-dev
git merge --ff-only upstream/16-dev

git checkout local/clean-16-dev
git merge --ff-only upstream/16-dev

git checkout local/build-with-prs
git merge upstream/16-dev -m "Merge branch '16-dev' of LawnchairLauncher/lawnchair into local/build-with-prs"
```

- Prefer `--ff-only` for clean branches.
- On merge conflicts in `local/build-with-prs`: resolve keeping both upstream fixes and local PR behavior; then `git add` + commit the merge.
- If `platform_frameworks_libs_systemui` (or other submodules) changed:

```powershell
git submodule update --init --recursive
```

### 4. Push fork

```powershell
git push origin 16-dev local/clean-16-dev local/build-with-prs
```

Verify: `git rev-list --left-right --count 16-dev...upstream/16-dev` → `0 0`.

### 5. Summarize in Russian

Group commits (skip pure noise if many):

- **Фичи**
- **Фиксы / стабильность**
- **Deps / i18n**

Keep it pointed: PR numbers, one line each. Mention conflict resolutions only if non-trivial.

## Build workflow

Branch: **`local/build-with-prs`** (must include latest upstream merge).

```powershell
git branch --show-current
git rev-parse --short HEAD
git status -sb
.\gradlew.bat assembleLawnWithQuickstepNightlyRelease --no-daemon
```

- Long build: run in background; await `BUILD SUCCESSFUL|BUILD FAILED`.
- Corrupted Kotlin incremental cache (`lookups.tab_i`): delete `build\kotlin` and rebuild.
- Config-cache / Develocity plugin resolve flakes: retry once; fix `providers.exec` (not raw `.execute`) for git in `build.gradle`.

### APK output

```
build\outputs\apk\lawnWithQuickstepNightly\release\Lawnchair.16.Dev.(<shortsha>).nightly.release.apk
```

Report: full path, size (~MB), `applicationId` (`app.lawnchair.nightly`), `versionName`, HEAD short SHA.

## Local About updater (fork behavior)

Local/fork nightlies (version **without** `#CI`):

- Compare embedded `BuildConfig.UPSTREAM_BASE_HASH` to upstream `16-dev` via GitHub compare.
- Button **«Просмотр изменений»** when ahead; **«Нет доступных изменений»** when current.
- **Do not** download official Lawnchair nightly (would wipe local PRs).

CI builds with `#<run>` keep the official download path.

Do not revert this unless the user asks.
