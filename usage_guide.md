# AgentHub installation guide

Download the platform-specific assets from [v1.0.0-preview.1](https://github.com/JeremyCruzFang/AgentHub/releases/tag/v1.0.0-preview.1). This repository distributes binaries and documentation; the application source is not published here. GitHub's generated source archives contain documentation only.

## macOS collector

- Requires macOS 14 or later. The app and embedded helper are universal Apple silicon/Intel binaries.
- Open the [Mac DMG](https://github.com/JeremyCruzFang/AgentHub/releases/download/v1.0.0-preview.1/agenthub_macos_1.0.0_build4_universal.dmg), drag `AgentHub.app` to Applications, then eject the mounted volume. You can also extract `agenthub_macos_1.0.0_build4_universal.zip` and move the same app into Applications. Quit an existing copy first and retain a backup if replacing it.
- Open the app, then open Settings from its menu bar item and select installed agents. Read-only local data can be shown without connecting hooks. Exact task activity requires explicitly enabling the relevant integration after reviewing its configuration changes.
- For iPhone/iPad pairing, sign into iCloud on the Mac, choose Settings → General → Connect iPhone, then scan the QR code or open the sharing link in the mobile app. Leave the collector running and online. This build uses Production CloudKit.
- The collector provides the menu bar, widgets and mobile pairing. The separate **AgentHub Mac** sandboxed viewer reads snapshots from the running collector on the same Mac.
- The app in both downloads is Developer ID signed and Apple-notarized, with a stapled ticket. The DMG container has no separate signature or notarization ticket. Use the published SHA-256 to verify the disk image.

No AgentHub username or password is required. iCloud features use the user's own Apple Account. A private sharing link grants access to shared usage/status; keep it private and use Stop Sharing in the collector to revoke it.

## Windows desktop app

- Tested on Windows 11 x64. Run `AgentHub-Windows-2026-11-18-182618-Setup.exe` for a per-user installation, or extract the complete ZIP and open `AgentHub.exe`. Keep the bundled DLLs alongside the app.
- No Swift compiler is required to run the package. The UI uses .NET Framework 4.8, and native runtime DLLs are bundled. A clean Windows environment was not independently tested in this release check.
- Closing the dashboard leaves it in the tray. Reopen it from Start or the tray icon. Use Settings → Quit AgentHub to stop the app and collector.
- Configure agents in Settings. Hooks, startup, optional provider requests and cloud sync are opt-in. Installation does not enable them automatically.
- iCloud Sign In opens Apple's authentication page. This package is configured for Production; the bundled application token is not a user's Apple Account session. User credentials are stored separately by Windows, not shipped in the package.
- The executable does not have an Authenticode publisher signature. Verify its origin and SHA-256; do not disable Windows security protections.

## Verification and current limits

The public release is a preview. Mac signature/notarization/stapling/Gatekeeper checks pass. Windows assets match the previously validated desktop build, and all 151 ZIP payload entries match its SHA-256 manifest. Local Windows collection, installation upgrade, refresh, window relaunch and collector cleanup were checked on the development PC.

On November 26, 2026, the developer confirmed personally verifying pairing and normal usage. The publication check did not repeat full end-to-end testing. Clean-Windows runtime coverage, Intel Mac runtime, and Watch background timing were not independently tested in this pass.

On November 27, 2026, the developer withdrew the separate AgentHub Mac viewer from Mac App Store review. The mobile AgentHub: Agent Monitor 1.0.0 (build 4) submission was still Waiting for Review after the withdrawal.

## Verify your download

Download `SHA256SUMS.txt` from the same release. On macOS:

```sh
shasum -a 256 agenthub_macos_1.0.0_build4_universal.dmg
```

On Windows PowerShell:

```powershell
Get-FileHash .\AgentHub-Windows-2026-11-18-182618-Setup.exe -Algorithm SHA256
```

Compare the result with the corresponding entry in the checksum file.

## Uninstall

First disconnect any hooks you enabled, turn off startup if enabled, stop sharing if applicable, and quit AgentHub. On Mac, move the app to Trash. On Windows, use Windows Settings to uninstall. User settings, credentials, hook backups, and retained previous installation folders are not automatically erased. Ask support before removing data you may need.

## Privacy and support

Read the [privacy policy](https://agenthub-support.pages.dev/privacy). Open a [GitHub issue](https://github.com/JeremyCruzFang/AgentHub/issues) with app/system versions, reproduction steps and redacted screenshots. Never post credentials, private sharing links, QR codes, or coding-session logs.
