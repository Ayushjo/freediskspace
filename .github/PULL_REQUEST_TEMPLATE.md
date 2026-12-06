<!--
Thanks for the pull request. Please link the issue it closes: changes
that weren't agreed in an issue first may be closed (see CONTRIBUTING.md).
Write the description yourself, in your own words.
-->

## What and why

<!-- What does this change, and why? Link the issue: "Closes #123". -->

## How I tested it

<!-- Commands you ran, and what you checked by hand in the app. -->

- [ ] `scripts/test.sh` passes (Mac), or `dotnet test windows\DiskMap.Win.slnx` passes (Windows)
- [ ] I added or updated tests for this change

## Safety review

These are the promises in [AGENTS.md](../AGENTS.md). Tick each one, or explain below.

- [ ] No new way to delete or move the user's files. Removal still goes only through the cleanup queue and the Trash or Recycle Bin.
- [ ] No new network calls, SDKs or telemetry. Nothing leaves the computer.
- [ ] The protected-locations list in `CleanupQueue` is unchanged. *(If you changed it, say exactly what and why here.)*
- [ ] No SwiftUI or AppKit imports in `Sources/DiskMapCore/`

## AI use

<!-- See AI_POLICY.md. Disclosure doesn't count against you. -->

- [ ] No AI tools were used
- [ ] AI tools were used: <!-- which ones, and for what --> and I have read, understood and tested every line
