# Keepspan

Two custodians independently sign their policy text for the same day-zero record. GenLayer interprets relative deadlines, amendments and suspensions. Day values are integers from 0 through 36,500. The contract intersects the effective obligations, retaining contradictions rather than silently selecting one side.

A redundant earlier minimum or later ceiling does not change a party's effective bounds. Validators must match both parties' normalized constraints and hold flags. Missing upper bounds, active holds, uncertain text and contradictory periods prevent authorization. Only the first custodian can activate a compatible window. Either party can freeze it with a notice. The permits view checks an inclusive proposed day and rejects a frozen window.

This is a policy decision record. It cannot delete external data, prove the supplied day is today's date, authenticate an external event or provide a legal determination. Submit only public examples.

## StudioNet 61999

[Contract 0x56a46CfEC568A7ACa59A996F107040267d8e5AAf](https://explorer-studio.genlayer.com/address/0x56a46CfEC568A7ACa59A996F107040267d8e5AAf) · [Source](contract.py) · [Receipts and final states](evidence.json) · [Inputs](cases.json)

| Transaction | Outcome |
| --- | --- |
| [deploy](https://explorer-studio.genlayer.com/tx/0x4d88eeeddd82de9d12dc83122a265c7275f6254e096c5374047307a9d22a6278) | Deploy |
| [open0](https://explorer-studio.genlayer.com/tx/0x8a128b3f98becae01efce6c577c31fdd678c067ebbe90d3a0b2ce843eb9a1118) | Register first case |
| [review0](https://explorer-studio.genlayer.com/tx/0x6b34a8da9f0f8f4a6c9fd2bddc23829e1a514e257d4fc945885f1dd3be590bd5) | COMPATIBLE |
| [act0](https://explorer-studio.genlayer.com/tx/0xe7f191fafb947ce10d55ba8a61b189388762ada67a8ea1b855f62c18af95f3dc) | AUTHORIZED |
| [open1](https://explorer-studio.genlayer.com/tx/0x82b1e2c6c6af9524f1c3f192274f927a80b8d5566750a73ce4268afd9355e565) | Register second case |
| [review1](https://explorer-studio.genlayer.com/tx/0xb3f1d3a5472a1525d70cae7609e60ed0ec1f91f8454256335d0b5bdaa35251d5) | CONFLICT |
| [act1](https://explorer-studio.genlayer.com/tx/0xe757aab8f99bc0a279e8b3dc4c6f12ad08fff2db3d688b96aa360618986fa8f3) | Expected rejection · CLOSED |
| [wrongRole](https://explorer-studio.genlayer.com/tx/0x9a1b3edf7822822661a638a4c1e6f6d8af6b3762ba37c41863ee28460170db23) | Expected rejection · PEER |

The first signer calls `lodge_policy(tag, peer, payload)`. The key combines the lowercase signer address, a slash and the tag. The invited signer calls `bind_policy(key, payload)`. Both payloads are JSON arrays of strings, up to 400 characters per line. Only an approved decision enables `authorize_window(key)`. Query `record(key)` for the public inputs and result.

Each validator reruns the prompt and compares the serialized, normalized business decision. A different decision rejects the proposal. Agreement on an inconclusive observation produces REVIEW and prevents activation. Invalid model output may fail execution. Without this step the parties would have to agree on an outside interpreter or supply preclassified facts. Wallet signatures establish who submitted each account of events. They cannot guarantee truth or rule out prompt manipulation.

## Reproduce

Use Node 24, Python 3.12 and genvm-lint.

```sh
npm ci
npm test
npm audit
genvm-lint check contract.py --json
npm run verify
```

Local tests inject observations to isolate equivalence and state transitions. Verification is read-only. It checks source bytes, transaction senders, call arguments, normal consensus, validator votes for both reviews, expected errors and finalized state. The runner is pinned to the deployed version. [Lint report](lint.json) includes a newer-runner notice.

For a separate deployment use a fresh checkout and move evidence.json aside. Set SIGNER and PEER to distinct disposable StudioNet private keys outside the repository. Run `node live.js --deploy` only when intending to write. Preserve the evidence file and both signers for recovery.

[Earlier source, receipts and instructions](https://github.com/gqzy1/keepspan-genlayer/tree/416d6914e38e9b05f16ef186eba60a52384536d4) · [Earlier deployment](v1/evidence.json)
