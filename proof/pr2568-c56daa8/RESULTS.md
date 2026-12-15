# PR #2568 cross-data-folder restore proof — commit c56daa85

Executed 2026-12-16 on a Korean-display Windows host. The pre-existing user app
(PID 43076, old Korean build) and the real `%APPDATA%\OpenClawTray` profile were
not touched (settings.json mtime identical before/after:
2026-12-16T00:32:51+09:00). All test launches used isolated data directories
under `%TEMP%\oc-c56-proof\` and `OPENCLAW_APP_IDENTITY=dev`.

## Build and tests at c56daa85

- `./build.ps1 -NoTrustRepository`: all builds succeeded.
- Contract/localization tests (`NativeGatewaySetupUxContractTests`,
  `LocalizationValidationTests`): 76 passed, 0 failed.
- Accessibility lane (`Category=Accessibility&KeyboardProof!=Required`,
  gateway fixture opt-in): 37 passed, 0 failed.
- Debug MSIX built with `-p:PackageMsix=true -p:MsixPackageBaseVersion=1.0.0`
  (unsigned v1.0.0.0, SHA256 `17f5b8a7…bceb7`). Checked-in
  `Package.appxmanifest` untouched (SHA256 `b974e17b…` before/after).
  Generated package manifest languages: EN-US, FR-FR, KO-KR, NL-NL, PT-BR,
  ZH-CN, ZH-TW. Registered loose-layout from the extracted .msix
  (package family `OpenClawFoundation.OpenClaw_rfcbke2p71se2`).

## Cross-data-folder restore sequence (Revision 3 point)

Pre-state: no registered package, no `OPENCLAW_*` User/Machine env vars,
no restore record in the fresh package LocalState.

1. Folder A + override:
   - Env: `OPENCLAW_TRAY_DATA_DIR=%TEMP%\oc-c56-proof\data-a` (+ isolated
     APPDATA/LOCALAPPDATA roots, `OPENCLAW_APP_IDENTITY=dev`),
     `OPENCLAW_LANGUAGE=en-us`.
   - Launched the packaged app: English welcome (`OpenClaw setup`,
     "Meet your new sidekick.") — see `a-enus-welcome-1.png` / `-uia.txt`.
   - `%LOCALAPPDATA%\Packages\OpenClawFoundation.OpenClaw_rfcbke2p71se2\LocalState\language-override.restore`
     existed (0 bytes: previous preference was empty = OS display language).
   - No restore record was written into folder A (`data-a\language-override.restore`
     absent) — the record is package-scoped since c56daa85.
   - `Stop-Process -Force` on the test process: restore record remained in
     LocalState, folder A settings preserved, persisted en-US preference left
     in place by design (the state a normal launch must heal).
2. Folder B + no variable:
   - Env: `OPENCLAW_TRAY_DATA_DIR=%TEMP%\oc-c56-proof\data-b` (different
     isolated folder), `OPENCLAW_LANGUAGE` removed.
   - Relaunched the same package: Korean welcome (`OpenClaw 설정`,
     `새로운 도우미를 만나보세요.`, `계속`) — see `b-korean-welcome-1.png` / `-uia.txt`.
   - The LocalState restore record was consumed/deleted by this launch.
   - Folder A `settings.json` mtime unchanged by the folder-B launch;
     folder B settings created; real profile untouched.

Result: an overridden launch from isolated folder A, force-terminated, no
longer strands the persisted en-US preference for the package. Any later
variable-free launch of the same package — regardless of data directory —
restores the recorded preference (here: empty = Korean OS display language).

## Cleanup

- App exited normally (tray menu Exit), package unregistered, User env vars
  cleared (`OPENCLAW_LANGUAGE`, tray data/appdata/localappdata roots,
  `OPENCLAW_APP_IDENTITY`). Verified afterwards: no registered
  `OpenClawFoundation.OpenClaw` package, env vars empty, real profile
  settings mtime unchanged, pre-existing user app PID 43076 still running.

## Sensitive-data check

Selected screenshots/UIA logs were scanned for credential/token/email and
non-localhost address patterns: no hits. Both captures are first-run welcome
screens from isolated profiles with no gateway, account, or chat data.
