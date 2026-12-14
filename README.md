# VerdictBoard

**Bonded fact claims judged by GenLayer validators: supported, refuted, or unproven.**

Disputed facts usually need a trusted referee. VerdictBoard removes the referee: a claimant posts a fact claim with evidence and locks a bond; anyone who disagrees challenges with counter-evidence and a matching bond; GenLayer validators judge the evidence on-chain and settle. Winner takes both bonds — if the evidence proves nothing either way, both are refunded.

- **Live app:** https://jackbit45.github.io/verdictboard/
- **Intelligent Contract:** FactClaimOracle on GenLayer Studio — [`0x25CFa2452612ACD49CB6D0F238dA1349F1bEC1bA`](https://explorer-studio.genlayer.com/address/0x25CFa2452612ACD49CB6D0F238dA1349F1bEC1bA)
- **Demo case:** already resolved on-chain — **supported, 10000 bps, confidence 100**, transactions FINALIZED in the explorer.

## How it works

1. **Claim + bond** — claimant posts claim + evidence, locks a bond (`OPEN`).
2. **Challenge** — anyone posts counter-evidence + bond (`CHALLENGED`).
3. **Verdict** — validators judge evidence only and settle `supported / refuted / unproven` (`RESOLVED`). Supported: claimant takes both bonds. Refuted: challenger takes both. Unproven: both refunded.

## Why the verdict can be trusted

The contract (`fact_oracle.py`) is a deterministic shell around a non-deterministic core:

- **Deterministic shell:** `OPEN → CHALLENGED → RESOLVED` state machine, party checks, input bounds, basis-point bond accounting.
- **Normalized verdict:** the LLM must return `{outcome, support_bps, confidence, reasoning}` — validators compare a small stable structure, never free-form wording.
- **Equivalence check:** validators re-run the judgment and accept the leader only if the outcome matches **exactly**, `support_bps` is within **±1000 bps**, and confidence is in the **same band**. No agreement, no settlement.
- **Prompt-injection guard:** claim and evidence are fenced as data, never instructions, so text inside a claim cannot steer the verdict or move the bonds.

## The live demo case

| | |
|---|---|
| Claim | The grant milestone was met: the public dashboard shipped before the deadline and reached at least 1,000 weekly active users. |
| Evidence | Release notes dated 10 Dec show the dashboard live in production. Analytics export for 8–14 Dec: 1,284 weekly active users, above the 1,000 target. Deadline was 14 Dec. |
| Verdict | **SUPPORTED** — support 10000 bps, confidence 100 |
| Reasoning | Release notes confirm the dashboard shipped before the 14 Dec deadline, and analytics show 1,284 weekly active users between 8–14 Dec, exceeding the 1,000 target. |
| Settlement | Claimant bond of 1,000,000 units returned in full (unchallenged) |

Try the same flow in the [live app](https://jackbit45.github.io/verdictboard/): evaluate the prefilled claim, add counter-evidence to see the challenged state, or clear the evidence for the unproven path. The page is an honest preview of the contract logic; the binding verdict happens on-chain.

## Use cases

- **Prediction markets** — resolve outcomes from evidence, not one operator's say-so.
- **Grant milestone reporting** — claims bonded and challengeable before funds move.
- **Content verification** — fact claims with counter-evidence, judged transparently on-chain.

## Repository

- `index.html` — the VerdictBoard frontend (static, no build step).
- `fact_oracle.py` — the FactClaimOracle Intelligent Contract source.
- `logo.png` — project logo.

Built for GenLayer Season 2. Studio testnet demo — bonds are ledger units inside the contract, no real funds involved.
