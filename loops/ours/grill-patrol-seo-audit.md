---
title: "Affiliate SEO audit → verified ship"
slug: grill-patrol-seo-audit
category: Content
status: PROVEN
statusNote: "Ran end-to-end 2026-06-20 on grillpatrol.com; shipped PR #28"
useWhen: >
  A content/affiliate site has priority pages, a repeatable build + a compliance
  check, and git-CI deploy; you want to fix the highest-leverage SEO/GEO gaps
  and ship safely.
prompt: >
  VERIFY FIRST, never trust a stale brief or clone. Re-clone origin/main fresh;
  fact-check every claim against the authoritative primary source (e.g. CPSC.gov
  for recalls); verify the live site's current state (don't assume). Rank gaps
  by expected traffic impact. On a branch, patch the highest-leverage gaps
  (stat/freshness fixes, a transactional page for high-intent queries, JSON-LD
  HowTo/FAQ/Org, internal links to orphans). Run build + the repo's compliance
  guard. Run an ADVERSARIAL review of the diff: factual accuracy, affiliate
  compliance (disclosure-above-links, rel=sponsored, no on-page prices), no
  broken links, valid JSON-LD. Fix blockers, re-review. Ship to main
  (auto-deploy) ONLY on owner go; verify live against RAW served HTML. Then
  MEASURE: affiliate clicks / Search Console, and feed findings into the next
  pass. Repeat on cadence (seasonal or when an event hits).
verify: >
  Build + compliance pass; adversarial review returns no blockers; live raw HTML
  shows the change; new page returns 200.
steps:
  - research/verify
  - rank
  - patch (branch)
  - build + compliance
  - adversarial review
  - fix
  - owner-gated ship
  - live verify
  - measure
  - repeat
stop: >
  No high-impact gap remains, owner approval required to ship, or budget
  exhausted. Never report a failed check or blocked ship as success.
keywords:
  - affiliate SEO
  - GEO
  - recall content
  - compliance guard
  - verified ship
related:
  - "The SEO/GEO visibility loop (006)"
  - "The promise-to-proof loop (032)"
  - recall-watcher
---

## Affiliate SEO audit → verified ship

**Status:** PROVEN — ran end-to-end 2026-06-20 on grillpatrol.com; shipped PR #28.

### When to use

A content/affiliate site has priority pages, a repeatable build + compliance check, and git-CI deploy; you want to fix the highest-leverage SEO/GEO gaps and ship safely.

### Prompt

VERIFY FIRST, never trust a stale brief or clone. Re-clone `origin/main` fresh; fact-check every claim against the authoritative primary source (e.g. CPSC.gov for recalls); verify the live site's current state (don't assume). Rank gaps by expected traffic impact. On a branch, patch the highest-leverage gaps (stat/freshness fixes, a transactional page for high-intent queries, JSON-LD HowTo/FAQ/Org, internal links to orphans). Run build + the repo's compliance guard. Run an ADVERSARIAL review of the diff: factual accuracy, affiliate compliance (disclosure-above-links, rel=sponsored, no on-page prices), no broken links, valid JSON-LD. Fix blockers, re-review. Ship to main (auto-deploy) ONLY on owner go; verify live against RAW served HTML. Then MEASURE: affiliate clicks / Search Console, and feed findings into the next pass. Repeat on cadence (seasonal or when an event hits).

### Steps

1. research/verify
2. rank
3. patch (branch)
4. build + compliance
5. adversarial review
6. fix
7. owner-gated ship
8. live verify
9. measure
10. repeat

### Verify

Build + compliance pass; adversarial review returns no blockers; live raw HTML shows the change; new page returns 200.

### Stop

No high-impact gap remains, owner approval required to ship, or budget exhausted. Never report a failed check or blocked ship as success.

### Keywords

affiliate SEO, GEO, recall content, compliance guard, verified ship

### Related

- The SEO/GEO visibility loop (006)
- The promise-to-proof loop (032)
- recall-watcher
