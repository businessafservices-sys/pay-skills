---
name: agent-utilities
title: "Business AF Agent Utilities"
description: "Pay-per-request invoice reconciliation, duplicate record cleanup, JSON schema checks, file structure inspection, decimal arithmetic checks and finalized Base USDC transfer reconciliation with structured results."
use_case: "Use for invoice totals and duplicate references, JSON validation, file structure checks, dataset cleanup, precise decimal calculations and matching finalized Base USDC receipts to expected payment records."
category: devtools
service_url: https://business-af-agent-utilities.risskit20.workers.dev
openapi:
  path: openapi.json
---

> Contribution draft: current live payment rail is Base USDC only. Solana USDC integration and live catalog compatibility validation are required before opening the upstream pull request. The OpenAPI sidecar will be added from the verified production API.

Use free preflight, demo, quote and planning endpoints before purchasing. A paid result may report validation failures. For 4–25 invoices use the batch route where inputs qualify. Receipt verification checks finalized native USDC Transfer events on Base; retain the transaction hash and log index for deduplication. Do not submit confidential data during the pilot. The receipt check does not establish identity, ownership, service delivery or compliance.

Support: businessaf.services@gmail.com
