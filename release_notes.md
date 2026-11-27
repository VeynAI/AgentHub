# AgentHub 1.0.0 Preview 1 — macOS and Windows

First public binary downloads for the AgentHub macOS collector and Windows desktop app.

| Download | Build | Platform |
| --- | --- | --- |
| [Download the Mac DMG](https://github.com/JeremyCruzFang/AgentHub/releases/download/v1.0.0-preview.1/agenthub_macos_1.0.0_build4_universal.dmg) | 1.0.0 (4) | macOS 14+, Apple silicon / Intel |
| `agenthub_macos_1.0.0_build4_universal.zip` | 1.0.0 (4) | macOS 14+, Apple silicon / Intel |
| `AgentHub-Windows-2026-11-18-182618-Setup.exe` | 2026-11-18 182618 | Windows 11 x64, per-user installer |
| `AgentHub-Windows-2026-11-18-182618.zip` | same Windows build | Extract-and-run package |

**[安装说明 / Installation guide](https://github.com/JeremyCruzFang/AgentHub#readme)** · [English](https://github.com/JeremyCruzFang/AgentHub/blob/main/usage_guide.md)

- The macOS app in the DMG and ZIP has a verified Developer ID signature, stapled notarization ticket and Production CloudKit entitlement. Gatekeeper accepted the copy installed from the public DMG. The DMG container has no separate signature or notarization ticket.
- Windows: both file hashes match the recorded desktop build; all 151 ZIP manifest entries verified. This package is configured for Production CloudKit. The installer has no Authenticode publisher signature.
- Local Windows collection, refresh, relaunch, upgrade and collector cleanup have been exercised on the development PC. On November 26, 2026, the developer confirmed personally verifying pairing and normal usage. Full end-to-end testing was not repeated during publication; clean-Windows, Intel Mac runtime and Watch background timing were not independently tested in this pass. This download remains marked **pre-release**.
- On November 27, 2026, the developer withdrew the separate AgentHub Mac viewer from Mac App Store review. The mobile AgentHub: Agent Monitor 1.0.0 (build 4) submission was still **Waiting for Review** after the withdrawal.
- The macOS download includes the collector. The separate sandboxed Mac viewer and iOS/Watch companion apps are not bundled here. GitHub's automatic source archives contain this documentation repository, not application source.
- Download `SHA256SUMS.txt` and `third_party_notices.zip` alongside the selected package. Application source, user configuration, account sessions, signing keys and development logs are not part of this public repository.
