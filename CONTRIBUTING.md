# Contributing to freedisk.space

Thanks for wanting to help. freedisk.space is a small project with one maintainer, and it handles people's files, so contributions follow a few rules that keep it safe and keep the maintainer from drowning.

## The short version

1. **Bugs:** open an issue with the bug form. If the bug could delete or move files the user didn't choose, or sends data off the computer, report it privately instead ([SECURITY.md](SECURITY.md)).
2. **Features and behaviour changes:** open an issue or a discussion first and wait until the approach is agreed. Pull requests for features nobody agreed to may be closed, however good the code is.
3. **Small fixes** (typos, docs, an obvious one-line bug fix, a failing test): send a pull request straight away.
4. Read [AGENTS.md](AGENTS.md) before you write code. It's short, and its rules apply to people and AI tools alike.
5. If you used AI tools, follow [AI_POLICY.md](AI_POLICY.md) and say so in the pull request.

## What fits the project

freedisk.space makes promises that some features would break. These won't be accepted:

- Deleting anything outside the cleanup queue, or permanently deleting instead of moving to the Trash (beyond the two exceptions in AGENTS.md)
- Any network call, analytics, crash reporting or account, apart from the opt-in update check
- One-click "scan and clean" that skips the review step
- Ticking anything by default that doesn't rebuild by itself

[docs/PRD.md](docs/PRD.md) describes what the app aims to be, and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) explains why it's built the way it is.

## Set up

**Mac** (macOS 14 or later, Xcode or the Command Line Tools):

```bash
swift build
scripts/test.sh          # not bare `swift test`, see AGENTS.md
swift run DiskMapApp
```

**Windows** (.NET 10 SDK):

```powershell
dotnet build windows\DiskMap.Win.slnx
dotnet test windows\DiskMap.Win.slnx
```

More detail: [SETUP.md](SETUP.md) and [windows/README.md](windows/README.md).

## Pull requests

- **One change per pull request.** Small pull requests get reviewed quickly; big ones wait.
- **Link the issue** it closes.
- **Tests pass and new code has tests.** The Mac suite uses Swift Testing (not XCTest) and prefers small real files over mocks. The Windows suite uses xUnit.
- **Fill in the safety review** in the pull request template. If you touched the protected-locations list in `CleanupQueue.swift` or `CleanupQueue.cs`, say exactly what changed and why.
- **Write the description yourself.** Explain what changed and why in your own words.
- **Commit messages** start with the area, then say what changes for the user in plain words: `windows: a tick box keeps the keyboard focus`, `fix(app): crash on other Macs when the sidebar logo first lays out`.
- Expect review comments. Changes to deletion, scanning or the network policy get a close read.

## Code style

- Swift API Design Guidelines. No force-unwraps in `Sources/DiskMapCore/` outside tests.
- `Sources/DiskMapCore/` has no SwiftUI or AppKit imports. It must work headless.
- New cleanup patterns are data, not code: extend `quick-wins-patterns.json` or `developer-rules.json`.
- User-facing text is plain and short. Say what something is and what removing it costs.

## Licence

By contributing you agree that your contribution is licensed under the [MIT License](LICENSE), like the rest of the project.

## Code of conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
