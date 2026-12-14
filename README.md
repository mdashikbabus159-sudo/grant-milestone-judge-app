# GrantMilestoneJudge — App

![GrantMilestoneJudge logo](logo.png)

**Live demo:** https://mdashikbabus159-sudo.github.io/grant-milestone-judge-app/

AI-judged milestone escrow: lock GEN against plain-language criteria, validators fetch evidence and release or refund by consensus.

This repository is the **web app / demo** for GrantMilestoneJudge. The Intelligent Contract source, tests and deploy scripts live in the contract repository:
https://github.com/mdashikbabus159-sudo/genlayer-grant-milestone-judge

## Product

GrantMilestoneJudge is a GenLayer app for grant and freelance milestone payments:

1. A funder locks GEN in escrow against plain-language acceptance criteria, a named grantee and a deadline; criteria are frozen at funding (`create_grant`).
2. Only the grantee submits public evidence before the deadline.
3. Anyone triggers `evaluate()`: GenLayer validators fetch the evidence page and run an LLM jury against the frozen criteria, agreeing on the verdict through a custom validator (verdict-only consensus, rationale stored on-chain, evidence treated as untrusted data).
4. **APPROVED** releases escrow to the grantee; a first **REJECTED** keeps funds locked with one appeal on new evidence; appeal REJECTED or expiry without submission refunds the funder. Escrow moves exactly once.

## How to use the demo

Open the live demo and walk the lifecycle simulator:

1. **Fund escrow** — review title, criteria, amount; click *Fund escrow*.
2. **Submit evidence** — evidence URL as the grantee; click *Submit evidence*.
3. **Run AI jury** — click *Run AI jury* to see the verdict and settlement.
4. **Appeal** — choose "Weak / incomplete" evidence to see REJECTED, then appeal with improved evidence and run the jury again; a second rejection refunds the funder.

The header reads live Studionet block height from Studio RPC when reachable.

## On-chain deployment

- Contract (Studionet, chain 61999): [`0x75Aed95527adc42bC6A5ff857FB273b6C040b67D`](https://explorer-studio.genlayer.com/address/0x75Aed95527adc42bC6A5ff857FB273b6C040b67D)
- Deploy tx: https://explorer-studio.genlayer.com/tx/0xbb6a21fb8bc1f577ac3240885636f727e1277c58979d3578a12e1c101b87b95b
- Live-tested grant #1 jury approval (APPROVED_RELEASED): https://explorer-studio.genlayer.com/tx/0xe6d5b70f1d0846ed7e3b64cf34d43e4a639c5a143a0aef30df82c2c1c1c8fa2c
- Contract repo: https://github.com/mdashikbabus159-sudo/genlayer-grant-milestone-judge

## Run locally

Static site, no build step:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## License

MIT
