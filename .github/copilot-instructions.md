# Copilot instructions

Read [AGENTS.md](../AGENTS.md) at the repository root before suggesting or
making changes. It is the single source of truth for every AI coding agent
in this repo. The rules that matter most:

1. **Never delete the user's files directly.** Removing anything the user
   picked goes through the cleanup queue, which moves items to the Trash
   (Mac) or Recycle Bin (Windows). Don't add a new path that calls
   `FileManager.removeItem`, `unlink`, `Directory.Delete` or `File.Delete`
   on user files; the only exceptions are the ones AGENTS.md documents.
   (The app tidying its own cache files is fine.)
2. **No networking.** Nothing calls the network except the opt-in Sparkle
   update check in `Sources/DiskMapApp/Updates.swift`. Don't add analytics,
   crash reporters or any SDK that phones home.
3. **The protected-locations list** in `CleanupQueue.swift` (and
   `windows/src/DiskMap.Core/CleanupQueue.cs`) is the last line of defence.
   Any change to it is called out explicitly in the pull request.
4. **No SwiftUI or AppKit imports in `Sources/DiskMapCore/`**, and no
   force-unwraps there outside tests.
5. Run `scripts/test.sh` (Mac) or `dotnet test windows\DiskMap.Win.slnx`
   (Windows) and add a test for anything new.

Pull requests made with AI help follow [AI_POLICY.md](../AI_POLICY.md).
