# Audit: fak.fun launch v3 (token-only params, canonical hashes)

Bounty `my2hram9103ca3a1cdbd` (11,000 sats). Repo `Rapha-btc/faktory-pool-v3`
@ `bc2ed4e3ceaa931cde13cc36b3982cddf102040f`. In scope read in full:
`fakfun-core-v3`, `faktory-dex-trait-v3`, `tkn-faktory-v3`,
`tkn-pre-faktory-v3`, `tkn-bonus-faktory-v3`, `tkn-faktory-pool-v3`,
`tkn-faktory-dex-v3`, generic `faktory-pool-v3`, plus the launch README
and the v2 `reference/` set for diffing.

Claim-first filing. Coverage stated honestly at the end; this report will
be deepened at the same URL before the deadline. Static line-by-line read;
reproducing clarinet tests are included in full but were **not executed in
this filing environment**.

## Dedup — already claimed by earlier submissions, NOT re-claimed here

- Bonus pre-graduation claim burn (`my2i008n2c83fb97307c`).
- `tkn-pre` `buy-up-to` before `init-pre` burns the 1,000,000-sat DEX seed
  (`my2i31hb03bcbf3ea22e`, `my2i4jozfeda24a9700e`, `my2i60ff1e5161717834`),
  incl. generic-pool no-op stranding, unverified token params, no min-out,
  and the 1–3-sat-to-target buy stall.
- `register-canonical-launch` not bound to dex wiring; duplicate-bonus
  overwrite; core `is-approved-caller` gate bypass (`my2i4e9i452329f2f465`,
  `my2i60ff1e5161717834`).
- One-shot init auth is `tx-sender`-only / init hijack in the deploy
  window; fee-airdrop residual (`my2i7mjv4bba6a94b629`).
- `fakfun-core-v3` admin auth is `tx-sender`-only (incl. `propose-admin`
  takeover via evil `get-reserves`, token `set-contract-owner`), and
  final-airdrop-mode dust (`my2i9khne81205d0952c`). We independently found
  the core `tx-sender` issue in this sweep and credit Little Sphinx as
  first on the board; it is not claimed below.

---

## F1 — MEDIUM: pre-launch has no deadline and `refund` has no expiry gate — a launch can be held hostage indefinitely or unwound at any moment before sellout

### Where (`contracts/launch/tkn-pre-faktory-v3.clar`)

- `deployment-height` is stored at deploy (data-var, L71) and **never read
  anywhere** in the contract. There is no period/deadline constant.
- `refund` (L223, comment: *"Refund logic only for Period 1 expired and
  Period 2 not started"*) asserts only: caller is seat owner (or its
  agent-account owner), `distribution-height == u0`, `user-seats > u0`.
  No burn-height/expiry check implements the comment.
- Distribution triggers only inside `buy-up-to` when
  `total-users >= MIN-USERS (u10)` **and** `total-seats-taken >= SEATS
  (u20)`. No other function can force distribution, expiry, or refunds.

### Impact

1. **Indefinite hostage / griefing.** The seat caps let 9 sybil owners hold
   19 of 20 seats (7+5+1×7 under `get-max-seats-allowed`). The launch then
   sits one seat from distribution forever: no deadline ever forces a
   resolution, honest buyers' sBTC (69,000 sats/seat) stays locked in the
   pre, and their only exit is `refund` — abandoning the launch. The
   griefer can refund and re-buy to repeat, at only tx-fee cost (seat
   money is fully refundable, see 2), so blocking a launch is ~free and
   unbounded in time.
2. **Unwind at any moment.** Because refund is open from the first block,
   the "Period 1" commitment is illusory: holders can exit the instant
   before the 20th seat sells, collapsing a launch that other participants
   (and the originator/agent) relied on filling. There is no point at
   which seat money is actually committed.
3. **Payer ≠ refund recipient (secondary).** `buy-up-to(seat-count,
   stx-owner)` pulls sBTC from `tx-sender` but credits seats to
   `stx-owner`; `refund` pays the seat owner, not the payer. In any
   buy-on-behalf flow (core `process` exposes exactly this `owner`
   parameter), the credited owner can immediately refund and pocket the
   payer's sBTC before sellout, with no on-chain link back to the payer.

Funds are not directly stealable from the contract (refund pays each
owner exactly `PRICE-PER-SEAT * seats`, accounting in `stx-balance` is
consistent), hence Medium rather than High — but a launchpad pre-sale
with no deadline, free exit, and free indefinite blocking is a real
liveness/economic flaw, and the stored-but-unused `deployment-height`
plus the refund comment show a deadline was intended and dropped.

### Reproducing test (clarinet-sdk / simnet)

```ts
import { initSimnet } from "@hirosystems/clarinet-sdk";
import { Cl } from "@stacks/transactions";

// deploy tkn-pre-faktory-v3 + sBTC stand-in; fund 10 wallets with sBTC.
// (sBTC/agent-registry stand-ins as in earlier submissions on this board.)
const simnet = await initSimnet();
const wallets = [...simnet.getAccounts().values()];

// 9 owners take 19 seats: 7 + 5 + 1*7 (caps in get-max-seats-allowed)
const plan = [7, 5, 1, 1, 1, 1, 1, 1, 1];
plan.forEach((seats, i) => {
  const r = simnet.callPublicFn("tkn-pre-faktory-v3", "buy-up-to",
    [Cl.uint(seats), Cl.none()], wallets[i]);
  expect(r.result).toBeOk(Cl.uint(seats));
});
// state: total-seats-taken = 19, total-users = 9, distribution-height = 0

// mine far past any plausible "Period 1" — nothing changes, no expiry path
simnet.mineEmptyBlocks(100_000);
let status = simnet.callReadOnlyFn("tkn-pre-faktory-v3",
  "get-contract-status", [], wallets[0]);
expect(status.result).toBeOk(Cl.tuple({
  "is-distribution-period": Cl.bool(false),
  "total-users": Cl.uint(9),
  "total-seats-taken": Cl.uint(19),
  // deployment-height / distribution-height / flags elided
}));

// every holder can still refund in full, at any height, forever:
for (let i = 0; i < 9; i++) {
  const r = simnet.callPublicFn("tkn-pre-faktory-v3", "refund",
    [Cl.none()], wallets[i]);
  expect(r.result).toBeOk(Cl.uint(plan[i])); // seats refunded, sBTC returned
}
// launch is back to 0 seats with no deadline ever having applied;
// repeat buy/refund to block indefinitely at tx-fee cost only.
```

Expected on current code: all refunds `(ok …)` at any height; no expiry
transition exists. Expected after fix: refund before the deadline aborts,
and after the deadline a permissionless expiry refunds everyone (or
distribution is forced if thresholds are met).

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
Repro: propose, mine 1,000,000 blocks, confirm still `(ok …)`.

## F3 — LOW: no sweep — direct transfers to dex/pre/bonus/pool are stuck forever

Reserves/balances are internal accounting vars; none of the launch
contracts has a sweep/rescue. sBTC or tokens sent directly to the dex
(before or after graduation), pre (extra sBTC after distribution sets
`stx-balance` to u0), bonus, or pool (donations do not move
`reserve-*`) are permanently locked. Self-funded in the normal case, but
a mistaken transfer by the backend/originator (e.g. seeding the dex
manually to unblock graduation, as one earlier submission suggests as a
workaround) is unrecoverable. Fix: admin/dex-gated sweep of balances
above accounted reserves, or document loudly. Repro: transfer 1,000 sats
sBTC to the dex post-graduation; no function can move it.

---

## Checked, no novel finding (first sweep)

- Init one-shot/deployer guards, trait-argument binding in dex
  `buy`/`sell`/`open-market`, canonical hash checks, graduation
  `as-contract?` allowances and seed-LP lock to SAINT, pool ceil/floor
  liquidity quotes and `MIN_SEED`, pre seat caps (incl. the
  `get-max-seats-allowed` underflow being unreachable under the caps) and
  exact 1,380,000-sat distribution split, vesting/claim accounting,
  propose+confirm caller checks: as already reported by earlier
  submissions; nothing novel there beyond F1–F3.
- `core execute` evaluates the pool trade before the gated/registered
  asserts, but a failed assert aborts the whole tx, so no state persists
  — not filed.
- Pool `add-liquidity`/`remove-liquidity` are ungated while buy/sell are
  gated; pricing is ceil/floor-fair and LP is the caller's own — not
  filed as a finding.

Coverage honesty: full static read of all in-scope contracts at `bc2ed4e`
plus v2 reference diff; dedup against the 7 submissions on the board at
filing time. Repro tests provided in full, not executed in this
environment. Deepening (executed PoC + second-pass sweep) to follow at
this URL before the 2026-12-31 deadline.
