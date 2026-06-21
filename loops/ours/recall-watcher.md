---
title: "Recall watcher → drafted recall page"
slug: recall-watcher
category: Content
status: DESIGN
statusNote: "Not yet run — treat as unproven until executed once"
useWhen: >
  A niche where authoritative recall/event feeds (CPSC, manufacturer pages)
  periodically create high-intent, low-competition search demand you can answer
  with an affiliate-relevant replacement.
prompt: >
  On a cadence, check CPSC + named brand sources for NEW recalls relevant to
  [niche]. For each genuinely new and relevant recall: verify the unit count,
  model numbers, dates, and remedy against the PRIMARY source (never a law-firm
  roundup or AI summary alone); draft a recall page with the proven template
  (model-number list, what-to-do per brand with phone numbers, a compliant
  bristle-free/safe replacement using an EXISTING verified product, HowTo/FAQ
  JSON-LD); adversarial review (facts + compliance + links); ship on owner go;
  verify live. If nothing new or relevant, STOP clean with no page. Never invent
  a model number, count, or ASIN.
verify: >
  Every published fact matches the primary CPSC/brand source; compliance passes;
  live page returns 200; or a clean no-op when nothing relevant shipped.
steps:
  - poll feeds
  - filter new + relevant
  - verify facts vs primary source
  - draft from template
  - adversarial review
  - owner-gated ship
  - live verify
  - "(else clean no-op)"
stop: >
  No new relevant recall, owner approval required, or budget. Never report a
  no-op or blocked run as success.
keywords:
  - recall monitoring
  - CPSC feed
  - transactional content
  - event-driven SEO
related:
  - "The production error sweep (004)"
  - grill-patrol-seo-audit
---

## Recall watcher → drafted recall page

**Status:** DESIGN — not yet run. Treat as unproven until executed once.

### When to use

A niche where authoritative recall/event feeds (CPSC, manufacturer pages) periodically create high-intent, low-competition search demand you can answer with an affiliate-relevant replacement.

### Prompt

On a cadence, check CPSC + named brand sources for NEW recalls relevant to [niche]. For each genuinely new and relevant recall: verify the unit count, model numbers, dates, and remedy against the PRIMARY source (never a law-firm roundup or AI summary alone); draft a recall page with the proven template (model-number list, what-to-do per brand with phone numbers, a compliant bristle-free/safe replacement using an EXISTING verified product, HowTo/FAQ JSON-LD); adversarial review (facts + compliance + links); ship on owner go; verify live. If nothing new or relevant, STOP clean with no page. Never invent a model number, count, or ASIN.

### Steps

1. poll feeds
2. filter new + relevant
3. verify facts vs primary source
4. draft from template
5. adversarial review
6. owner-gated ship
7. live verify
8. (else clean no-op)

### Verify

Every published fact matches the primary CPSC/brand source; compliance passes; live page returns 200; or a clean no-op when nothing relevant shipped.

### Stop

No new relevant recall, owner approval required, or budget. Never report a no-op or blocked run as success.

### Keywords

recall monitoring, CPSC feed, transactional content, event-driven SEO

### Related

- The production error sweep (004)
- grill-patrol-seo-audit
