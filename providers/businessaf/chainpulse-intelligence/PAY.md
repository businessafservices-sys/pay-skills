---
name: chainpulse-intelligence
title: "ChainPulse Intelligence"
description: "On-demand mined Base transaction observations including execution status, block details, gas fees and ERC-20-style transfer events, with single and batch reports, evidence links and explicit limitations."
use_case: "Use for inspecting mined Base transactions, decoding transfer events, reconciling fees and gathering transaction evidence for wallets, payment operations and blockchain automation workflows."
category: finance
service_url: https://chainpulse-intelligence.risskit20.workers.dev
openapi:
  path: openapi.json
---

> Contribution draft: current live payment rail is Base USDC only. Solana USDC integration and live catalog compatibility validation are required before opening the upstream pull request. The OpenAPI sidecar will be added from the verified production API.

Use the free preview to check whether a transaction is mined before paying. Use a single report for one hash or a batch for 2–5 unique hashes when appropriate. Reports describe observed chain data and do not guarantee finality, identity, token legitimacy or transaction safety. Do not resubmit a fresh authorization when settlement is uncertain.

Support: businessaf.services@gmail.com
