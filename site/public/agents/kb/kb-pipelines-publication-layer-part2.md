---
id: kb-pipelines-publication-layer
title: Publication Layer (part 2/2)
updated: 2026-12-12
source: Mike Jones public knowledge base (https://mikejones.online/llms.txt)
---

# Publication Layer (part 2/2)

### Adapter: mikejones.online content.ts (built 2026-09-25, staged for approval)

Second leg. ~/dev/MJ_Online/site/scripts/kb-to-content.mjs reads KB//*.md directly (read-only input; the generator never writes into KB/), keeps only and renders them into a KB:BEGIN/KB:END region at the end of site/src/lib/content.ts — a generated region inside the hand-maintained file. Everything outside the region stays hand-edited; the page-by-page mapping (generated vs hand-maintained, and why) lives in the generator's FIELD MAP header comment. Today the only public: yes page is ccar-f-certification → generated export certifications (name, abbrev, issuer, issued/issuedDisplay, expires, proofUrl, scope — parsed from the page's Fact|Value table with per-field provenance). resume.astro renders it in Recognition; the hardcoded cert line How to run. ` cd ~/dev/MJ_Online/site node scripts/kb-to-content.mjs # dry run — summary only, writes nothing node scripts/kb-to-content.mjs --stage # writes site/content.staging/ ONLY node scripts/publish-content.mjs # plan — what --apply would do node scripts/publish-content.mjs --apply # AFTER Mike approves the staged diff: ` The commit is the approval gate: publish-content.mjs commits after approval and never pushes — git push is Mike's manual step (Cloudflare Pages auto-deploys on push to main). First publish includes the plumbing (generator, publish helper, resume.astro, site/.gitignore); later publishes need only site/src/lib/content.ts. Safety rails: apply refuses when the working tree's content.ts has hand-edits staging didn't start from, builds before committing, and verifies the commit contains exactly the intended paths. First run (2026-09-25). 12 KB pages read → 1 cert entry (ccar-f-certification). Staged diff = introduction of the generated region only; every generated value already matches the hand-maintained file (the cert work landed on the site in the t_90718efd run, before the KB backfill — the untouched), the rendered resume cert line is unchanged, and a negative test confirms apply refuses on a drifted working tree. To add a generated field. Mike marks the source page public: yes, then an adapter is registered for it in kb-to-content.mjs (the ADAPTERS table). A public: yes page with no adapter is reported as unmapped and emits nothing — default-deny is preserved.

### Related

resilient-tomorrow — RT footer dead Bluesky/LinkedIn buttons (out of scope, flagged) generator-registry — this layer is the reader side; that page is the writer side rag-corpus-design-2026-10-21 — the RAG leg's design-of-record; its Layer-A law supersedes this page's pilot decision point
