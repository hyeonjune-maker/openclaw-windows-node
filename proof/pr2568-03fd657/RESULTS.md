# PR #2568 setup selector accessible-names proof at 03fd657

Executed 2026-12-16 on a Korean-display Windows host. The pre-existing user app
(PID 43076, old Korean build) and the real `%APPDATA%\OpenClawTray` profile were
not touched (settings.json mtime identical before/after:
2026-12-16T00:32:51+09:00). All test launches used an isolated data directory
under `%TEMP%\oc-03fd-proof\` and `OPENCLAW_APP_IDENTITY=dev`.

## Build and tests at 03fd657

- Pre-clean verified: no registered test package, no leftover LocalState
  restore record, no `OPENCLAW_*` User/Machine env vars.
- `./build.ps1 -NoTrustRepository`: all builds succeeded (documentation
  validation passed).
- Contract/localization tests (`NativeGatewaySetupUxContractTests`,
  `LocalizationValidationTests`, `DiagnosticsPageContractTests`,
  `SetupResourceKeyPathTests`, `SetupSelectorAccessibleNameTests`):
  129 passed, 0 failed.
- Accessibility lane (`Category=Accessibility&KeyboardProof!=Required`,
  gateway fixture opt-in): 37 passed, 0 failed.
- Debug MSIX built with `-p:PackageMsix=true -p:MsixPackageBaseVersion=1.0.0`
  (unsigned v1.0.0.0, SHA256 `dcb60257…35ef`). Checked-in
  `Package.appxmanifest` untouched (SHA256 `b974e17b…` before/after).
  Generated manifest languages include KO-KR. Loose-registered from the
  extracted .msix; family `OpenClawFoundation.OpenClaw_rfcbke2p71se2`.

## Onboarding selector names (packaged, no variable, Korean Windows)

Launched the packaged app with no `OPENCLAW_LANGUAGE` and a fresh isolated
profile. UIA-only dumps (no screenshots this round):

- Gateway choice page (`gateway-choice-uia.txt`):
  `ControlType.List | name=Gateway 설정 방식 | id=GatewayChoiceSelector`
  (help text query also returned Korean:
  "Gateway를 설치할 방식을 하나 선택하세요.").
- Capabilities page via the deferred route (`capabilities-uia.txt`):
  `ControlType.List | name=기능 프로필 | id=ProfileSelector`.

Both names resolve through `SetupLocalization` at 03fd657 (attached-property
resource entries mapped to MakePri paths by `SetupResourceKeyPath`), instead
of keeping the English XAML fallback text (`Gateway setup method` /
`Capability profile`) that a page hosted in the SetupEngine.UI assembly
would otherwise announce.

## Cleanup

App exited normally (tray menu Exit), test package unregistered, User env
vars cleared. Verified afterwards: no registered package, env vars empty,
real profile settings mtime unchanged, pre-existing user app PID 43076
still running untouched, `oc2568` working tree clean at `03fd657b`.

## Sensitive-data check

The two UIA logs were scanned for credential/token/email and non-localhost
address patterns: no hits. Isolated first-run profile; no gateway, account,
or chat data present. (A GPU model string appears in the Local AI
availability text; it is hardware copy, not personal data.)
