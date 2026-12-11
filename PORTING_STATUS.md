# LeviLamina 1.26.70 Port — Current Status

**Not release-ready.** The repository contains the first source change and a Windows GitHub Actions build workflow that will look for the missing 1.26.70 runtime-data packages.

## Verified facts

- Bedrock 1.26.70 released on December 8, 2026, and uses network protocol 2259.
- Bedrock 1.26.60 uses protocol 2225.
- LiteLDev's BDS catalog lists Windows server version 1.26.70.3.
- On December 11, 2026, the first 30 releases returned by LiteLDev/bedrock-runtime-data were still 26.60-series. No 1.26.70 client or server runtime-data release was available in that set.

## Change made

- `src/common/common/ll/core/Version.h.in`: `TARGET_MC_PROTOCOL_VERSION` changed from 2225 to 2259.
- A clean patch is stored at `patches/protocol-2259.patch`.

## Remaining blocker

The supplied 26.60.14 source still uses:
- Server runtime data: `bedrockdata v26.60.6-server.21`
- Client runtime data: `bedrockdata v26.60.5-client.22`
- Server game dependency in `lip.toml`: `1.26.60`
- Generated `src/**/mc` declarations and memory layouts for 1.26.60.

Changing version strings alone cannot update the C++ symbol addresses, class layouts, function signatures, vtables, or call sites. The official HeaderOutput repository is archived and states that it was replaced by a private header-generation tool.

## Build workflow

`.github/workflows/try-build-1.26.70.yml` can be run manually from GitHub Actions. It first checks for both 1.26.70 runtime-data releases, then checks out the exact upstream 26.60.14 source, applies the protocol patch, updates the pins, and attempts Windows x64 client and server release builds.

At present, the workflow is expected to stop at the prerequisite check because the matching runtime-data packages have not been published. When both packages appear, it will attempt the build and upload each side as an Actions artifact.

## Environment limitation

The current build container is Linux and does not have XMake, MSVC 2022, or the Windows SDK. It cannot compile the requested Windows DLLs here. No 1.26.70 DLL has been compiled or tested.

## Release gate

Do not distribute this as a working 1.26.70 LeviLamina build until matching client/server runtime data and generated bindings are integrated, both Windows x64 builds succeed, and both runtime smoke tests pass.
