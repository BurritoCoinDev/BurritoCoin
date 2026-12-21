# Migrating off Linode to $0/month (Oracle free tier + Cloudflare)

Goal: stop paying for the Linode. End state:

| What                       | Where it ends up                          | Cost | Status |
|----------------------------|-------------------------------------------|------|--------|
| Marketing site             | Cloudflare Pages                          | $0   | **DONE 2026-08-18** |
| DNS                        | Cloudflare (from WordPress.com)           | $0   | **DONE 2026-08-18** |
| Block explorer             | Oracle A1 VM + nginx + Let's Encrypt      | $0   | **DONE 2026-08-18** |
| ElectrumX                  | Oracle A1 VM                              | $0   | **DONE 2026-08-18** |
| Seed node (`burritocoind`) | Oracle A1 VM (validate/relay only)        | $0   | **DONE 2026-08-18** |
| Second (loopback) daemon   | **dropped — not needed on Oracle**        | —    | n/a |
| Mining                     | **owner's Windows PC — never a cloud box**| $0   | not running |
| Linode                     | **deleted 2026-08-19**                    | $0   | **DONE** |
| Cutover loose ends         | stale `seed` A record, Oracle `addnode`   | —    | **DONE 2026-09-22** |

**The migration is complete: the project bills $0/month.** The Linode was
deleted on 2026-08-19 without waiting for mining to move, a deliberate call
once it was established that stopping mining is safe and reversible —
difficulty freezes rather than drifting up, so resuming later does not face
an inflated target. The `vps-mining` wallet was abandoned with the box; its
balance was judged not worth the handling. (This line said ~1,500 BRTO; the
explorer shows about 51,000 — 5,134 block rewards — at its payout address.)
Nothing was mined from mid-August until 2026-11-05; `HANDOFF.md` §1 has the
chain's current state. The premine was verified first by
opening the OneDrive backup in a fresh Qt wallet and confirming the balance.

The Linode runs four services; **three** of them move. `burritocoind`
(main), ElectrumX, and the Node explorer all migrate. The loopback peer
daemon (`-datadir=/root/.burritocoin-peer`, P2P 29227 / RPC 29226) does
**not**: per its own script header, it exists only so `getblocktemplate`
sees a non-zero peer count, because the daemon refuses to hand out mining
templates when it thinks it is disconnected. The Oracle box never mines, so
it has nothing to gain from a sibling — dropping it saves a process, a
datadir, and two ports.

Hard rules for the Oracle box:

- **Never mine on it.** Oracle's Cloud Services Agreement §1.3(d) bans
  crypto *mining* on every account type, and enforcement is automated and
  disable-first. A validating/relaying node and an explorer are outside the
  ban's text — mining is not. Mining stays on your own hardware.
- **No wallets on it** — enforced at runtime, not build time. `--disable-wallet`
  **does not compile on this fork**: `libmw/src/wallet/Keychain.cpp` pulls in
  `wallet/walletdb.h` -> `wallet/bdb.h` -> `<db_cxx.h>` unconditionally, so the
  build fails on a missing Berkeley DB header no matter what the flag says.
  (That is a real bug — libmw's wallet sources are not gated behind
  `ENABLE_WALLET` — worth fixing upstream.) Build **with** the wallet
  (`libdb5.3++-dev` + `libsqlite3-dev` installed) and set `disablewallet=1` in
  `burritocoin.conf`. Runtime enforcement is the stronger guarantee anyway: no
  wallet is loaded and none can be created. A box an abuse bot can summarily
  disable must hold nothing irreplaceable — chain data re-syncs, wallets don't.

---

## Phase 0 — Retire the VPS miner (BLOCKS the Oracle cutover)

Discovered 2026-08-18: the Linode has been CPU-mining since Jul 31 via
`/usr/local/bin/brto-miner.sh`, which loops

    burritocoin-cli -rpcclienttimeout=0 -rpcwallet=vps-mining \
        generatetoaddress 1 <addr> 1000000

That is the box's ~92% CPU load. `generatetoaddress` runs inside an RPC
http-worker thread; the client times out at 60 s and disconnects (hence
`socket send error Broken pipe` once a minute in debug.log) while the server
keeps mining, so all four http workers stay saturated.

Two consequences:

1. **This must not follow the migration.** Running it on OCI violates CSA
   §1.3(d) outright — not merely the heuristic risk that a busy node might be
   mistaken for a miner.
2. **It is currently the network's only miner.** The owner's Windows PC is
   not mining. At ~1.6 kH/s against difficulty 0.0039 a block takes ~2.8 h
   (vs. the 150 s target), which matches the "Potential stale tip detected"
   entries. Kill the script with nothing to replace it and the chain stops
   advancing.

Order of operations, therefore:

1. Start mining on the Windows PC (see `website/mine-windows.html`).
2. Confirm blocks are landing — `burritocoin-cli getblockcount` climbing, and
   `getmininginfo` showing a healthier `networkhashps`.
3. Only then: `pkill -f brto-miner.sh`, and delete
   `/usr/local/bin/brto-miner.sh` so it cannot be resurrected by a reboot.
4. The `vps-mining` wallet holds real mined BRTO. It goes on the
   copy-off-before-decommission list next to the premine wallet.

---

## Phase 1 — Cloudflare (do first; independent of Oracle)

**Completed 2026-08-18.** What was actually done, and the gotchas hit:

1. **Pages first, DNS second.** The project was created and verified on
   `burritocoin.pages.dev` *before* any DNS moved, so the nameserver switch
   was a flip to something already proven. Settings: framework preset
   *None*, build command *empty*, build output directory `website`,
   production branch `master`. Every push to `master` redeploys in <1 min.
2. **The dashboard buries Pages under the Workers wizard.** "Create an
   application" lands in the Worker flow (tell-tale: a `npx wrangler deploy`
   deploy command). The Pages flow is the "Looking to deploy Pages?
   Get started" link, or `/workers-and-pages/create/pages` directly.
3. **DNS was hosted at WordPress.com**, not the Linode. Nameservers were
   swapped there (Domains → the domain → Name servers → turn off "Use
   WordPress.com name servers"). There are **no MX records** — the domain
   receives no mail — so there was no mail-outage risk.
4. **Cloudflare's zone scan missed the subdomains.** It imported only 5 of
   the 9 records: `explorer`, `seed`, and both `wpcloud*._domainkey` CNAMEs
   had to be added by hand. Always diff the scan against the old provider's
   list before switching nameservers. The `google-site-verification` TXT is
   load-bearing (Search Console) — verify it survives.
5. **Everything stayed grey-cloud during the switch** so behaviour was
   identical before and after; Pages flipped the apex and `www` to proxied
   when the custom domains were attached.
6. **`explorer.burritoco.in` is DNS only (grey cloud)**, pointing at the
   Linode. That preserves the existing Let's Encrypt cert path and keeps the
   zone-wide SSL mode (**Full (strict)**, required by Pages — never
   *Flexible*, which loops with Pages) from affecting it.
7. **`seed.burritoco.in` must be DNS only (grey cloud), now and forever** —
   P2P on 9227 is not HTTP and cannot traverse Cloudflare's proxy. This
   record intentionally exposes the node IP; that is how P2P works.
8. **www → apex redirect is a zone-level Redirect Rule, not `_redirects`.**
   Cloudflare Pages matches `_redirects` against paths only, so a rule whose
   source contains a hostname silently never fires. Use Rules → Redirect
   Rules → template "Redirect from WWW to root" (wildcard `https://www.*` →
   `https://${1}`, 301, *Preserve query string* checked). Cloudflare warns
   "this rule may not apply — www may not be proxied"; that is a false
   positive for Pages-managed CNAMEs. Ignore it; do **not** let it create a
   second DNS record.

Verified after cutover: all pages 200, branded 404 served, `www` 301s to the
apex preserving path and query, apex does not redirect, and `explorer` and
`seed` still resolve to the Linode.

## Phases 3-6 as actually built (2026-08-18)

The box: `129.146.160.229`, us-phoenix-1 / AD-1, `VM.Standard.A1.Flex`
2 OCPU / 12 GB, Ubuntu 24.04 aarch64, 70 GB boot volume, account upgraded to
Pay As You Go (which removes the idle-reclamation risk) with a $1 budget
alert at a 1% threshold, so any charge at all sends mail.

Running: `burritocoind` (synced, peered with the Linode in both directions),
ElectrumX 1.19.0, btc-rpc-explorer behind nginx with a Let's Encrypt
certificate (expires 2026-11-17, auto-renewing via certbot.timer).

Verified from a third-party host, not from the box itself: `:80` and `:443`
serve the explorer, `9227` and `50001` are open, and **`9226` is closed** —
the node RPC must never be reachable from the internet. `getpeerinfo` shows
one outbound and one inbound connection to the Linode; the inbound one is the
proof that this box works as a seed, since that is what wallets rely on.

### Four bugs this surfaced, all latent on the Linode too

1. `--disable-wallet` does not compile (see the wallet note above).
2. `setup-electrumx.sh` demanded plaintext `rpcuser`/`rpcpassword` and could
   not work against an `rpcauth=` config; it now takes credentials from the
   environment.
3. It set `EVENT_LOOP_POLICY=uvloop` without installing uvloop, so ElectrumX
   exited during `Env()` construction with a clean exit code — which reads as
   "started then stopped", not as a dependency error.
4. It cloned ElectrumX at HEAD with no pin. Upstream 2.0.0 renamed
   `Coin.header_hash` to `header_hash_rev`, breaking the BurritoCoin
   `genesis_block` override; pinned to the revision the live explorer runs.

### Notes for a rebuild

- Build from system libraries, not `depends/` — much faster, and Ubuntu 24.04
  has current-enough versions. `make -j2` takes roughly an hour on 2 OCPU.
- The `.env` for the explorer is easiest to seed by copying the live one and
  rewriting the RPC credentials; the Linode's had ElectrumX commented out, so
  `BTCEXP_ADDRESS_API` and the server list must be appended.
- Bind the explorer to `127.0.0.1`, not `0.0.0.0`; nginx fronts it.
- Set `BTCEXP_SECURE_SITE=true` whenever the explorer runs behind a reverse
  proxy. It switches on Express's `trust proxy`, without which the app sees
  every request as coming from nginx at `127.0.0.1` — so btc-rpc-explorer's
  rate limiter (200 requests / 15 min, meant to be per client) buckets the
  entire internet together and starts returning 429 to everyone once any
  handful of visitors adds up to 200. The symptom looks like the explorer
  "going down" while the service is healthy and `curl` against
  `127.0.0.1:3002` still answers 200. It also makes session cookies Secure,
  which is correct once TLS terminates at nginx.
- Certbot needs DNS pointing at the box first (HTTP-01 validation), so the
  order is nginx on :80 -> flip DNS -> certbot. HTTPS is briefly unavailable
  in between; flipping the record back restores the old host immediately.

---

## Phase 2 — Oracle account

1. Sign up at oracle.com/cloud/free. **The home region is chosen at signup
   and can never be changed**, and Always Free resources only exist in the
   home region. Pick for A1 capacity, not latency — avoid the busiest US
   regions; historically less-contested choices (e.g. a secondary US region
   or eu-frankfurt-1) fill A1 requests faster.
2. **Upgrade the account to Pay As You Go** (card on file). You are still
   $0 while inside Always Free limits. This matters three ways: it exempts
   instances from the 7-day idle-reclamation rule, it gives A1 capacity
   priority (largely ends "out of host capacity"), and it gets you real
   support. Set a budget alert at $1 so any surprise charge emails you.
3. Free allowance since 2026-06-15: **2 OCPU / 12 GB RAM** of A1 (1,500
   OCPU-hrs + 9,000 GB-hrs/month), 200 GB total block storage, 10 TB/month
   egress. Ample for this stack. (PAYG accounts may retain the old 4/24 —
   Oracle support has said both yes and no; assume 2/12 and be pleasantly
   surprised.)

## Phase 3 — Create the VM and open the firewall

1. Compute → Instances → Create. Shape `VM.Standard.A1.Flex`, **2 OCPU /
   12 GB**. Image: Ubuntu 24.04 (aarch64). Boot volume: **150 GB**. Add
   your SSH public key. If creation fails "out of host capacity", retry
   other availability domains / times (rare on PAYG).
2. **Firewall layer 1 — VCN security list** (Networking → your VCN →
   security list): add stateful ingress rules, source `0.0.0.0/0`, TCP:

   | Port    | Service                                  | Public? |
   |---------|------------------------------------------|---------|
   | `9227`  | mainnet P2P                              | yes     |
   | `50001` | ElectrumX (Electrum wallet clients)       | yes     |
   | `80`    | explorer / ACME http-01                  | yes     |
   | `443`   | explorer (TLS)                           | yes     |
   | `9226`  | mainnet RPC                              | **NO — localhost only** |
   | `29226` | loopback peer RPC                        | **NO — localhost only** |
   | `8000`  | ElectrumX admin RPC                      | **NO — localhost only** |

   Leave 22 as-is. Do not expose the RPC ports: `burritocoin.conf` binds
   them to 127.0.0.1, and the security list should not contradict that.
3. **Firewall layer 2 — the OS.** Oracle's Ubuntu images ship iptables
   REJECT rules that block everything but SSH, and rules must be inserted
   *before* the final REJECT (the classic OCI trap — opening the security
   list alone is not enough, and this is the #1 reason a port "doesn't
   work" on OCI):

       sudo iptables -L INPUT --line-numbers   # find the REJECT line, usually 6
       for p in 9227 50001 80 443; do
         sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport $p -j ACCEPT
       done
       sudo apt install -y iptables-persistent && sudo netfilter-persistent save

## Phase 4 — Build and run the node (aarch64, wallet compiled in but disabled)

The original plan here was a `depends/` build with `--disable-wallet`. Neither
survived contact: `--disable-wallet` does not compile on this fork (see the hard
rules above), and `depends/` is far slower on 2 OCPU. What the live box runs,
and what to use for a rebuild, is a build from Ubuntu's own libraries with the
wallet compiled in and switched off at runtime. As the `ubuntu` user:

    sudo apt update
    sudo apt install -y build-essential libtool autotools-dev automake \
        pkg-config bsdmainutils python3 libssl-dev libevent-dev libboost-all-dev \
        libsqlite3-dev libdb5.3++-dev libminiupnpc-dev libzmq3-dev \
        libfmt-dev git curl
    git clone https://github.com/BurritoCoinDev/BurritoCoin.git ~/BurritoCoin
    cd ~/BurritoCoin
    ./autogen.sh
    ./configure --without-gui --disable-tests --disable-bench \
        --with-incompatible-bdb --with-boost-system=no
    make -j"$(nproc)"          # roughly an hour on 2 OCPU
    sudo install -m 755 src/burritocoind src/burritocoin-cli /usr/local/bin/

That package list and configure line are the public Linux guide's, verified
end to end on a fresh x86_64 Ubuntu 24.04 on 2026-09-23; the package names are
the same on arm64. (On the live box `~/BurritoCoin` already exists and predates
the history rewrite — move it aside first.)

`/home/ubuntu/.burritocoin/burritocoin.conf` (mode 600) is
`contrib/oracle/burritocoin.conf.example` — copy it rather than retyping it
here, since it carries `disablewallet=1`, which is what makes this a box with
no keys. Leave its `maxtipage` line out until the node has caught up with the
network, then add it and restart: on an unsynced node it would switch off the
check that stops it serving an incomplete chain. Generate its `rpcauth` line with `share/rpcauth/rpcauth.py <user>`.

The parallel run also carried an `addnode=` pointing at the Linode. It was
removed after cutover; **don't re-add it** — that IP now belongs to an
unrelated customer. No `addnode=` is needed at all: the compiled-in fixed
seed and `seed.burritoco.in` both point at this box.

Install the systemd unit and start:

    sudo cp contrib/oracle/burritocoind.service /etc/systemd/system/
    sudo systemctl daemon-reload
    sudo systemctl enable --now burritocoind
    burritocoin-cli getblockcount   # should climb to the live height

`txindex=1` is required by the explorer. A rebuilt node syncs from whatever
peers it finds — at minimum it needs one node that holds the chain. On a quiet
chain that peer must itself run with `maxtipage`, or it won't serve headers
(see `HANDOFF.md` §3).

## Phase 5 — Explorer, ElectrumX, and the loopback peer

> The Linode runs four services. Alongside the main node (Phase 4) and the
> explorer below, port `contrib/vps/setup-second-peer.sh` (loopback sibling
> daemon, keeps peer count off zero so `getblocktemplate` keeps working) and
> `contrib/vps/setup-electrumx.sh` (ElectrumX with a BurritoCoin Coin class,
> wired into btc-rpc-explorer). Both scripts are in the repo and are the
> source of truth for those two services. Neither carries a miner — keep it
> that way.

### Explorer

Follow `contrib/explorer/README.md` ("Re-applying on a fresh box") — clone
upstream `26e282a`, apply `burritocoin-explorer.patch`, run
`fix-mining-summary-dedup.js`, copy `btcQuotes.js`, `npm install`. Notes
for this box:

- Install Node.js LTS arm64 (NodeSource). Match the major version the
  Linode runs (`node --version` there) to avoid surprises. Native-module
  builds (node-gyp) use the compilers installed in Phase 4.
- Copy `.env` from the Linode (`/opt/btc-rpc-explorer/.env`), updating the
  RPC password to match the new `rpcauth`.
- Install `contrib/oracle/btc-rpc-explorer.service`, then nginx:

      sudo apt install -y nginx
      sudo cp contrib/oracle/nginx-explorer.conf /etc/nginx/sites-available/explorer
      sudo ln -s /etc/nginx/sites-available/explorer /etc/nginx/sites-enabled/
      sudo rm -f /etc/nginx/sites-enabled/default
      sudo nginx -t && sudo systemctl reload nginx

- Sanity-check by browsing `http://<oracle-ip>/` directly before touching
  DNS.

## Phase 6 — Parallel run (~30 days)

Flip `explorer.burritoco.in`'s A record to the Oracle IP (keep it Proxied;
set SSL/TLS to "Full" with a free Cloudflare Origin cert in nginx, or
"Flexible" to defer that). Add a **second** A record on
`seed.burritoco.in` for the Oracle IP alongside the Linode one — DNS then
serves both and wallets use whichever answers, so the network has two seeds
for the duration.

Weekly checklist:

- [ ] `burritocoin-cli getblockcount` matches on both boxes
- [ ] `getpeerinfo` on Oracle shows the Linode node + outside peers
- [ ] explorer.burritoco.in loads pages, search works, tip is current
- [ ] A desktop wallet with no special config finds peers (DNS seed works)
- [ ] Oracle console shows no reclamation/abuse notices; $0.00 billed

## Phase 7 — Cutover and cancel

**Status: done, with one item still open.** Step 4 was done 2026-08-19 and
step 2 on 2026-08-28 (the rebuilt wallet was published with the Oracle IP as
its fixed seed). Step 3 was done in part. The `vps-mining` wallet was deliberately
abandoned with the box, and that decision is closed. `mainwallet`, the premine,
was copied to OneDrive and restore-verified, but no offline copy exists yet —
that remains open as `HANDOFF.md` §7 item 1. Step 1 was missed at cutover and only done on 2026-09-22. For that
month `seed.burritoco.in` kept returning the dead Linode address alongside
the Oracle one, so new nodes wasted connection attempts on a host that by
then belonged to an unrelated customer. Lesson for next time: a cutover isn't
finished until `seed` resolves to exactly one address.

1. Remove the Linode A record from `seed.burritoco.in` (Oracle record
   stays). Remove the `addnode=50.116.17.170` line from the Oracle node's
   conf.
2. Update `src/chainparamsseeds.h` (regenerate via
   `contrib/seeds/generate-seeds.py`, or edit the BIP155 bytes) so the
   fixed-seed fallback is the Oracle IP, and cut a wallet release. Old
   binaries keep working meanwhile via the DNS seed.
3. **Before destroying the Linode:**
   - [ ] Copy every wallet file off it (`~/.burritocoin/wallets/` and any
         `wallet.dat`), verify the copies open elsewhere, store offline.
         **This is the premine — do not skip the verify step.**
   - [ ] Save `/opt/btc-rpc-explorer/.env`, nginx configs, crontabs.
   - [ ] Final `burritocoin-cli stop`; snapshot anything else worth keeping.
4. Cancel the Linode. Monthly bill: **$0**.

## Ongoing cautions

- The free tier can change without notice (the 2026-06-15 halving was
  silent). The PAYG upgrade + budget alert is the early-warning system.
- If Oracle ever flags the box ("coinmining activity" false positives are
  documented), it is disabled first and argued about later. Everything on
  it is rebuildable from this repo + the chain; treat the VM as disposable.
- Keep at least one off-site copy of this repo current — it *is* the
  disaster-recovery plan.
- Access and break-glass recovery (the SSH key, the bastion) are documented
  in `HANDOFF.md` §3. Two traps found on 2026-09-22: the console's **Run
  Command** never executes on this instance (its agent has no Run Command
  plugin), and editing a systemd unit without `sudo systemctl daemon-reload`
  leaves the old definition running.
