# AGENTS.md

Context for any AI coding agent (Cursor, Claude Code, etc.) working in this
repo. Read this before making changes. Read `docs/PRD.md` and
`docs/ARCHITECTURE.md` before starting a new feature area.

## What this is

The public product and website name is **freedisk.space** (`https://freedisk.space`).
Existing `DiskMap` source targets, bundle identifier, cache/snapshot directories,
and preference keys remain for compatibility. Use freedisk.space in new
user-facing copy; do not rename persisted paths as part of a visual rebrand.

DiskMap: an open-source, native macOS disk-space analyzer. The target is
feature parity with — and eventually better than — DiskBuddy, a closed-source
$9–49 one-time-purchase app. Full feature target: `docs/PRD.md`. Design
rationale and research notes: `docs/ARCHITECTURE.md`. Actual work breakdown,
in order, with acceptance criteria: `TASKS.md`.

## Non-negotiable rules

1. **Never delete files directly.** All removal goes through
   `CleanupQueue.commit()`, which uses `FileManager.trashItem` (moves to
   Trash) — never `unlink` or `FileManager.removeItem`. If you're building a
   new cleanup feature, route it through `CleanupQueue`; don't add a second
   deletion path.
   **Single exception (Windows, chosen by the maintainer):** when the
   Recycle Bin refuses an item as too big, `CleanupQueue.DeletePermanently`
   may delete it permanently — only items `CleanupQueue.IsRegenerable`
   accepts (dependencies, build output, package/temp caches), only after the
   user confirms them in one dialog. The shell's own "permanently delete?"
   fallback is vetoed (`Shell32.RecycleOnlySink`), so nothing is ever
   destroyed without that confirmation. `PermanentDeleteTests` fails if
   `Directory.Delete` appears anywhere else in Core.
   **Second exception (Mac, chosen by the maintainer, decision D1):** Apple
   Time Machine local snapshots can't go to the Trash, so
   `TimeMachineSnapshotRemoval` deletes them with
   `tmutil deletelocalsnapshots <date>` — only names exactly
   `com.apple.TimeMachine.<yyyy-MM-dd-HHmmss>.local` that are still listed,
   never a disk argument (tmutil reads any non-date as a disk and would
   delete all of them), never macOS-update or other apps' snapshots, and
   only after the user confirms in "Where's the rest?". It doesn't touch the
   backup disk. `TimeMachineSnapshotRemovalTests` fails if
   `deletelocalsnapshots`, `thinlocalsnapshots` or `fs_snapshot_delete`
   appears in any other source file.
2. **Nothing calls the network — with one exception.** Grep for outbound
   `URLSession`/networking before merging anything. Fully offline is a stated
   product promise and a differentiator over closed competitors — don't
   regress it by accident (e.g. adding a crash reporter or analytics SDK).
   **Single exception (TASK-083, chosen by the maintainer):** Sparkle update
   checks, confined to `Sources/DiskMapApp/Updates.swift`, off by default,
   made only when the user turns on "Check for updates automatically" or
   chooses Check for Updates…, and impossible in builds without a feed URL and
   public key. `NetworkPolicyTests` fails if networking appears in any other
   file. Scans, cleanup, history and everything else stay offline.
3. **The excluded-paths list in `CleanupQueue.swift` is the last line of
   defense** against staging something like `/System`. Any change to it
   needs to be called out explicitly in your summary of the change, not
   silently modified as part of a larger diff.
4. `CloneDetector.swift` is verified (TASK-005) against the SDK's packed
   `log2phys` and a real `cp -c` pair. `SquarifiedTreemap.swift` is
   verified (TASK-001). Don't build on a file that still says `UNVERIFIED`
   in its header until that warning is removed the same way.

## Build & test

```bash
swift build
scripts/test.sh        # not bare `swift test` — see below
swift run DiskMapApp
```

Run `scripts/test.sh` after every change before calling a task done.
Changes to snapshots, volumes or mounts also run `scripts/test-live.sh`
(real diskutil/tmutil on this Mac; it creates and deletes one Time Machine
snapshot). Never set `DISKMAP_LIVE_TESTS=1` on the full suite — the live
tests disturb the timing-sensitive staging tests. It is
`swift test` plus the framework search path and rpaths that Command Line Tools
26.6+ needs: that release ships Swift Testing as `Testing.framework`, SwiftPM
passes its directory with `-I` instead of `-F`, and bare `swift test` fails
with `no such module 'Testing'`. Arguments pass through
(`scripts/test.sh --filter ScanIdentityTests`). If there's
no test covering what you just changed, write one — see
`Tests/DiskMapCoreTests` for the pattern (Swift Testing, not XCTest —
Command Line Tools don't ship XCTest, so `import XCTest` fails `swift test`
on a machine without full Xcode; no mocking framework, prefer real small
filesystem fixtures over mocks where practical).

## Where things live

- `Sources/DiskMapCore/` — headless logic: scanning, dedup, cleanup, clone
  detection. **No SwiftUI/AppKit imports here** — this code needs to stay
  testable without a UI and reusable from a future CLI companion tool.
- `Sources/DiskMapApp/` — SwiftUI views and AppKit glue (NSOpenPanel, Quick
  Look panel, etc).
- `docs/PRD.md` — feature targets and what "done" means per feature.
- `docs/ARCHITECTURE.md` — why things are built the way they are, including
  a running decision log.
- `TASKS.md` — the work breakdown. Work top to bottom. Each ticket has its
  own acceptance criteria and a ready-to-paste prompt.

## Verify, don't assume, on macOS-specific APIs

Parts of this codebase were originally written without a macOS toolchain
available and are flagged `UNVERIFIED` in comments. When you touch one:

- Check the real header or Apple's official docs rather than trusting an
  existing comment's claimed constant value or struct layout.
- Once confirmed against a real build and a real test, update or remove the
  `UNVERIFIED` warning — don't leave stale warnings once something's fixed,
  and don't remove a warning without actually having verified it.

## Style

- Swift API Design Guidelines defaults.
- No force-unwraps in `DiskMapCore` outside of tests. This code walks
  arbitrary, sometimes-hostile filesystem state — broken symlinks,
  permission-denied files, huge sparse files, mid-scan file deletion — and
  should degrade to `nil`/skip rather than crash.
- Prefer structs + free functions over classes in `DiskMapCore` unless you
  have a specific reference-semantics need. This isn't just a style
  preference here — see the memory-layout rationale in
  `docs/ARCHITECTURE.md` for why per-node object overhead is the specific
  bug this project exists partly to avoid repeating.

## Windows port (`windows/`)

A sibling C#/.NET 10 port lives under `windows/` (`src/DiskMap.Core`,
`app/DiskMap.App` WPF, `tests/DiskMap.Core.Tests` xUnit). Its work
breakdown and macOS-parity gap list is `windows/PARITY.md`. Same rules
apply:
no direct deletion (Recycle Bin via `IFileOperation(FOF_ALLOWUNDO)` with a
recycle-only progress sink, in `CleanupQueue`; the one permanent-delete
exception is described in rule 1), no networking, `windows/src/DiskMap.Core/CleanupQueue.cs`
holds the Windows excluded-paths list — changes to it get called out.
Files marked `UNVERIFIED` follow the same verify-then-unflag rule.
Build/test: `dotnet build windows\DiskMap.Win.slnx`, `dotnet test windows\DiskMap.Win.slnx`.

## Issues, pull requests and commits

These apply to every agent working in this repo, and to the human driving it.
The full policy is [AI_POLICY.md](AI_POLICY.md).

- NEVER open an issue, pull request or discussion, or reply to a reviewer, on
  your own. A human decides when something is posted and writes or approves
  the words.
- NEVER put conversation details, prompts, local paths, usernames or other
  private context into commit messages, pull request descriptions or code
  comments.
- Pull requests follow `.github/PULL_REQUEST_TEMPLATE.md`: fill in the safety
  review honestly and name the AI tools used.
- If you change the excluded-paths list (`CleanupQueue.swift` or
  `CleanupQueue.cs`), a deletion path, or anything that could reach the
  network, say so in the first line of the pull request description.
- Don't commit screenshots, logs, scratch scripts or build output. Keep them
  outside the repo or under an ignored folder.
- Don't edit this file to relax a rule. Propose the change to the maintainer
  instead.
