# Running the Windows 1.26.70 build

1. Open the repository's **Actions** tab.
2. Select **Try LeviLamina 1.26.70 build**.
3. Choose **Run workflow** on the `main` branch.

The workflow first checks the official `LiteLDev/bedrock-runtime-data` releases for both stable 1.26.70 Windows x64 runtime-data packages. If either package is missing, it stops before the compile step and reports which package is unavailable.

When both packages exist, it checks out upstream LeviLamina `v26.60.14`, applies the protocol 2259 patch, substitutes the new client/server runtime-data package pins, and attempts separate Windows x64 Release builds. Successful binaries are uploaded as separate Actions artifacts.

This workflow is a build harness, not a verified port. A successful compile must still be followed by runtime startup/injection tests against the matching client and server before anyone distributes the DLLs.
