# Security policy

freedisk.space reads your whole disk and can move files to the Trash. People trust it with that, so security reports get priority over everything else.

## Report a vulnerability privately

Use GitHub's private reporting: **[Report a vulnerability](https://github.com/freediskspace/freediskspace/security/advisories/new)** (the Security tab, then "Report a vulnerability").

Please don't open a public issue, discussion or pull request for a security problem until a fix is released.

A good report has:

- the app version (from the About window, or the release you downloaded) and your macOS or Windows version
- the steps to reproduce it, starting from a fresh install if you can
- what happened, and what you expected to happen
- for a deletion problem, the exact path involved and how it got into the cleanup basket

## What happens next

This is a project with one maintainer, so these are targets, not guarantees:

| Step | Target |
| --- | --- |
| Acknowledge your report | within 3 days |
| Confirm or rule it out | within 7 days |
| Release a fix for a confirmed issue that can lose data | as fast as possible, usually within 14 days |

You'll get credit in the advisory and the release notes unless you'd rather not. There is no bug bounty.

## Supported versions

Only the latest release gets security fixes. Older versions are not patched. Update to the [latest release](https://github.com/freediskspace/freediskspace/releases/latest).

## What's in scope

The app makes three promises. Breaking any of them is a security issue:

1. **Nothing is deleted without your say.** Everything removed goes through the cleanup queue and moves to the Trash (Recycle Bin on Windows). In scope: any way to delete or move a file the user didn't confirm; any way to stage a protected location such as `/System` or `C:\Windows`; a symlink, hard link, mount point or race (a path that changes between review and commit) that makes cleanup touch something other than what the user saw; the two documented exceptions (Time Machine local snapshots on Mac, oversized regenerable folders on Windows) acting outside their limits.
2. **Nothing leaves your computer.** Scans, cleanup and history are offline. In scope: any network request other than the opt-in Sparkle update check; anything that sends file names, paths or scan data anywhere.
3. **What you download is what was built.** In scope: an update that installs without a valid Sparkle signature; a way to make the app load code or plugins it shouldn't; release files that don't match their published checksums.

Also in scope: privilege escalation through the app, and crashes that an attacker can trigger with crafted files or folder names when that leads to one of the problems above.

## Out of scope

- Problems that need someone to already control your user account or have admin rights
- The app not being notarized (Mac) or code signed (Windows) yet. That's known and stated in the README.
- Denial of service from scanning an enormous or deliberately pathological folder, unless it leads to data loss
- Reports about the website ([freedisk.space](https://www.freedisk.space)) that don't affect the app. Those can be a normal issue.
- Missing best-practice headers or settings without a demonstrated impact

## Reports written with AI tools

You're welcome to use AI tools to find or describe a problem, but **verify it yourself before you send it**. Include a reproduction you ran on a real machine. Reports that describe code that doesn't exist, can't be reproduced, or are clearly unreviewed model output will be closed without a detailed reply. See [AI_POLICY.md](AI_POLICY.md).
