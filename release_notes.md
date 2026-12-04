# AgentHub 1.0.1 Preview 2 — macOS collector

Mac collector 1.0.1 (build 6), paired with the AgentHub: Agent Monitor 1.0.1 iPhone, iPad and Apple Watch update.

| Download | Build | Platform |
| --- | --- | --- |
| [Download the Mac DMG](https://github.com/VeynAI/AgentHub/releases/download/v1.0.1-preview.2/agenthub_macos_1.0.1_build6_universal.dmg) | 1.0.1 (6) | macOS 14+, Apple silicon / Intel |
| `agenthub_macos_1.0.1_build6_universal.zip` | 1.0.1 (6) | macOS 14+, Apple silicon / Intel |

**[安装说明 / Installation guide](https://github.com/VeynAI/AgentHub#readme)** · [English](https://github.com/VeynAI/AgentHub/blob/main/usage_guide.md)

## What's new

- Choose which agents appear. Nothing is preselected; existing users keep their list.
- Antigravity is supported, alongside Claude Code, Codex, DeepSeek Harness, Kimi Code, ZCode and WorkBuddy.
- Connect each agent by subscription or API key. API-key mode shows the balance where the provider offers one (DeepSeek, Moonshot/Kimi); keys stay in this Mac's Keychain.
- Agent icons are taken from the apps installed on this Mac and synced to iPhone, iPad and Apple Watch through your iCloud.
- Widgets fill the card when one or two agents are shown.
- Custom agents were removed.

## Verification

- The app in the DMG and ZIP is Developer ID signed with hardened runtime, Apple-notarized and stapled, universal (Apple silicon and Intel), with the Production CloudKit entitlement. Gatekeeper accepted the app from the mounted DMG. The DMG container itself has no separate signature or notarization ticket.
- 109 shared-core tests passed. Intel runtime, a clean second Mac and Watch background timing were not tested for this release; it remains marked **pre-release**.
- Windows is unchanged: use [v1.0.0-preview.1](https://github.com/VeynAI/AgentHub/releases/tag/v1.0.0-preview.1).
- Download `SHA256SUMS.txt` and `third_party_notices.zip` alongside the package. Application source, user configuration, account sessions, signing keys and development logs are not part of this repository.
