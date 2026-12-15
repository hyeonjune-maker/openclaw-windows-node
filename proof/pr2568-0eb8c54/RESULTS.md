# PR #2568 Settings accessible-names proof at 0eb8c54 (+ test fix a344aec6)

Executed 2026-12-16 on a Korean-display Windows host. The pre-existing user app
(PID 43076, old Korean build) and the real `%APPDATA%\OpenClawTray` profile were
not touched (settings.json mtime identical before/after:
2026-12-16T00:32:51+09:00). All test launches used isolated data directories
under `%TEMP%\oc-0eb-proof\` and `OPENCLAW_APP_IDENTITY=dev`.

## Build and tests at a344aec6 (0eb8c54 + analyzer test fix)

- Pre-clean verified: no registered test package, no leftover LocalState
  restore record, no `OPENCLAW_*` User/Machine env vars.
- First Tray.Tests build at `0eb8c54` failed on xUnit analyzer errors
  (xUnit2031) in the new `DiagnosticsPageContractTests.cs` (Where before
  Assert.Single). Fixed by using the `Assert.Single(collection, predicate)`
  overload — assertions unchanged — committed as `a344aec6` and pushed.
- `./build.ps1 -NoTrustRepository` at `a344aec6`: all builds succeeded
  (documentation validation passed).
- Contract/localization tests (`NativeGatewaySetupUxContractTests`,
  `LocalizationValidationTests`, `DiagnosticsPageContractTests`):
  119 passed, 0 failed.
- Accessibility lane (`Category=Accessibility&KeyboardProof!=Required`,
  gateway fixture opt-in): first combined run 36/37 — one timeout in
  `NativeToolIdentityScreenshotProofTests` ("Timed out waiting for expanded
  native tool inputs"); isolated rerun passed and a full lane rerun passed
  clean 37/37.
- Debug MSIX built with `-p:PackageMsix=true -p:MsixPackageBaseVersion=1.0.0`
  (unsigned v1.0.0.0, SHA256 `44542c62…57c0e`). Checked-in
  `Package.appxmanifest` untouched (SHA256 `b974e17b…` before/after).
  Generated manifest languages include KO-KR. Loose-registered from the
  extracted .msix; family `OpenClawFoundation.OpenClaw_rfcbke2p71se2`.

## Settings accessible names under en-US override (packaged)

Launched the packaged app with `OPENCLAW_LANGUAGE=en-us` and a fresh isolated
profile, completed the deferred setup route into Settings, opened General.
UIA-only dumps: `settings-general-enus-uia.txt` (122 elements) and, after
expanding the Advanced expander, `settings-general-enus-uia-expanded.txt`
(126 elements). All six controls renamed by 0eb8c544 now expose the rendered
Korean label instead of the English resource-map name:

| AutomationId | UIA name (en-US override, packaged) | Rendered label on screen |
|---|---|---|
| SettingsPageAutoStart | Windows 시작 시 실행 | Windows 시작 시 실행 (AutoStartLabel) |
| SettingsPageAppTheme | 앱 테마 | 앱 테마 (AppThemeLabel) |
| SettingsPageHotkey | 전역 단축키 | 전역 단축키 (GlobalHotkeyLabel) |
| SettingsPageUseLegacyWebChat | 게이트웨이 웹 채팅 인터페이스 사용 | 게이트웨이 웹 채팅 인터페이스 사용 (LegacyChatLabel) |
| SettingsPageShowDiagnostics | 진단 활성화 | 진단 활성화 (ShowDiagnosticsLabel, in expanded dump) |
| SettingsPageNotifications | 알림 표시 | 알림 표시 (NotificationsExpander header) |

For contrast, runtime strings elsewhere on the same screen still switch to
English under the override (`Back to app`, `Settings`, `Owner`), while XAML
text stays Korean — the split documented by 98df90f (packaged setup pages and
XAML follow the Windows display language).

## Cleanup

App exited normally (tray menu Exit), test package unregistered, User env
vars cleared. Verified afterwards: no registered package, env vars empty,
real profile settings mtime unchanged, pre-existing user app PID 43076
still running untouched, `oc2568` working tree clean at `a344aec6`.

## Sensitive-data check

The two UIA logs were scanned for credential/token/email and non-localhost
address patterns: no hits. Isolated first-run profile; no gateway, account,
or chat data present. (Only UI option labels such as "URL + token" appear as
text on other pages; no secrets.)
