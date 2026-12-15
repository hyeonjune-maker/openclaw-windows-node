# PR #2568 packaged proof at f0dd37e (+ docs fix 37353f88) — 2026-12-16

Executed on a Korean-display Windows host. The pre-existing user app
(PID 43076, old Korean build) and the real `%APPDATA%\OpenClawTray` profile
were not touched (settings.json mtime identical before/after:
2026-12-16T00:32:51+09:00). All test launches used isolated data directories
under `%TEMP%\oc-f0-proof\` and `OPENCLAW_APP_IDENTITY=dev`.

## Pre-clean state

Before building/registering: no registered `OpenClawFoundation.OpenClaw`
package, no package LocalState folder and no leftover
`language-override.restore`, and no `OPENCLAW_*` User/Machine env vars.
Checked-in `Package.appxmanifest` untouched (SHA256 `b974e17b…` before/after).

## Build and tests at 37353f88 (f0dd37e + docs fix)

- First `./build.ps1 -NoTrustRepository` attempt at f0dd37e failed docs
  validation (`docs/LOCALIZATION.md` em dashes introduced by f0dd37e).
  Fixed by replacing the em dashes (parentheses/semicolon), validated with
  `scripts/validate-docs.ps1` (75 files passed), committed as `37353f88`
  "docs: remove em dashes from the language override section" and pushed.
  No behavior change.
- `./build.ps1 -NoTrustRepository` at `37353f88`: all builds succeeded
  (documentation validation passed).
- Contract/localization tests (`NativeGatewaySetupUxContractTests`,
  `LocalizationValidationTests`): 76 passed, 0 failed.
- Accessibility lane (`Category=Accessibility&KeyboardProof!=Required`,
  gateway fixture opt-in): first combined run 36/37 — one fixture MCP
  readiness timeout (`ConnectionGlancePills_…`, HttpClient 2s timeout);
  isolated rerun passed, and a full lane rerun passed clean 37/37.
- Debug MSIX built with `-p:PackageMsix=true -p:MsixPackageBaseVersion=1.0.0`
  (unsigned v1.0.0.0, SHA256 `6e271b98…2510`). Generated manifest languages:
  EN-US, FR-FR, KO-KR, NL-NL, PT-BR, ZH-CN, ZH-TW. Loose-registered from the
  extracted .msix (Developer Mode); family
  `OpenClawFoundation.OpenClaw_rfcbke2p71se2`.

## Packaged behavior at f0dd37e

New split: packaged builds never write `ApplicationLanguages.PrimaryLanguageOverride`
(`SetApplicationLanguageOverride` declines the packaged write). The override
applies to runtime resource lookups (`ResourceContext`) in every build, and to
the XAML app language only in unpackaged runs. There is no restore record.

1. No variable (fresh isolated profile): Korean welcome and Korean Settings
   (Connection, General) — `shots-a-novars\a1-welcome-1.png`,
   `a2-settings-connection-1.png`, `a3-settings-general-1.png` (+ UIA logs).
   No restore file existed in package LocalState.
2. `OPENCLAW_LANGUAGE=en-us` (fresh isolated profile):
   - App log: `LocalizationHelper: Leaving the packaged app language
     unchanged; 'en-us' applies to resource lookups only.`
   - Setup welcome remains Korean (window title `OpenClaw 설정`, all texts
     Korean) because the setup pages resolve through the unchanged app
     language — `shots-b-enus\b1-welcome-mixed-1.png`.
   - Settings General: XAML text remains Korean (nav, `일반` title and
     descriptions), while runtime strings resolved through
     `LocalizationHelper` switch to English (visible: `Back to app`,
     `Settings`, `Owner`, `Windows default`; UIA automation names such as
     `Start with Windows`, `App theme`) —
     `shots-b-enus\b2-settings-general-mixed-1.png`.
   - No `language-override.restore` was created in package LocalState or in
     the isolated data directory, during the launch or after exit.
   - After normal exit, removing the variable, and relaunching the same
     package/profile: Korean welcome again (`b3-restored-novars-1.png`) —
     nothing was persisted, so there is nothing to restore.

## Cleanup

App exited normally (tray menu Exit), test package unregistered, User env
vars cleared. Verified afterwards: no registered package, env vars empty,
real profile settings mtime unchanged, pre-existing user app PID 43076
still running untouched, `oc2568` working tree clean at `37353f88`.

## Sensitive-data check

Selected screenshots/UIA logs were scanned for credential/token/email and
non-localhost address patterns: no hits. All captures are first-run/setup or
Settings screens from isolated profiles with no gateway, account, or chat data.
