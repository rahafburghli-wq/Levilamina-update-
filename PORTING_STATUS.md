# LeviLamina 1.26.70 Port — Current Status

**Not release-ready.** The repository contains the initial protocol patch, a Windows build workflow, and a daily compatibility watcher.

## Verified target facts

- Bedrock 1.26.70 uses network protocol 2259; Bedrock 1.26.60 used 2225.
- LiteLDev's BDS version catalogue lists server build 1.26.70.3.
- The official runtime-data releases currently remain on 26.60-series client/server packages.

## Changes in this repository

- `patches/protocol-2259.patch` changes `TARGET_MC_PROTOCOL_VERSION` from 2225 to 2259.
- `.github/workflows/try-build-1.26.70.yml` checks official runtime-data packages, official source pins, protocol number, and generated-header changes.
- The workflow runs manually, on relevant pushes, and daily at 12:17 UTC.
- Windows client and server builds start only after all preflight checks pass.

## First successful preflight run

- GitHub Actions runs: [run #2](https://github.com/rahafburghli-wq/Levilamina-update-/actions/runs/48793686646), [run #3](https://github.com/rahafburghli-wq/Levilamina-update-/actions/runs/48793854855), and [run #4](https://github.com/rahafburghli-wq/Levilamina-update-/actions/runs/48794146304)
- All three preflight jobs: success
- All three Windows build matrices: safely skipped because prerequisites were not satisfied

The workflow reported:
1. No stable 1.26.70 Windows x64 server runtime-data package is published.
2. No stable 1.26.70 Windows x64 client runtime-data package is published.
3. Official LeviLamina main still uses protocol 2225.
4. Official LeviLamina main still pins the BDS package to 1.26.60.
5. `lip.toml` still has 26.60 dependencies.
6. No changed generated shared, client, or server Bedrock headers were detected since the 26.60.14 base tag.

The current official upstream source commit detected by the run was `497c0cb1d21bfadb6d13aeff3028ed828fbea0f5`.

## Why the old headers cannot be reused

The supplied 26.60.14 source contains thousands of generated Bedrock declarations, function signatures, vtables, and layout definitions. Changing a version string or protocol number does not update the native engine ABI. Building against 1.26.70 without matching data could produce a loader that crashes or corrupts memory.

The archived public HeaderOutput project says it was replaced by a private header-generation tool. This repository does not contain that replacement tool or the generated 1.26.70 outputs.

## Build environment

The target is Windows x64 client plus server. The hosted workflow uses Windows runners with XMake, LLVM/clang-cl, and MSVC toolchain setup. No 1.26.70 DLL has been compiled or runtime-tested yet.

## Release gate

Do not distribute this as a working 1.26.70 release until matching client/server runtime data and generated bindings are integrated, both Windows x64 builds succeed, and both client/server runtime smoke tests pass.
