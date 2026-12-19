# Keepspan

Two custodians can reproduce a joint deletion window without letting either one silently pick the operative clause. Lower bounds combine by maximum, upper bounds by minimum. A shared endpoint is valid. Every contradictory floor and ceiling is returned as an index pair. A missing ceiling yields null and prevents approval. This primitive handles a closed vocabulary and relative days only. It does not interpret law, authenticate a policy or delete records.

## Protocol

For the same record from day zero classify each retention clause. A keep at least 30 days, B keep at least 90 days, C delete by day 30, D delete by day 60, E delete by day 120. Other or multiple rules means ?.

Call `reconcile(tag, payload)` with a unique alphanumeric tag (1–32 characters) and a JSON-encoded array of strings. Use 2–6 entries, each nonblank and at most 200 characters, total payload at most 2000. See [examples](cases.json). Indices start at zero. Read `record(lowercaseSender + "/" + tag)` at LATEST_FINAL. Empty string means absent. Only the creator can call `seal(key)` once on OPEN. Sealing freezes the decision without executing external actions.

Each validator repeats semantic extraction independently and compares every ordered code with the leader. A different valid code at any position fails equivalence. Invalid lengths or types fail validation. A consensus question mark blocks the record. The deterministic solver derives the proof and status after agreement. Consensus cannot establish whether submissions are truthful. Adversarial text and correlated model mistakes remain risks. No external factual assertion or off-chain service is needed.

## Stable StudioNet 61999

[Contract 0x35C45451F8971b9ea178Cf88490c3970F12eBDfd](https://explorer-studio.genlayer.com/address/0x35C45451F8971b9ea178Cf88490c3970F12eBDfd) · [Source](contract.py) · [Receipts and final reads](evidence.json) · [GenVM check](lint.json)

SHA-256 `1d02452e71e317189cf6c78115be5cc7166665309758c6a94f96ef8894a8722e`

| Operation | Transaction | Expected outcome |
| --- | --- | --- |
| deploy | [0x93a83329e8…](https://explorer-studio.genlayer.com/tx/0x93a83329e85eea73832ebe3d37800877173b79e0fb22a2ed3617650cf759c0af) | SUCCESS |
| entry0 | [0x1cb635fddf…](https://explorer-studio.genlayer.com/tx/0x1cb635fddfcf6936ad820127e7c0b36a58dcf97a7d9872239c836637c5b8a76f) | SUCCESS → OPEN |
| entry1 | [0xb4ca0ce850…](https://explorer-studio.genlayer.com/tx/0xb4ca0ce850e0aa048d81facf5194e49bf3a4ec30f2bfac2d0e6f9bedd3569663) | SUCCESS → BLOCKED |
| seal | [0xac266e75f3…](https://explorer-studio.genlayer.com/tx/0xac266e75f3c91391ef0ea587814e6b82cb863b1305a5d8414565bff4b6b976e3) | SUCCESS → SEALED |
| duplicate | [0x1b7f206a03…](https://explorer-studio.genlayer.com/tx/0x1b7f206a03cfdf8b11bf1d0021553ad2c347d1e2c6506b0293ee37d0d81ea605) | ERROR / EXISTS |
| blocked | [0x7044eb236f…](https://explorer-studio.genlayer.com/tx/0x7044eb236fcc4628afe958b69d13e24788bacbe4a9d9fffe36b146c3dc763406) | ERROR / CLOSED |

During testing the RPC rejected concurrent submissions with NonceTooLow (expected 5, actual 4), before returning a hash. The deployment driver now serializes writes. Successful writes require FINALIZED, MAJORITY_AGREE, normal execution and SUCCESS. Expected rejections require finalized majority agreement and the precise error. The verifier checks sender, target, calldata, deployed bytes and both final states.

## Reproduce

Use Node 24, Python 3.11+ and the official genvm-lint CLI.

```sh
npm ci
npm test
genvm-lint check contract.py --json
npm run verify
```

Verification is read-only. For a fresh deployment in a separate checkout, move evidence.json aside, supply a disposable StudioNet key through the SIGNER environment variable and run `node live.js --deploy`. Keep the same signer to resume. Never commit credentials. The driver limits fees, checks zero gas price and requests Studio credits when necessary. A replacement deployment needs new evidence. If consensus stalls, inspect the receipt before retrying.
