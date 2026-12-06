# AI policy

AI tools are welcome here. The maintainer uses them every day, and much of this project was built with them. The rules below aren't about whether you use AI. They're about who is responsible for what gets submitted: **you are**.

freedisk.space moves people's files to the Trash. A plausible-looking change that nobody understood can cost someone their work, so the bar is the same whether a person or a model typed the code.

## For contributions

1. **Say what you used.** If AI tools helped with a pull request, name them and say roughly what they did ("Claude Code wrote the first draft of the scanner change, I rewrote the tests"). The pull request template asks. Saying yes doesn't count against you; not saying, when it's obvious, does.
2. **Understand every line.** You must be able to explain any part of your change in review without asking the tool. If you can't, the pull request isn't ready.
3. **Test it yourself.** Run the test suite and try the change in the app. "The model says it works" isn't testing.
4. **No autonomous agents.** An agent may help you write code, but a person opens every issue and pull request, and a person answers review comments. Pull requests opened by bots or unattended agents are closed.
5. **Write to people yourself.** Issue reports, pull request descriptions and replies to reviewers are written by you. Using a tool to fix your grammar or translate is fine. Pasting model output as your answer isn't.
6. **Keep it small.** AI makes large changes cheap to produce and expensive to review. Changes that weren't agreed in an issue first, or that touch many unrelated files, may be closed.

## For bug and security reports

- Reproduce the problem yourself on a real machine before reporting it.
- Security reports found or written with AI help must say so, and must include a reproduction you ran. Reports describing code that doesn't exist, behaviour that can't be reproduced, or unreviewed model output are closed without a detailed reply. See [SECURITY.md](SECURITY.md).

## How this project uses AI

So you know what you're reviewing against:

- [AGENTS.md](AGENTS.md) holds the rules every coding agent follows here. [CLAUDE.md](CLAUDE.md) and [.github/copilot-instructions.md](.github/copilot-instructions.md) point to it.
- The safety promises are enforced by tests, not by trusting the agent:
  - `Tests/DiskMapAppTests/NetworkPolicyTests.swift` and `windows/tests/DiskMap.Core.Tests/NetworkPolicyTests.cs` fail if networking appears outside the opt-in update check.
  - `windows/tests/DiskMap.Core.Tests/PermanentDeleteTests.cs` fails if permanent deletion appears outside its one documented exception.
  - `Tests/DiskMapCoreTests/TimeMachineSnapshotRemovalTests.swift` fails if snapshot deletion appears anywhere else.
- Every change, AI-assisted or not, is reviewed by the maintainer before it's merged, and changes to deletion, the protected-locations list, networking or CI need the maintainer's approval (see [.github/CODEOWNERS](.github/CODEOWNERS)).

## What happens if these rules aren't followed

The pull request or issue is closed, usually with a link to this page. Repeated low-effort, unreviewed submissions may lead to being blocked from the repository.

This policy borrows from the AI policies of [Ghostty](https://github.com/ghostty-org/ghostty), [Zed](https://github.com/zed-industries/zed), [uv](https://github.com/astral-sh/uv) and [curl](https://github.com/curl/curl).
