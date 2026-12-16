# PR #2568 capabilities proof at 6180541a — 2026-12-16

Executed on a Korean-display Windows host. The pre-existing user app
(current PID 11092, old Korean build) and the real `%APPDATA%\OpenClawTray`
profile were not touched (settings.json mtime identical before/after:
2026-12-16T00:32:51+09:00). The packaged launch used an isolated data
directory under `%TEMP%\oc-618-proof\` and `OPENCLAW_APP_IDENTITY=dev`.

## Build and tests at 6180541a

- Pre-clean verified: no registered test package, no leftover LocalState
  restore record, no `OPENCLAW_*` User/Machine env vars.
- `./build.ps1 -NoTrustRepository`: all builds succeeded (documentation
  validation passed).
- Contract/localization tests (`NativeGatewaySetupUxContractTests`,
  `LocalizationValidationTests` incl. the new
  `DeferredKeysTranslatedAhead` record test, `DiagnosticsPageContractTests`,
  `SetupResourceKeyPathTests`, `SetupSelectorAccessibleNameTests`,
  `LocalizationHelperSourceTests`): 132 passed, 0 failed.
- Accessibility lane (`Category=Accessibility&KeyboardProof!=Required`,
  gateway fixture opt-in): first combined run 36/37 — one Axe
  `ButtonShouldHavePatterns` violation on DashboardsPage; isolated rerun
  passed and a full lane rerun passed clean 37/37.
- Debug MSIX built with `-p:PackageMsix=true -p:MsixPackageBaseVersion=1.0.0`
  (unsigned v1.0.0.0, SHA256 `0b3497fc…0fa4`). Checked-in
  `Package.appxmanifest` untouched (SHA256 `b974e17b…` before/after).
  Generated manifest languages include KO-KR. Loose-registered from the
  extracted .msix; family `OpenClawFoundation.OpenClaw_rfcbke2p71se2`.

## Capabilities expanded proof (packaged, no variable, Korean Windows)

Launched the packaged app with no `OPENCLAW_LANGUAGE` and a fresh isolated
profile, took the deferred route into the Capabilities step, and expanded
"도구 개별 선택" (FineTuneExpander):

- Screenshot `capabilities-expanded-1.png` shows the expanded individual
  tool rows with Korean labels and descriptions (시스템 도구, 캔버스,
  화면 캡처, 카메라, 위치, 브라우저 제어, 텍스트 음성 변환 visible;
  음성 텍스트 변환 below the fold) and the selected summary line
  "현재 켜짐: 시스템 도구, 캔버스, 화면 캡처, 텍스트 음성 변환, 음성 텍스트 변환".
- UIA dump `capabilities-expanded-1-uia.txt` (95 elements) contains all
  eight picker toggles with Korean accessible names matching their row
  labels (`SetupCapabilitySystem` 시스템 도구, `SetupCapabilityCanvas`
  캔버스, `SetupCapabilityScreen` 화면 캡처, `SetupCapabilityCamera`
  카메라, `SetupCapabilityLocation` 위치, `SetupCapabilityBrowser`
  브라우저 제어, `SetupCapabilityTts` 텍스트 음성 변환,
  `SetupCapabilityStt` 음성 텍스트 변환) and the same Korean
  `SelectedSummary` text.

This is the copy translated by 6180541a (nine capability labels/descriptions
plus the capability-section descriptions; other locales keep the deferred
English seed, recorded in `DeferredKeysTranslatedAhead`).

## Cleanup

App exited normally (tray menu Exit), test package unregistered, User env
vars cleared. Verified afterwards: no registered package, env vars empty,
real profile settings mtime unchanged, pre-existing user app PID 11092
still running untouched, `oc2568` working tree clean at `6180541a`.

## Sensitive-data check

The screenshot was inspected visually and the UIA log scanned for
credential/token/email and non-localhost address patterns: no hits.
Isolated first-run profile; no gateway, account, or chat data present.
