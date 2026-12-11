# Running the Windows 1.26.70 build

1. Open the repository's **Actions** tab.
2. Select **Try LeviLamina 1.26.70 build**.
3. Choose **Run workflow** on the `main` branch.

The workflow first checks the official `LiteLDev/bedrock-runtime-data` releases for both stable 1.26.70 Windows x64 runtime-data packages. It also checks the official `LiteLDev/LeviLamina` `main` branch for the matching 1.26.70 runtime-data pins, protocol 2259, and 1.26.70 package metadata. If any prerequisite is missing, it stops before compiling.

This second check is important: new runtime-data packages without matching generated C++ headers/memory layouts are not enough for binary compatibility.

Once all prerequisites are met, it builds the official upstream source for the Windows x64 client and server and uploads each result as a separate Actions artifact.

A successful compile is still not a release. Runtime startup/injection tests against the matching Minecraft client and BDS server must pass before distributing the DLLs.
