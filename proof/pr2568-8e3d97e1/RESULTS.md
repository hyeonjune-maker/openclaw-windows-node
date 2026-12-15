# PR #2568 packaged proof results — commit 8e3d97e1

Executed 2026-12-16 on this Windows host (InstalledUICulture ko-KR) per user instruction,
using the prebuilt Debug MSIX in this folder. Checked-in manifest untouched
(SHA256 b974e17b… matches preflight.json; `oc2568` git status clean at 8e3d97e1).

## Package / install method

- Artifact: `msix-debug-local\OpenClaw.Tray.WinUI_1.0.0.0_x64_Debug_Test\OpenClaw.Tray.WinUI_1.0.0.0_x64_Debug.msix`
  SHA256 `9a944962…352b2` (matches diagnostic-package.json), unsigned, identity
  `OpenClawFoundation.OpenClaw`, publisher `CN=4BA40A7A-B719-4C40-BF91-84AF4F1136FC`, v1.0.0.0.
- `Add-AppxPackage` of the .msix failed as expected for an unsigned package
  (`0x800B0100`, no signature). The exact .msix was extracted (tar) and its generated
  `AppxManifest.xml` loose-registered (`Add-AppxPackage -Register`), Developer Mode.
  Generated manifest languages: EN-US, FR-FR, KO-KR, NL-NL, PT-BR, ZH-CN, ZH-TW — no hand edit.
  Package family: `OpenClawFoundation.OpenClaw_rfcbke2p71se2`.
- Deviations from TEST-MATRIX.md, per explicit user instruction for this run:
  live account instead of a disposable desktop (mitigated: isolated data dirs under
  `%TEMP%\oc-msix-proof\data-a`, `OPENCLAW_APP_IDENTITY=dev` so the user's running
  release app was never touched; real-profile `settings.json` mtime unchanged
  2026-12-16T00:32:51+09:00 before/after; user app PID 43076 left running).
  After testing, the package was unregistered and all User env vars cleared.

## Checklist results (TEST-MATRIX.md items)

1. **Fresh baseline — DONE.** Before first launch: no registered
   `OpenClawFoundation.OpenClaw` package, no `OPENCLAW_LANGUAGE`/tray env vars in
   User/Machine scopes, no leftover restore record (`language-override.restore`
   absent in the fresh isolated data dir). Empty persisted preference implied by
   first no-variable launch rendering Korean (OS display language).
2. **Korean Windows, no variable — DONE.** Onboarding welcome/gateway-choice/
   advanced/capabilities, Settings Connection + General, disconnected chat, and
   owner-menu accessible names all Korean. Screenshots (shots-a-novar):
   a1-welcome, a2-gateway-choice, a3-capabilities (advanced routes page),
   a3-capabilities8 (capabilities page), a4-settings-connection-max,
   a5-settings-general, a6-chat; owner menu UIA in a7-owner-menu-1-uia.txt
   (`소유자`, `Gateway 없음`, `설정`, `장치 페어링`, `도움말 및 정보`).
   Long Korean labels wrap without clipping (capabilities/General captures).
3. **English Windows baseline + ko-kr override — NOT VERIFIED (blocked).**
   This host is Korean Windows only; switching display language needs a separate
   English profile/sign-out, which was not available. The en-US-override-on-Korean
   half is covered by item 4 below. No English-Windows claim is made.
4. **Exit/restore, incl. forced termination — DONE (Korean-Windows half).**
   - `OPENCLAW_LANGUAGE=en-us` launch: English welcome + English Settings
     (shots-b-enus b1, b2). During the launch `language-override.restore` existed
     (0 bytes = previous preference was empty/OS default).
   - Normal exit (tray menu Exit via `openclaw://tray-menu` deep link): restore
     file deleted; log shows clean shutdown (`Shutdown complete; calling Exit()`).
   - Relaunch without the variable: Korean restored (b3-restored-novars).
   - Forced termination variant: en-US launch, `Stop-Process -Force` (restore
     file remained, persisted preference left as en-US), relaunch without the
     variable: next-launch restore consumed the record (file deleted) and UI
     returned to Korean (b4-restored-after-kill).
   - `OPENCLAW_LANGUAGE=ko-kr` launch: Korean UI, restore file created during
     launch and deleted on normal exit (shots-c-kokr c1).
5. **Production v2026.12.8 in-place upgrade — NOT PERFORMED as specified (blocked);
   same-family simulation DONE.** No signed production/Release artifacts exist in
   this folder (`msix\` is empty; SUMMARY.txt: release attempt failed, needs signing
   workflow artifacts), so a real v2026.12.8 baseline could not be installed.
   Simulation with the same package family (clearly not production proof):
   - Pre-upgrade state: v1.0.0.0 loose package, persisted preference left as en-US
     by a killed en-US override launch, restore record present (content "" =
     previous preference empty), isolated settings present.
   - In-place update: copied extracted layout with only the *copy's generated*
     manifest Version bumped 1.0.0.0 → 1.0.0.1 (checked-in manifest untouched),
     `Add-AppxPackage -Register` over the existing registration. Version after:
     1.0.0.1, same family; restore record and settings preserved.
   - First variable-free launch on 1.0.0.1: record consumed/deleted, Korean UI
     (shots-d-upgrade d1 UIA dump; d1 setup-window PNG is a 223-byte blank capture
     artifact from capture timing — visual Korean evidence is d3 below).
   - On the upgraded version: one en-US override launch rendered English (d2),
     normal exit deleted the restore record, variable-free relaunch returned to
     Korean (d3-upgraded-restored).
6. **Capture hygiene — DONE.** All captures are app-window only (PrintWindow),
   from the isolated profile with no gateway connected; no account, gateway, or
   chat data present, so no redaction was required. Spot-checked visually.

## Cleanup state after the run

- Test package unregistered (`Get-AppxPackage OpenClawFoundation.OpenClaw` = none).
- User env vars cleared: `OPENCLAW_LANGUAGE`, `OPENCLAW_TRAY_DATA_DIR`,
  `OPENCLAW_TRAY_APPDATA_DIR`, `OPENCLAW_TRAY_LOCALAPPDATA_DIR`, `OPENCLAW_APP_IDENTITY`.
- Real profile untouched (settings.json mtime identical before/after).
- User's pre-existing app process (PID 43076, old Korean build) left running untouched.
- Evidence kept under `%TEMP%\oc-msix-proof\` (shots-a-novar, shots-b-enus,
  shots-c-kokr, shots-d-upgrade, layout-1.0.0.0, layout-1.0.0.1, data-a, 00-preflight.log).

## Not verified / blocked summary

- English-Windows baseline and ko-kr-on-English-Windows (checklist item 3): needs an
  English display-language desktop/profile.
- Real production-identity v2026.12.8 → current in-place upgrade (item 5): needs
  signed Release artifacts from the signing workflow and a clean snapshot.
- Signed/Store MSIX install: unsigned Debug artifact only; install used loose
  registration of its extracted layout.
