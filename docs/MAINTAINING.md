# Maintaining freedisk.space

How issues, pull requests, security reports and releases flow through the
project. Written for the maintainer and anyone helping triage.

## Where things come in

| What | Where | Who responds |
| --- | --- | --- |
| Bug | Issue (bug form) | Triage within a week |
| Something deleted or moved that shouldn't have been, or network traffic | Private security advisory ([SECURITY.md](../SECURITY.md)) | Acknowledge within 3 days |
| Question, "how do I…" | Discussions › Q&A | When there's time |
| Idea or feature | Discussions › Ideas, then an issue once it's agreed | Agree or decline before anyone writes code |
| Pull request | Linked to an agreed issue | Review within a week |

Blank issues are off, so every issue arrives through a form.

## Triage

New issues get `needs triage`. For each one:

1. **Is it a security or data-loss problem?** Move it out of public view: ask the reporter to use a private advisory, and hide or lock the thread if it gives away details.
2. **Can it be reproduced?** If not, add `needs repro` and ask for steps. Close after 14 days with no reply.
3. **Label it:** a platform (`mac`, `windows`, `cli`), a type (`bug`, `enhancement`, `documentation`) and, if it touches deletion, protected paths or networking, `safety`.
4. **Decide.** Accept (remove `needs triage`), mark `duplicate`, or close as `wontfix` with one sentence on why. Feature requests that break the project's promises (see CONTRIBUTING.md) are declined politely and quickly.
5. Small, well-understood tasks get `good first issue`.

## Reviewing pull requests

- No linked, agreed issue for a feature? Ask for one before reviewing the code.
- Read the safety review in the template. Anything touching `CleanupQueue`, the protected-locations list, `TimeMachineSnapshotRemoval`, `Updates.swift`, `scripts/` or `.github/` gets a line-by-line read (CODEOWNERS requests it automatically).
- Check the AI use section against [AI_POLICY.md](../AI_POLICY.md). Unattended agent pull requests and model-written descriptions are closed with a link to the policy.
- CI must be green. `main` only changes through pull requests.
- Merge, and let GitHub delete the branch.

## Dependencies

Dependabot opens grouped pull requests weekly (actions, Swift, NuGet), each at least 7 days after the release it proposes. Read the changelog of anything that runs during the build or ships in the app before merging. Security updates arrive as soon as an advisory is published.

## Security reports

1. Acknowledge in the private advisory within 3 days.
2. Reproduce on a real machine. Ask for a reproduction if there isn't one (AI-written reports without one are closed).
3. Fix on a private fork from the advisory, with a test that fails before the fix.
4. Release, then publish the advisory with credit to the reporter.

## Releases

See [RELEASING.md](RELEASING.md) for the build. The flow around it:

1. Bump `VERSION` in a pull request, with the release notes in the description.
2. Merge, tag `vX.Y.Z` from `main` (tags matching `v*` can't be moved or deleted).
3. Build on a clean checkout of the tag, upload the DMG and the Windows exe, and include their SHA-256 checksums in the release notes.
4. Write the release notes for users: what changed for them, in plain words, safety changes first.

## Housekeeping

- Keep screenshots, logs and scratch scripts out of the repo (`.gitignore` blocks the usual ones at the root).
- Commit with your GitHub noreply address (Settings › Emails) so a personal address isn't published in the history.
