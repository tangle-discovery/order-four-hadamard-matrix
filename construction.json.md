# Construction: real Hadamard matrix, order four

Claim: known reference (Sylvester construction, `claims: "known"`). Classification: reference reproduced, not an improvement or novelty claim. Certificate tier: exact (integer arithmetic in the frozen checker; no sampling).

Verified locally with the pinned frozen verifier bytes (`verifier.py` -> `checker.py`): verdict `verified`, order 4, 6 pairs checked, matrix sha256 `f7849de523627173adbcebd76b49a6d04ca2c7b1bfa94dbd735f0cf0d10dd8ea`, exit 0. Score 4.0, equal to the reference (no improvement claimed).

```json
{"program": "hadamard-open-order", "field": "real", "instance": "4", "value": 4, "claims": "known", "artifact": {"order": 4, "rows": [[1, 1, 1, 1], [1, -1, 1, -1], [1, 1, -1, -1], [1, -1, -1, 1]]}}
```
