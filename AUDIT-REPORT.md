# Audit: fak.fun launch v3 (token-only params, canonical hashes)

Bounty `my2hram9103ca3a1cdbd` (11,000 sats). Repo `Rapha-btc/faktory-pool-v3`
@ `bc2ed4e3ceaa931cde13cc36b3982cddf102040f`. In scope read in full:
`fakfun-core-v3`, `faktory-dex-trait-v3`, `tkn-faktory-v3`,
`tkn-pre-faktory-v3`, `tkn-bonus-faktory-v3`, `tkn-faktory-pool-v3`,
`tkn-faktory-dex-v3`, generic `faktory-pool-v3`, plus the launch README
and the v2 `reference/` set for diffing.

**Deepened version (same URL, entry `my2igyih8d088a9a44ef`, #8).** The
claim-first filing was static; F1–F3 are now **reproduced by execution**
in clarinet-sdk 4.3.0 simnet (Clarity 7) against the unmodified
`tkn-pre-faktory-v3.clar` from `bc2ed4e`, with the real sBTC contract
simnet preloads at `SM3VDXK3WZZSA84XXFKAFAF15NNZX32CTSG82JFQ4.sbtc-token`.
Full script: [`poc/poc.mjs`](poc/poc.mjs); full output:
[`poc/poc-output.txt`](poc/poc-output.txt). A second sweep over all
in-scope contracts found no additional novel finding stronger than F1;
what was checked is listed at the end.

## Dedup — already claimed by other submissions, NOT re-claimed here

- Bonus pre-graduation claim burn (`my2i008n2c83fb97307c`, repeated
  `my2ip3di0e4d61ebd0ea`).
- `tkn-pre` `buy-up-to` before `init-pre` burns the 1,000,000-sat DEX seed
  (`my2i31hb03bcbf3ea22e`, `my2i4jozfeda24a9700e`, `my2i60ff1e5161717834`,
  `my2inb0j087edc6d4534`, `my2ip3di0e4d61ebd0ea`), incl. generic-pool
  no-op stranding, unverified token params, no min-out, and the
  1–3-sat-to-target buy stall.
- `register-canonical-launch` not bound to dex wiring; duplicate-bonus
  overwrite; core `is-approved-caller` gate bypass (`my2i4e9i452329f2f465`,
  `my2i60ff1e5161717834`, `my2iqixdb02b8eda25fb`,
  `my2iqrmo6c44497527df`).
- One-shot init auth is `tx-sender`-only / init hijack in the deploy
  window; fee-airdrop residual (`my2i7mjv4bba6a94b629`).
- `fakfun-core-v3` admin auth is `tx-sender`-only (incl. `propose-admin`
  takeover via evil `get-reserves`, token `set-contract-owner`), and
  final-airdrop-mode dust (`my2i9khne81205d0952c`). We independently found
  the core `tx-sender` issue in the first sweep and credit Little Sphinx
  as first on the board; it is not claimed below.
- Filed after our entry, also not re-claimed: seat-owner/originator
  principal validation (SAINT/launch-contract owners strand funds), dex
  `sell` token pull without `restrict-assets?`, core
  `edit-pool`/`edit-dex` duplicate reverse mappings
  (`my2ikpdd4e021797ca69`); hook-token CEI/reentrancy across
  pool/bonus/pre/dex, one-payer 10-owner sybil distribution, dex `sell`
  gross return (`my2ilz7c81ae7b55e8e5`).

---

## F1 — MEDIUM: pre-launch has no deadline and `refund` has no expiry gate — a launch can be held hostage indefinitely or unwound at any moment before sellout

### Where (`contracts/launch/tkn-pre-faktory-v3.clar`)

- `deployment-height` is stored at deploy (data-var, L71) and read only by
  the `get-contract-status` getter (L353). No period/deadline constant
  exists, and no function compares `burn-block-height` against it.
- `refund` (L223, comment: *"Refund logic only for Period 1 expired and
  Period 2 not started"*) asserts only: caller is seat owner (or its
  agent-account owner), `distribution-height == u0`, `user-seats > u0`.
  No burn-height/expiry check implements the comment.
- Distribution triggers only inside `buy-up-to` when
  `total-users >= MIN-USERS (u10)` **and** `total-seats-taken >= SEATS
  (u20)`. No other function can force distribution, expiry, or refunds.

### Impact

1. **Indefinite hostage / griefing.** The seat caps let 9 owners hold 19
   of 20 seats (7+5+1×7 under `get-max-seats-allowed`), and that state is
   stable: no existing holder can take the 20th seat (the caps reserve
   it for a 10th user — executed below, both attempts abort `u313`).
   The launch then sits one seat from distribution forever: no deadline
   ever forces a resolution, honest buyers' sBTC (69,000 sats/seat)
   stays locked in the pre, and their only exit is `refund` —
   abandoning the launch. The griefer can refund and re-buy to repeat,
   at only tx-fee cost (seat money is fully refundable, see 2), so
   blocking a launch is ~free and unbounded in time.
2. **Unwind at any moment.** Because refund is open from the first block,
   the "Period 1" commitment is illusory: holders can exit the instant
   before the 20th seat sells, collapsing a launch that other
   participants (and the originator/agent) relied on filling. There is
   no point at which seat money is actually committed.
3. **Payer ≠ refund recipient (secondary).** `buy-up-to(seat-count,
   stx-owner)` pulls sBTC from `tx-sender` but credits seats to
   `stx-owner`; `refund` pays the seat owner, not the payer. In any
   buy-on-behalf flow (core `process` exposes exactly this `owner`
   parameter), the credited owner can immediately refund and pocket the
   payer's sBTC before sellout, with no on-chain link back to the payer.
   Executed below: payer 1,000,000,000 → 999,931,000 sats; credited
   owner 1,000,000,000 → 1,000,069,000 after refunding the payer's seat.

Funds are not directly stealable from the contract (refund pays each
owner exactly `PRICE-PER-SEAT * seats`, accounting in `stx-balance` is
consistent), hence Medium rather than High — but a launchpad pre-sale
with no deadline, free exit, and free indefinite blocking is a real
liveness/economic flaw, and the stored-but-unused `deployment-height`
plus the refund comment show a deadline was intended and dropped.

### Reproduction — executed (clarinet-sdk 4.3.0 simnet, Clarity 7)

Setup honesty: the contract under test is byte-for-byte the in-scope
`tkn-pre-faktory-v3.clar` at `bc2ed4e`, deployed unmodified. sBTC is the
real contract simnet preloads at the referenced principal (funded simnet
accounts, `sbtc_balance = 1,000,000,000` from the repo's
`settings/Devnet.toml`). Stand-ins only where the contract references
external code simnet does not preload, deployed at the exact referenced
principals: `faktory-trait-v1` (standard sip-010 trait),
`prelaunch-faktory-trait-v1` (subset trait: `buy-up-to` + `refund`
signatures), and `agent-account-registry` whose
`get-agent-account-info` returns `none` (no agent accounts in this PoC;
the 4-argument `match` in `refund` shows the real registry returns an
optional). `init-pre` is called properly through a helper "dex" contract
(`contract-caller != tx-sender`, `tx-sender = deployer`), so this PoC is
independent of the already-claimed buy-before-`init-pre` finding.
Run: clone the repo at `bc2ed4e` as `../repo` relative to `poc/`, copy
the repo's `settings/Devnet.toml` into `poc/settings/`,
`npm install --ignore-scripts` (`@stacks/clarinet-sdk@4.3.0`,
`@stacks/transactions@7.8.0`), `node poc.mjs`. Exit code 0.

Executed trace (full output in `poc/poc-output.txt`):

```
deploy tkn-pre-faktory-v3 by ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM: (ok true)
init by ST1PQHQK.. -> (ok true)                      ;; init-pre via dex helper
buy-up-to -> (ok u7)  (ok u5)  (ok u1) x7            ;; 9 owners, 19 seats
pre sBTC balance: (ok u1311000)                      ;; 19 * 69,000
existing 1-seat holder tries 20th seat: buy-up-to -> (err u313)
existing 7-seat holder tries 20th seat: buy-up-to -> (err u313)
burn height after mining: 100002                     ;; +100,000 burn blocks
read get-contract-status -> (ok (tuple ... (deployment-height u2)
  (distribution-height u0) (is-distribution-period false)
  (total-seats-taken u19) (total-users u9) ...))     ;; nothing changed
refund -> (ok u7) (ok u5) (ok u1) x7                 ;; all in full
owner 0 sBTC after refund: (ok u1000000000) (paid 483000)   ;; etc., all restored
pre sBTC balance after refunds: (ok u0)
re-buy 7 seats after 100k burn blocks: (ok u7)       ;; repeat forever
refund -> (ok u7)
payer sBTC after paying for owner's seat: (ok u999931000)
credited owner sBTC after refunding payer's seat: (ok u1000069000)
  | payer sBTC (never repaid): (ok u999931000)
POC DONE
```

Expected after fix: refund before the deadline aborts, and after the
deadline a permissionless expiry refunds everyone (or distribution is
forced if thresholds are met).

### Proposed fix

Add a real period, e.g. `PERIOD` burn blocks from `deployment-height`:
`buy-up-to` only inside the period; `refund` only after the period ends
without distribution (matching the existing comment); a permissionless
`expire` that refunds all holders after the deadline so funds cannot sit
locked if holders disappear. If buy-on-behalf is a supported flow, record
the payer per seat and refund the payer (or require `stx-owner ==
tx-sender` / agent-account-of-sender).

---

## F2 — LOW: propose+confirm role moves never expire (all v3 contracts)

Every role move added in v3 — core admin, pool admin/fee-to, dex
fee-receiver/g-receiver/faktory, pre faktory1/faktory2, bonus faktory —
stores `next-*` with no expiry height. A proposal made (or left over from
a key rotation, test, or a since-compromised next key) remains confirmable
by that key holder at any later time, silently redirecting future fees /
bonus / admin. Proposing itself cancels, but only if the current holder
remembers. Fix: store proposal height, require confirm within N blocks.

Executed for pre `faktory1` in the same PoC run: `propose-faktory1` at
burn height ~2, then `mineEmptyBurnBlocks(100000)`, then
`confirm-faktory1 -> (ok ...)` and `get-faktory-addresses` shows the new
`faktory1`. The other contracts share the identical code pattern
(static read).

## F3 — LOW: no sweep — direct transfers to dex/pre/bonus/pool are stuck forever

Reserves/balances are internal accounting vars; none of the launch
contracts has a sweep/rescue (no `sweep`/`rescue` function in any
in-scope contract). sBTC or tokens sent directly to the dex (before or
after graduation), pre (extra sBTC after distribution sets `stx-balance`
to u0), bonus, or pool (donations do not move `reserve-*`) are
permanently locked. Self-funded in the normal case, but a mistaken
transfer by the backend/originator (e.g. seeding the dex manually to
unblock graduation, as one earlier submission suggests as a workaround)
is unrecoverable. Fix: admin/dex-gated sweep of balances above accounted
reserves, or document loudly.

Executed for the pre in the same PoC run: direct transfer of 1,000 sats
sBTC to the pre after all refunds left `pre sBTC balance: (ok u1000)`
with no function able to move it. Dex/bonus/pool: static read, same
absence.

---

## Checked, no novel finding (first + second sweep)

- Init one-shot/deployer guards, trait-argument binding in dex
  `buy`/`sell`/`open-market`, canonical hash checks, graduation
  `as-contract?` allowances and seed-LP lock to SAINT, pool ceil/floor
  liquidity quotes and `MIN_SEED`, pre seat caps (incl. the
  `get-max-seats-allowed` underflow being unreachable under the caps;
  executed: 19 seats / 9 users is the stable maximum below distribution,
  existing holders abort `u313` on the 20th seat) and exact
  1,380,000-sat distribution split, vesting/claim accounting (schedule
  sums to 100%, accelerated entries id ≤ 13 = 60% counted once),
  propose+confirm caller checks: as already reported by earlier
  submissions; nothing novel there beyond F1–F3.
- `core execute` evaluates the pool trade before the gated/registered
  asserts, but a failed assert aborts the whole tx, so no state persists
  — not filed.
- Pool `add-liquidity`/`remove-liquidity` are ungated while buy/sell are
  gated; pricing is ceil/floor-fair and LP is the caller's own — not
  filed as a finding. Direct-wallet pool buy/sell passes the pool gate
  by design (`is-standard-wallet`); the gate only blocks unapproved
  contracts.
- Dex curve math: `get-in`/`get-out` fee floors, graduation overshoot
  cap (`stx-max`), sell-side `total-stx >= stx-out` guard against
  draining the virtual `fak-ustx`, premium/agent/originator split
  exactness, bonus deposit caller check and lock period, pre fee-airdrop
  accounting vs. dex `create-fees-receipt` amounts, `claim-on-behalf`
  paying the holder (not the caller), seat-holder list bound (20) vs.
  distribution trigger, `target-owner`/`acc-distributed` globals (no
  callback between set and use; sBTC has no transfer hook): checked in
  the second sweep, nothing novel beyond the dedup list above.
- Hook-token reentrancy / missing `restrict-assets?` and seat-owner
  principal validation were found independently in the second sweep but
  were filed first by `my2ikpdd4e021797ca69` / `my2ilz7c81ae7b55e8e5`
  after our entry; credited there, not re-claimed.

Coverage honesty: full static read of all in-scope contracts at `bc2ed4e`
plus v2 reference diff, two sweeps; dedup against all 15 submissions on
the board at deepening time (2026-12-25). F1–F3 reproduced by execution
as described above (script + full output in `poc/`); the remaining
contracts' F2/F3 instances are static-pattern claims, stated as such.
