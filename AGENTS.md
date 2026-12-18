# BurritoCoin — Notes for AI coding agents

Standing rules for any AI agent working in this repo. Codex and other
AGENTS.md-aware tools read this file on their own; Claude Code reads it through
`CLAUDE.md`, which only imports it. Edit this file, not `CLAUDE.md`. Project
state (infrastructure, wallets, pending work) is in `HANDOFF.md`; the brief for
the move from Claude to ChatGPT is `CHATGPT-HANDOFF.md`.

## Project identity (authoritative — do NOT flag as bugs)

BurritoCoin (BRTO) is a Litecoin fork. Version 0.21.4, `CLIENT_NAME = "BurritoCoinCore"`. Only domain is `burritoco.in` (explorer at `explorer.burritoco.in`). GitHub org: `BurritoCoinDev/BurritoCoin`. Detached-sigs repo: `BurritoCoinDev/burritocoin-detached-sigs`.

### Network parameters

| Network | RPC port | P2P port | Magic        | Genesis hash                                                       | Datadir   |
|---------|----------|----------|--------------|--------------------------------------------------------------------|-----------|
| Mainnet | 9226     | 9227     | `4252544f` ("BRTO") | `44615751d966cf772a051f65b8df4f3987adc48be1749a699369a18517418dce` | (default) |
| Testnet | 19226    | 19227    | `4252544e` ("BRTN") | `b909940074cb31d9b421483f3a65f3f049e20d3448641128bd07c675ba55f53f` | `testnet4` |
| Regtest | 19553    | 19554    | `42525447` ("BRTG") | `c85abc7b5671cab1c04ca19cbd99a6ea6e22043e7007e4cd0e9c66b8177e8991` | `regtest` |

Merkle root (identical all 3 networks): `d347dbef904ecdb3653e4eaf2fdcfa7fdc287db36c9e287102b2c757947d7d83`.

Genesis nTime: mainnet `1773844916` (2026-03-18 14:41:56 UTC, back-dated to the WSJ coinbase headline date). Chain went live 2026-04-11.

**Signet is NOT supported** — `CreateChainParams` in `src/chainparams.cpp` throws `std::runtime_error` for signet. Do not re-introduce signet without explicit instruction.

### Consensus

- `nPowTargetTimespan` = 3.5 days (302400 s)
- `nPowTargetSpacing` = 150 s (2.5 min)
- `DifficultyAdjustmentInterval` = 2016 (= timespan / spacing) — this is the **difficulty retarget window**.
- `nMinerConfirmationWindow` = 8064 (~14 days at 2.5 min/block) — this is the **BIP9 soft-fork signaling window**, NOT the difficulty retarget. They are different on purpose. Do NOT "fix" 8064 to 2016.
- `nRuleChangeActivationThreshold` = 6048 (mainnet, 75% of 8064).
- Subsidy = 10 BRTO/block, halving every 1,042,600,000 blocks, `MAX_MONEY` = 21,000,000,000 BRTO, premine = 148M.
- BIP34/65/66/CSV/SegWit active at height 1; Taproot always active. **MWEB is not active on mainnet yet** — it is a height-based BIP8 deployment (bit 4, start height 0, timeout height 8064, 8064-block window, threshold 6048) with lock-in on timeout (`src/versionbits.cpp`: height-based deployments go LOCKED_IN, not FAILED, at the timeout). So regardless of signalling it locks in at block **16,128** and activates at **24,192**; `getblockchaininfo` reported `started` at 10,578 (2026-09). An earlier version of this line said MWEB was active from height 1; that was wrong and misled at least one audit.
- `getblocktemplate` demands `"rules": ["segwit","mweb"]` **unconditionally** (`src/rpc/mining.cpp`), MWEB active or not, and on mainnet also refuses during IBD. So stock cpuminer-opt (which sends only `segwit`) can never get work. Working miners: `generatetoaddress` (what the Linode ran) and the Qt Mine tab / its localhost Stratum bridge. Don't document cpuminer-against-RPC as a mining method.
- The Qt Mine tab (built-in miner and Stratum bridge) is gated by `CheckMiningReadiness()` in `src/node/miningreadiness.{h,cpp}` — a peer past its handshake (inbound counts too), and tip ≥ every peer's announced `nStartingHeight` (some peer > 0) — **not** `isInitialBlockDownload()`. It intentionally ignores `pindexBestHeader` (not rewound for blocks that fail before ConnectBlock, nor for withheld headers) and peers' `nSyncHeight` (compact-block relay forwards blocks before full validation without punishing the relayer); either one can freeze every Mine tab after a single bad block. Don't add them back, and don't expire announced heights (quiet-chain nodes are in IBD and ignore getheaders). After startup IBD stays true until a block <24 h old arrives, so on a quiet chain it blocked fully synced wallets from mining the block that would end the quiet (the chain sat at 10,578 for two months). Don't put the IBD check back. Windows builds before the 2026-10-22 republish still have it. Each block the Mine tab finds pays a fresh wallet address (`MiningUtil::RotateCoinbaseScript`, QSettings `mining/<wallet>/payout_unused`); `src/qt/test/miningtests.cpp` checks both miners. That Qt test binary only gets past the mining and wallet tests because `test_main.cpp` sets `onboarding/done` after AppTests (whose settings reset re-arms a modal welcome dialog that hangs headless runs).

### Address encodings

| Network | PUBKEY | SCRIPT | SCRIPT2 | SECRET | HRP (bech32) | MWEB HRP    |
|---------|--------|--------|---------|--------|--------------|-------------|
| Mainnet | 25 ('B') | 5    | 28 ('C') | 153 ('P') | `brto`    | `brtomweb`  |
| Testnet | 111 ('m'/'n') | 196 ('2') | 58 | 239 | `tbrto` | `tbrtomweb` |
| Regtest | 111 ('m'/'n') | 196 ('2') | 58 | 239 | `rbrto` | `rbrtomweb` |

P2WPKH bech32 length = 44 chars; P2WSH = 64 chars.

### Infra

- Seed node / explorer / ElectrumX host: **`129.146.160.229`** (Oracle Cloud A1,
  us-phoenix-1, Ubuntu 24.04 aarch64). `seed.burritoco.in` and
  `explorer.burritoco.in` both point here.
- Oracle access: key-only SSH as `ubuntu`. Two ed25519 keys are authorized,
  one per computer the project lead uses (`DESKTOP-NSVTGAH-permanent`,
  `burritocoin-oracle-permanent`), as of 2026-10-22. With no working key,
  recover through the Oracle console: bastion `burritocoinbastion` → Managed
  SSH session with a fresh public key. Then make the key permanent at the
  **top** of `~/.ssh/authorized_keys` with its own comment: the bastion's
  temporary line sits at the end with no trailing newline and is removed when
  the session ends, which already cost one key. Full procedure: `HANDOFF.md` §3. **Don't use Run
  Command** — this instance's Oracle Cloud Agent has no Run Command plugin,
  so the console accepts commands and never runs them.
- Static site: **Cloudflare Pages**, built from `website/` on every push to
  `master`. Not on any VPS.
- The Linode at `50.116.17.170` is **gone** — every service moved off it
  2026-08-18 and the instance was deleted. That IP now belongs to an
  unrelated Linode customer, so treat any surviving reference as stale and
  delete it rather than trusting it. The project bills $0/month.
- **Never mine on the Oracle box** — Oracle's CSA §1.3(d) bans crypto mining
  on every account type and enforcement is automated and disable-first.
  A validating/relaying node and an explorer are outside the ban; mining is
  not. See `doc/oracle-migration.md`.

## Recurring false-positive traps (for future audits)

1. **`nMinerConfirmationWindow` (8064) is NOT the difficulty retarget interval (2016).** Agents will flag this constantly — it's correct as-is.
2. **`chainparamsbase.cpp` returning base params for signet is harmless** because `CreateChainParams` in `chainparams.cpp` throws before they're used. Do not waste a batch on this.
3. **Bitcoin's 10-min (600 s) block-time assumptions should generally be re-derived for BurritoCoin's 150 s spacing** when copied from upstream — but constants that were intentionally retained (e.g. fee-estimation horizons in real time, not blocks) are not bugs.
4. **Python late-binding** can mask undefined-name bugs (e.g. `def f(executable): use(filename)` "works" inside a loop that defines `filename`). When you spot one, fix the parameter name to match usage.

## Bug-review cycle status

**The standing "find errors, push, find more errors" audit cycle CONCLUDED at commit `3806e64` on master (Round 7 batch 17).** 17 batches were landed across:

- Build/packaging: `build_msvc/burritocoin_config.h`, gitian descriptors, `share/pixmaps/burritocoin.ico`, debian copyright cleanup.
- Consensus comments + correctness: `src/chainparams.cpp` (genesis date, `nMinerConfirmationWindow` comment, regtest merkle assertion, realistic `m_assumed_blockchain_size`).
- Net: `src/net.cpp` `OutboundTargetReached()` historical-block buffer now uses `nPowTargetSpacing` instead of hardcoded 600 s.
- Tooling: `copyright_header.py`, `test_runner.py` regex, `interface_burritocoin_cli.py` rename, `security-check.py` + `symbol-check.py` parameter-name fix, `makeseeds.py` user-agent regex.
- Tests/templates: `gen_key_io_test_vectors.py` (HRP + signet removal), `share/examples/burritocoin.conf` (signet removal), `linearize-data.py` defaults.
- Docs/assets: branding scrub across `contrib/*`, `doc/release-process.md`, `website/spec.html`, Qt about-year, fee-policy comments, `doc/burritocoin_logo_doxygen.png` rename.

**Do NOT auto-resume this cycle in a future session.** If the user wants another audit pass, they will ask explicitly. One known low-priority leftover that was intentionally not addressed: `contrib/zmq/zmq_sub.py` uses Bitcoin's example port 28332 in its docstring/`port` variable — it's a user-configurable example, not a runtime bug.

## Security / handoff

- Never put private keys, seed phrases, or wallet credentials in `HANDOFF.md`, `CHANGELOG.md`, or any other tracked file.
- **Encrypting a wallet does NOT replace its HD seed in this fork** (`CWallet::EncryptWallet`, `src/wallet/wallet.cpp` ~704: the seed regeneration is commented out for MWEB). A backup made before encrypting is therefore an unencrypted key to every address the wallet will ever use. Docs must say "delete pre-encryption backups", never "encrypting makes a new seed / old backups miss new addresses" (all three mining guides said that until 2026-11-05).
- **The MSVC build (`build_msvc/`) is broken and documented as unsupported** in `build_msvc/README.md`. It predates MWEB: no `libmw` project, `src/secp256k1` instead of `secp256k1-zkp`, and `msvc-autogen.py` crashes. Releases use the mingw cross-build. Fixing `libburritocoin_qt.vcxproj` alone (done 2026-11-06) doesn't make it build, so don't spend a session on one MSVC symptom.
- `depends/` falls back to `https://bitcoincore.org/depends-sources` when a primary URL rots (sha256 pins still apply). That mirror holds Bitcoin Core's own packages, not Litecoin additions such as libfmt and libsodium. burritoco.in has no source mirror; an earlier branding pass had pointed the fallback (and CI's macOS `SDK_URL`) there, and the Windows build broke on 2026-11-05 when qrencode-3.4.4 vanished from macports.
- `website/mine-windows.html` embeds the SHA256 of `contrib/release/burritocoin-qt-win64.exe` (`#verify`, the "Verify the download" step under Step 1). Whenever that exe is rebuilt, update the hash on that page in the same commit. It is the **only** copy on the site, on purpose: the homepage `#download` section links to `/mine-windows#verify` rather than repeating it, so there is exactly one hash to keep in sync. Don't add a second.
- There is no VPS. Sessions push to their own branch (Claude's were `claude/*`) and reach `master` through a PR; merging to `master` publishes anything under `website/`, because Cloudflare Pages builds on every push. Merge with a **merge commit**, not squash or rebase: the Windows exe reports the commit it was built from (Help → About), and that commit has to stay in `master`'s history.
- Don't put anyone's personal email address in a commit, a tracked file or a URL. Commit as a noreply address: the project's GitHub one, `82846517+BurritoCoinDev@users.noreply.github.com`, or the tool's own bot address.
- `master`'s history was rewritten on 2026-08-28 to drop 44 superseded copies of the Windows exe (master went from ~139 MiB to ~24 MiB packed). Never push from a clone made before then — re-clone. `contrib/release/` is gitignored but its files are tracked: stage changes there with `git add -f contrib/release/` (a plain `git add` prints an "ignored" hint and exits non-zero, which stops scripts, even though it does stage an already-tracked file), and check `git show --stat` lists the exe before pushing. Every committed rebuild of the exe adds a ~35 MB file (3–16 MB compressed) to history permanently. The full release procedure is in `HANDOFF.md` §8.

## Building and testing

- Linux build: install the apt packages listed in `website/mine-linux.html`
  Step 1, then
  `./autogen.sh && ./configure --with-incompatible-bdb --with-boost-system=no && make -j$(nproc)`.
  `--with-boost-system=no` is required on Boost 1.89+. The `/mine-linux`
  guide also passes `--without-gui --disable-tests --disable-bench`; leave
  `--disable-tests` out, or the test binaries below are never built. The Qt
  GUI needs the Qt 5 development packages (e.g. `qtbase5-dev qttools5-dev
  qttools5-dev-tools`) and optionally `libqrencode-dev`; see
  `doc/build-unix.md`.
- Unit tests: `src/test/test_burritocoin` (one suite: `--run_test=miningreadiness_tests`).
- Qt tests: `src/qt/test/test_burritocoin-qt` (uses Qt's `minimal` platform, so
  no display is needed). `RPCNestedTests` fails there before and after recent
  changes because it expects chain `main`; it is not a regression.
- Functional tests: `test/functional/test_runner.py`. Right now **every**
  functional test fails at import with `ModuleNotFoundError: No module named
  'burritocoin_scrypt'`: the framework needs a Scrypt C-extension that hasn't
  been written (`HANDOFF.md` §7, "build the missing `burritocoin_scrypt`").
  That is not a regression.
- The Windows wallet is cross-built only by `.github/workflows/build-windows.yml`
  (manual dispatch, or any pushed `v*` tag); the release steps are in `HANDOFF.md` §8, "Releasing the
  Windows wallet".
