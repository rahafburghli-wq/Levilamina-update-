# Running and monitoring the Windows 1.26.70 build

The workflow checks automatically every day at 12:17 UTC, when the relevant port files change, and when manually dispatched.

To run it manually:

1. Open the repository's **Actions** tab.
2. Select **LeviLamina 1.26.70 compatibility watcher and Windows build**.
3. Choose **Run workflow** on the `main` branch.

The preflight checks:
- Stable Windows x64 client and server runtime-data releases for 1.26.70.
- Matching client and server runtime-data pins in official LeviLamina.
- Protocol constant 2259 and 1.26.70 game dependency metadata.
- Changed generated shared, client, and server Bedrock headers since the 26.60.14 base tag.

When any prerequisite is missing, the run succeeds as a watcher check and skips the Windows builds. When every check passes, it builds the official upstream source in separate Windows x64 client and server jobs and uploads the build outputs as separate artifacts.

A successful compile is still not a release. Runtime startup/injection tests against the matching Minecraft client and BDS server must pass before distributing the DLLs.
