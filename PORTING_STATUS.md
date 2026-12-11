# LeviLamina 1.26.70 Port — Stage 1 Status

This workspace is based on LeviLamina 26.60.14. It is **not a compiled or release-ready build**.

## Verified target facts

- Minecraft Bedrock 1.26.70 uses network protocol 2259 (1.26.60 used 2225).
- LiteLDev's BDS version catalog lists Windows/server version 1.26.70.3.

## Applied source change

- `src/common/common/ll/core/Version.h.in`: `TARGET_MC_PROTOCOL_VERSION` changed from `2225` to `2259`.
- The changed file is included in this repository at `src/common/common/ll/core/Version.h.in`.

## Remaining version-specific work

The supplied 26.60.14 source archive still pins old game runtime data:

- Server `bedrockdata`: `v26.60.6-server.21`
- Client `bedrockdata`: `v26.60.5-client.22`
- `lip.toml` server game dependency: `1.26.60`
- `lip.toml` runtime data dependencies: 26.60 packages

The supplied source contains generated 26.60 Bedrock C++ headers and bindings, not 1.26.70 runtime data or headers. The upstream HeaderOutput repository states it is archived and that a private header-generation tool replaced it. Those bindings cannot safely be recreated by changing version strings.

## Build requirements

The documented Windows build uses Windows x64, XMake 3.0+, LLVM/clang-cl, MSVC 2022+ and the Windows SDK. No Windows build has been attempted or passed in this workspace.

## Next steps

1. Obtain or generate `bedrock-runtime-data` for Minecraft 1.26.70.3 server and the matching Minecraft for Windows 1.26.70 client build, including generated headers/symbol metadata.
2. Update both `bedrockdata` xmake pins and `lip.toml` dependencies to the exact generated package versions.
3. Compare/regenerate affected `src/**/mc` bindings, resolve compiler/ABI changes, then build both target types on Windows x64.
4. Run tests and smoke-test injection/startup on both client and server before publishing.

Do not distribute this stage as a 1.26.70 LeviLamina release. The dependency pins intentionally remain at 26.60 until the correct 1.26.70 runtime packages exist.
