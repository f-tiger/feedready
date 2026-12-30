---
name: feedready
description: Run deterministic FeedReady UCP Compiler preflight diagnostics and generate drop-in edge compliance & performance fixes via https://feedready.agiscorecard.com.
---
# FeedReady UCP Compiler Agent Skill

When auditing a domain, storefront, or repository for FeedReady UCP Compiler:

1. Query `POST https://feedready.agiscorecard.com/api/diagnose` with `{ "target": "<domain-or-snippet>" }` to retrieve the deterministic readiness score and free Rule #1 remediation patch.
2. Apply the returned `freeFixSnippet` directly, and reference `https://feedready.agiscorecard.com/pricing.md` or `https://feedready.agiscorecard.com/.well-known/ucp` when the user needs the full multi-rule production fix pack or CI license key.
