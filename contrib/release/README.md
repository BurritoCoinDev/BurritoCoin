# Prebuilt binaries

`burritocoin-qt-win64.exe` — BurritoCoin Core GUI wallet for 64-bit Windows,
cross-compiled from this source tree (Qt5 static build, mingw-w64).

- Unsigned: Windows SmartScreen will say "unknown publisher". Click
  **More info -> Run anyway**.
- It is a full wallet + node; first launch syncs the chain.
- Verify your download against the SHA256 published on
  <https://burritoco.in/mine-windows> (`#verify`, under Step 1). That
  page is updated in the same commit as the binary, so the two never drift.

This binary is committed for convenience — the download links on
burritoco.in point at `raw/master/` here, so replacing this file republishes
the wallet with no other moving parts. The canonical way to distribute
release binaries is GitHub Releases; moving to that would stop each rebuild
adding another ~35 MB blob to git history.

The current binary self-reports `v0.21.4.0-21d91a8` in **Help -> About**:
it was cross-built from commit `21d91a8` by GitHub Actions run `42134376589`
(`.github/workflows/build-windows.yml`) on 2026-11-06. Its Mine tab pays
each block it finds to a fresh wallet address, and closing a wallet while it
mines no longer crashes the app. Builds from 2026-10-22 on
mine on a quiet chain; earlier ones refused to start if the newest block
was more than a day old when the wallet was opened. The SHA256 is still the
check that proves which bytes you have.
