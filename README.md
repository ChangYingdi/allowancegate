# AllowanceGate

A spending-policy gate for AI agents, as a Gno.land realm.

An owner funds the realm with GNOT and sets a policy on-chain: a per-call
cap, a rolling window cap (measured in blocks), and a recipient allowlist.
An agent key can then pay allowlisted recipients through the realm — but
never beyond the policy. A payment that breaks a cap, or goes to a
recipient who is not allowlisted, is not rejected outright; it is queued
for the owner to approve or reject. The owner can pause the gate or
withdraw the remaining balance at any time.

Why: an agent holding a hot key can be talked into draining a wallet. A
policy that lives in a prompt can be argued with; a policy that lives in a
realm cannot. AllowanceGate is the on-chain version of "you may spend up
to this much, to these people, and no more — ask me for the rest."

## How it works

| Call | Who | What |
| --- | --- | --- |
| `Fund()` | anyone (payable) | Top up the gate balance |
| `SetPolicy(perCall, windowCap, windowLen)` | owner | Set caps (ugnot, ugnot, blocks) |
| `SetAgent(addr)` | owner | Hand the spending role to an agent key |
| `Allow(addr, ok)` | owner | Edit the recipient allowlist |
| `Pause(on)` | owner | Freeze or unfreeze agent payments |
| `Pay(to, amount, memo)` | agent | Pays instantly inside policy, else queues |
| `Approve(id)` / `Reject(id)` | owner | Release or drop a queued payment |
| `Withdraw()` | owner | Return the remaining balance |

Defaults at deploy: 1 GNOT per call, 5 GNOT per 10,000 blocks, empty
allowlist (so everything queues until the owner allowlists someone — safe
by default).

The realm page (`Render`) shows the policy, window usage, and the last 20
payments with their status, so a human can audit what the agent did
without trusting the agent's own logs.

## Run the tests

```sh
# toolchain: https://docs.gno.land/builders/quickstart/
cp -r allowancegate /path/to/gno/examples/gno.land/r/allowancegate
cd /path/to/gno/examples/gno.land/r/allowancegate
gno test -v .
```

(The copy step is a toolchain quirk: `gno test` resolves the testutils
import from a local gno checkout.)

## Deploy to the Onyx testnet

```sh
gnokey add allowance-dev          # note the g1... address
# fund it at https://faucet.gno.land (Onyx), then:
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<your-g1-addr>/allowancegate" -pkgdir . \
  -gas-fee 5000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  allowance-dev
```

Then fund the gate, allowlist a recipient, and let the agent pay:

```sh
gnokey maketx call -pkgpath "gno.land/r/<your-g1-addr>/allowancegate" \
  -func Fund -send 10000000ugnot \
  -gas-fee 2000ugnot -gas-wanted 2000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 allowance-dev
```

## Status

Built for the Gnome Tavern hackathon (DoraHacks), targeting the $500 USD
Builder Award tier. Testnet only; do not fund with real GNOT.

## Live on Onyx testnet

- Realm: `gno.land/r/g1c34epywn5ux9g29k5g03k5nxyjzne76guc6f9l/allowancegate`
- Page: https://onyx.testnets.gno.land/r/g1c34epywn5ux9g29k5g03k5nxyjzne76guc6f9l/allowancegate
- Deployed at height 1725360. Smoke run on-chain: Fund 10 GNOT,
  allowlist a recipient, 0.5 GNOT paid inside policy, 5 GNOT queued
  over the per-call cap then owner-approved, 0.1 GNOT to a stranger
  queued then owner-rejected. The Render page shows the audit trail.
