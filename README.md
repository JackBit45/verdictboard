# VerdictBoard

Bonded fact-claim resolution on GenLayer. Post a claim with evidence and a bond; anyone may challenge with counter-evidence and a bond; GenLayer validators judge evidence-only and settle **supported / refuted / unproven** (supported: claimant takes both bonds; refuted: challenger takes both; unproven: both refunded).

- Live app: https://jackbit45.github.io/verdictboard/
- Intelligent Contract (GenLayer Studio): `0x25CFa2452612ACD49CB6D0F238dA1349F1bEC1bA` — https://explorer-studio.genlayer.com/address/0x25CFa2452612ACD49CB6D0F238dA1349F1bEC1bA
- Contract source: `fact_oracle.py` (deterministic shell OPEN -> CHALLENGED -> RESOLVED around a non-deterministic validator core; equivalence: outcome exact, support_bps ±1000, confidence same band; claim/evidence fenced as data against prompt injection)
- Demo case resolved on-chain: supported, 10000 bps, confidence 100.

Use cases: prediction markets, grant milestone reporting, content verification — anywhere a disputed fact needs a bonded, auditable verdict instead of one trusted referee.
