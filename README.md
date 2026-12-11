# Levilamina-update-
Chatgpt

## LeviLamina 1.26.70 port workspace

This repository is being used to track a work-in-progress port from LeviLamina 26.60.14 to Minecraft Bedrock 1.26.70.

The first tracked source delta changes the Bedrock network protocol to 2259. This is only one compatibility adjustment; the client and server runtime-data pins and generated bindings still need the matching 1.26.70 inputs. A daily GitHub Actions watcher checks for the official 1.26.70 runtime data and generated headers. It automatically starts separate Windows client/server builds once all prerequisites are met.

See [PORTING_STATUS.md](PORTING_STATUS.md) for current blockers and [BUILD_ON_WINDOWS.md](BUILD_ON_WINDOWS.md) for how to run and monitor the workflow.

**This is not a completed build. Do not install or distribute it as a 1.26.70 release.**

Upstream source: https://github.com/LiteLDev/LeviLamina

> Repository scope: this is currently a small port-tracking/patch repository. The complete 26.60.14 source archive has not been mirrored here; only the changed version template, patch, and porting notes are committed so far.
