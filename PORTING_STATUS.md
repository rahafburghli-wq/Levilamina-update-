# LeviLamina 1.26.70 Port — Current Status

**Not release-ready.** The repository contains the first source change, a reproducible protocol patch, and a guarded Windows build workflow.

## Verified facts

- Bedrock 1.26.70 released on December 8, 2026, and uses network protocol 2259.
- Bedrock 1.26.60 uses protocol 2225.
- LiteLDev's BDS catalogue lists Windows server version 1.26.70.3.
- On December 11, 2026, the first 30 releases returned by LiteLDev/bedrock-runtime-data were 26.60-series. No 1.26.70 client or server runtime-data release was present.

## Change made

- `src/common/common/ll/core/Version.h.in`: `TARGET_MC_PROTOCOL_VERSION` changed from 2225 to 2259.
- A clean patch is stored at `patches/protocol-2259.patch`.

## Remaining blocker

The supplied 26.60.14 source still uses:
- Server runtime data: `bedrockdata v26.60.6-server.21`
- Client runtime data: `bedrockdata v26.60.5-client.22`
- Server game dependency in `lip.toml`: `1.26.60`
- Generated `src/**/mc` declarations and memory layouts for 1.26.60.

Changing version strings alone cannot update C++ symbol addresses, class layouts, function signatures, vtables, or call sites. The official HeaderOutput repository is archived and states it was replaced by a private header-generation tool.

## Build workflow

`.github/workflows/try-build-1.26.70.yml` can be run manually from GitHub Actions. It checks for stable 1.26.70 Windows x64 client/server runtime-data packages **and** verifies that the official LeviLamina `main` branch has merged the matching runtime-data pins, protocol 2259, and 1.26.70 dependency metadata. Only then does it build both Windows x64 targets from that updated upstream source.

This extra source check is deliberate: building against new runtime data while retaining 1.26.60 generated C++ headers could produce a DLL that compiles but is binary-incompatible. The workflow must stop rather than create a misleading artifact.

## Environment limitation

The current build container is Linux and does not have XMake, MSVC 2022, or the Windows SDK. It cannot compile the requested Windows DLLs here. No 1.26.70 DLL has been compiled or tested.

## Release gate

Do not distribute this as a working 1.26.70 LeviLamina build until matching client/server runtime data and generated bindings are integrated, both Windows x64 builds succeed, and both runtime smoke tests pass.
