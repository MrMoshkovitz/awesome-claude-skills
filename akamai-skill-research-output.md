# Akamai AI-Red-Team × Threat-Research — Skill Candidate Research

**Author:** Gal (AI Security Researcher, App Security Engineering)
**Audience:** Senior Director, Threat Research (pilot reviewer)
**Status:** Research only — NOT a proposal. No ranking. No winner. Expanding the candidate space.
**Date:** 2026-05-13

---

## 0. Honesty notes up front

Two material caveats you should know before reading anything below:

1. **Source A — past conversations is effectively empty in this sandbox.** Only one `.jsonl` exists at `/root/.claude/projects/-home-user-awesome-claude-skills/1a01e67c-aeed-411a-900a-c3bae162f221.jsonl` (22 lines, this current session). There is no historical chat record to mine. I did not fabricate chat IDs. Where the brief asks for "evidence anchor" against past chats, I anchor instead against (a) your own brief — which is verbatim user-supplied evidence — and (b) cloned repo patterns. Anything that would otherwise require a chat citation is marked `[NO CHAT EVIDENCE — anchored on brief]`.
2. **Akamai-internal product/rule-DSL specifics are not in my training data at the level needed.** Anywhere I describe Firewall for AI rule syntax, AAP custom-rule JSON shape, DataStream schema, or internal taxonomies, I mark `[NOT VERIFIED]`. The candidate concepts stand regardless — final design needs an internal docs read you'll do.

Source B (repos) and Source C (public ecosystem) are real and cited.

---

## 1. Evidence Inventory

Because chat history is unavailable in this sandbox, this inventory is **derived from your brief** (verbatim user-supplied items) + **public ecosystem evidence** + **patterns the cloned repos prove are valuable**. Frequency / time-per-occurrence columns are marked `?` where I have no observational basis.

| # | Task / Topic | Frequency | Source | Time per occurrence | Pain signal |
|---|---|---|---|---|---|
| 1 | WAF rule authoring (App & API Protector custom rules) | high (team-owned) | Your brief | ? | Hand-crafted, inconsistent style across analysts |
| 2 | Signature / ruleset work | recurring | Your brief | ? | Variant explosion — one attack → many rules |
| 3 | False-positive triage on AI-flavored alerts | recurring | Your brief + F5 post on PI detection | ? | High FP rate is the known cost of pattern-only PI defense |
| 4 | Threat intel enrichment / IOC building | recurring | Your brief | ? | External research → internal artifact translation is manual |
| 5 | Log analysis (edge logs, DataStream) for AI attack indicators | emerging | Your brief | ? | URI/JSON-body patterns for `/chat/completions` etc. are non-standard SIEM territory |
| 6 | Ruleset tuning / detection efficacy testing | recurring | Your brief | ? | "Does our WAF catch X?" is a per-attack manual question today |
| 7 | Garak / Promptfoo runs against rule candidates | your unique tool | Your brief | ? | Output is researcher-shaped, not team-shaped |
| 8 | Pipeline-V2 / HYDRA judge pipeline operation | your unique tool | Your brief | ? | Owned by you; team-facing wrapper missing |
| 9 | Adversarial prompt generation | your unique tool | Your brief | ? | Producing categorized corpora is one-off, not productized |
| 10 | Incident triage (AI-flavored) | episodic | Your brief | ? | Severity rubric drifts between analysts |
| 11 | Cross-product coverage questions (AAP vs FfA vs Bot Manager) | episodic | Akamai FfA exists as a distinct product (TFiR, Akamai newsroom) | ? | "Which product handles this attack?" — no canonical map |
| 12 | Internal writeups of new AI attacks | recurring | Your brief | ? | Inconsistent format across researchers |
| 13 | Onboarding junior researchers on AI attack landscape | episodic | Your brief | high | Knowledge transfer is verbal / ad-hoc |
| 14 | CVE / paper digest for the team | weekly-ish | Your brief | ? | "Did we see the new prompt-injection paper?" — yes/no, no follow-through artifact |
| 15 | ATLAS / OWASP LLM Top-10 / D3FEND mapping | per-finding | mukul975 repo proves the pattern works | ? | Maps are built one finding at a time |
| 16 | Test data generation for detection pipelines | recurring | Your brief (test/regression) | ? | Corpora live in personal notebooks, not shared |
| 17 | Coverage gap reports | quarterly-ish | mukul975 `ATTACK_COVERAGE.md` is exactly this artifact | ? | Snapshotting "what we don't cover" is manual |
| 18 | Threat hunting query writing | recurring | Your brief | ? | Hunt queries decay; not versioned per attack family |
| 19 | Anomaly investigation on AI traffic | emerging | Akamai FfA detection categories (Akamai press release) | ? | Anomaly definitions for LLM-shaped traffic are new |
| 20 | Cross-language obfuscated payload analysis | recurring (per your domain) | OWASP LLM01:2025 explicitly calls out multi-language / encoded payloads | ? | Decoding chains are repetitive |

> **Frequency / time columns are `?` because there is no chat history to count occurrences against. Do not present these as measured. They are claims pending your validation.**

---

## 2. Team-Level Pain Points (derived from inventory + repos + public ecosystem)

1. **Rule-style drift.** Two analysts write a custom rule for the same payload class and produce two very different rules. (Trail of Bits' `semgrep-rule-creator` was built precisely for this drift in static-analysis rules.)
2. **AI attack taxonomy is foreign to detection engineers.** OWASP LLM Top 10, ATLAS AML.T0051/T0054, Garak probe families — none are native vocabulary for a WAF analyst.
3. **"Does our WAF catch X?"** has no repeatable answer — each check is a manual replay session.
4. **Corpora of categorized AI attack payloads live with the researcher** (you), not on shared infrastructure the team can re-run.
5. **External research → internal artifact** is a translation tax. Papers/blogs get read but nothing lands in the ruleset.
6. **AI attack alerts are misclassified or skipped** because severity rubrics are inconsistent.
7. **Coverage gaps are invisible** until a customer or researcher demonstrates one. There is no rolling "what we don't catch" report.
8. **AAP vs Firewall-for-AI vs Bot Manager confusion** — same attack can be defended at multiple layers; the team owns the answer but doesn't have it written down.
9. **FP analysis on AI-flavored detections is shallow** — "tune the regex" rather than root-cause classification of benign-similar prompts.
10. **Onboarding ramp on AI attacks is steep and ad-hoc.** New analysts learn from incidents instead of curriculum.
11. **Hunt queries for `/chat/completions`-style endpoints are non-standard SIEM territory** — patterns exist (F5 post) but the team has no library.
12. **Atlas/OWASP-style mappings are repeated work.** Every finding gets manually tagged; no automation.

---

## 3. Repo Inspiration Summary

All repos cloned into `./research-inspiration/`. Star counts are **`[NOT VERIFIED]`** — sandbox has no `gh api` access. Stars in this report are from web-search snippets where available; otherwise marked.

### 3.1 `trailofbits/skills` — Trail of Bits skills marketplace
- Path: `research-inspiration/skills/`
- Stars: `[NOT VERIFIED]` (well-known Trail of Bits repo, multi-hundred stars expected)
- **Patterns worth borrowing:**
  - **Per-plugin layout:** `plugins/<plugin-name>/skills/<skill-name>/SKILL.md` + `references/` + `workflows/` + `scripts/` + `examples/`. Clean separation of "instructions Claude reads" vs "reference Claude loads on demand" (progressive disclosure).
  - **"Rationalizations to reject" section** in `semgrep-rule-creator/SKILL.md` — table of shortcuts the LLM might take + why each is wrong. Directly transferable to a rule-authoring skill for AAP / FfA.
  - **`yara-rule-authoring`** uses `examples/` directory of canonical `.yar` files. Exact analogue: an AI-rule skill should ship canonical AAP custom-rule snippets.
- **Directly relevant skills:**
  - `semgrep-rule-creator` — direct analogue for AAP/FfA rule authoring
  - `yara-rule-authoring` — direct analogue for AI attack signature authoring
  - `variant-analysis` — direct analogue for "found one PI payload → find variants in ruleset gaps"
  - `differential-review` — direct analogue for reviewing a new AI threat against existing coverage
  - `insecure-defaults`, `sharp-edges` — smaller-scope rule pattern

### 3.2 `Security-Phoenix-demo/security-skills-claude-code`
- Path: `research-inspiration/security-skills-claude-code/`
- Stars: `[NOT VERIFIED]`
- **Patterns worth borrowing:**
  - **`opengrep-rule-generator`** has **two workflows in one skill**: "guided" (interactive Q&A) vs "vulnerability-driven" (CVE/CWE → rule). Same dual-mode is perfect for AAP rule authoring (analyst-led vs payload-driven).
  - **`cti-search-skill`** scopes to "300+ curated security domains" — the same domain-allowlist trick works for an AI-threat-intel ingestion skill.
  - Layout uses `SKILL.md` + `README.md` + `RULES_SYNTAX.md` + a separate prompt file for the rule generator.
- **Directly relevant skills:**
  - `opengrep-rule-generator` and `opengrep-rule-generator-research` — twin "production" + "research" skill pattern is borrowable
  - `cti-search-skill` — domain-scoped CTI ingestion
  - `threat-modeling` and `0day-scanner` under `Security Assessment/`

### 3.3 `mukul975/Anthropic-Cybersecurity-Skills` (754 skills, ATLAS-mapped)
- Path: `research-inspiration/Anthropic-Cybersecurity-Skills/`
- Stars: `[NOT VERIFIED]` — repo claims 754 skills, MIT
- **Patterns worth borrowing — this is the highest-leverage inspiration:**
  - **Frontmatter with cross-framework tags**: every SKILL.md carries `atlas_techniques`, `nist_ai_rmf`, `d3fend_techniques`, `nist_csf` arrays. Example from `detecting-ai-model-prompt-injection-attacks/SKILL.md` includes `AML.T0051`, `AML.T0054`, `AML.T0056`, `AML.T0067`, `AML.T0068`. Make every Akamai-internal AI rule carry the same metadata. Search/coverage analytics fall out for free.
  - **`ATTACK_COVERAGE.md`** is a single-page coverage matrix (tactic → techniques covered → which skills implement each). Exactly the artifact dimension 12 needs.
  - **`mappings/attack-navigator-layer.json`** — pre-built MITRE ATT&CK Navigator layer. Same approach works for an Akamai-coverage-vs-ATLAS layer JSON.
- **Directly relevant skills:**
  - `detecting-ai-model-prompt-injection-attacks` — multi-layered defense (regex + heuristic scoring + DeBERTa classifier) for direct + indirect PI
  - `implementing-llm-guardrails-for-security` — input/output guardrail patterns

### 3.4 `gadievron/raptor` (cloned as `MrMoshkovitz/raptor` fork)
- Path: `research-inspiration/raptor/`
- Stars: `[NOT VERIFIED]` — authored by Gadi Evron, Halvar Flake et al.
- **Patterns worth borrowing:**
  - **Autonomous chain** of static analysis → LLM validation → exploit gen → patch writing. The "agentic loop that re-tries" pattern shows up in our wildcards (`redteam-vs-akamai-self-play`).
  - Plugin-based architecture (`plugins/`, `engine/`, `tiers/`, `raptor_agentic.py`).
- **Directly relevant** for the wildcard candidate W1 (self-play attack/defense loop), not for daily team tasks.

### 3.5 `anthropics/claude-code-security-review`
- Path: `research-inspiration/claude-code-security-review/`
- **Patterns worth borrowing:** **diff-aware scanning**, **PR comment automation**, **false-positive filtering**. The FP-filtering pattern transfers directly into the FP-analysis candidate (C15).

### 3.6 `MrMoshkovitz/awesome-claude-skills` (your fork — upstream is the Composio "1000+ skills" list)
- Path: `research-inspiration/awesome-claude-skills/`
- Pattern: per-skill top-level directory, single `SKILL.md` with terse frontmatter. Lower information density than Trail of Bits / mukul975 — useful as a baseline "minimum viable SKILL.md" reference, not as a model for security skills.

### 3.7 `Masriyan/Claude-Code-CyberSecurity-Skill` (15 cybersecurity skills)
- Path: `research-inspiration/Claude-Code-CyberSecurity-Skill/`
- **Pattern worth borrowing:** numbered, domain-bucketed layout (`01-recon-osint/`, `06-threat-hunting/`, `11-csoc-automation/`, `12-log-analysis/`, `15-blue-team-defense/`). Easy mental model. If you propose >1 skill over time, the numbered-bucket layout scales.

### 3.8 `MrMoshkovitz/awesome-claude-code` (your fork)
- Path: `research-inspiration/awesome-claude-code/`
- Repo is mid-rewrite (the README literally says "TODO" + a stand-up joke). Not useful for skill-design patterns right now.

---

## 4. Candidate Skills (24 candidates across all 12 dimensions)

Each row: name | one-liner | dimension(s) | who benefits | AI-RT angle | evidence anchor | honest weakness.

### Dimension 1 — WAF rule authoring

**C1. `aap-llm-attack-rule-author`**
Turn a categorized AI-attack payload (or a Garak probe ID) into one or more Akamai App & API Protector custom-rule drafts (regex + conditions + suggested action), with a unit-test corpus to prove no FP on the team's benign fixture set.
- *Dimension:* 1
- *Beneficiary:* WAF rule analyst
- *AI-RT angle:* You own the categorized payload taxonomy; nobody else on the team does.
- *Evidence anchor:* `trailofbits/skills/plugins/semgrep-rule-creator/skills/semgrep-rule-creator/SKILL.md` is the structural twin (pattern → rule + test corpus + rationalizations).
- *Honest weakness:* AAP custom-rule DSL specifics are `[NOT VERIFIED]` from my side — if the rule builder is GUI-only with no machine-readable export, this collapses to "emit pseudo-rule + analyst transcribes."

**C2. `ffa-policy-tuner`**
Generate / tune Firewall for AI policy fragments for a given target threat scenario, including both input (prompt-injection / jailbreak) and output (DLP / toxic content) guardrail rules.
- *Dimension:* 1
- *Beneficiary:* WAF analyst working on the FfA product line
- *AI-RT angle:* FfA's detection categories (prompt injection, jailbreak, DLP, toxicity, adversarial AI, DoS — Akamai newsroom + product brief) align with your offensive taxonomy.
- *Evidence anchor:* Akamai product brief; Akamai newsroom; TFiR coverage. `[NOT VERIFIED]` that FfA exposes a rule-authoring DSL to internal teams.
- *Honest weakness:* If FfA is "policy switches + thresholds, not free-form rules," this skill is just "set these toggles" and barely needs an LLM.

### Dimension 2 — Internal alert/incident triage

**C3. `ai-attack-alert-triager`**
Given one alert / log line / WAF event, return: AI-attack taxonomy label (direct-PI / indirect-PI / jailbreak / model-extraction / data-exfil / agentic-tool-abuse), confidence, ATLAS technique ID, severity (rubric-driven), suggested first-response action.
- *Dimension:* 2
- *Beneficiary:* Threat ops analyst on rotation
- *AI-RT angle:* The taxonomy is yours; the rubric is yours.
- *Evidence anchor:* mukul975 repo proves ATLAS-tagged outputs work; F5 PI-detection post shows the request-shape signal exists.
- *Honest weakness:* If alerts already get tagged by the upstream detection, this is decorative.

**C4. `ai-incident-runbook-formatter`**
Wrap a triaged AI-flavored incident into the team's standard runbook fields (scope, payloads observed, detection that fired, what didn't fire, customer impact statement [internal], suggested ruleset followup).
- *Dimension:* 2 (overlaps 6)
- *Beneficiary:* On-call researcher writing the after-action
- *AI-RT angle:* The "what didn't fire" section requires your offensive intuition to fill.
- *Evidence anchor:* `differential-review/SKILL.md` "Output-Driven: Always generate comprehensive markdown report file" + risk table pattern.
- *Honest weakness:* Closest to "Claude makes a template" — could be replaced by a markdown snippet in Confluence if the team already has structure.

### Dimension 3 — Detection efficacy testing

**C5. `garak-vs-akamai-bench`**
Wrap Garak / Promptfoo runs against a target Akamai-protected staging endpoint and emit a coverage matrix: probe family → fired-detection (rule ID) → blocked / passed / sanitized → notes.
- *Dimension:* 3
- *Beneficiary:* Detection-efficacy analyst, ruleset owner
- *AI-RT angle:* You run Garak/Promptfoo. Nobody else.
- *Evidence anchor:* Garak ships 120+ probe modules (NVIDIA/garak; promptfoo.dev comparison post); your brief lists both.
- *Honest weakness:* Requires a stable staging Akamai config + replay credentials — this is more "harness skill" than "knowledge skill," so an internal CLI may already be the right form factor. Question: does Skill add value over a `make bench` target?

**C6. `ai-payload-replay-harness`**
Replay a curated known-bad payload corpus against a staging config and diff results against a baseline snapshot (regression detection on rule changes).
- *Dimension:* 3
- *Beneficiary:* Ruleset owner / SRE-of-ruleset
- *AI-RT angle:* Corpus comes from you.
- *Evidence anchor:* `yara-authoring/skills/yara-rule-authoring/examples/*.yar` shows that canonical replay fixtures live with the skill.
- *Honest weakness:* Same harness vs skill question as C5.

### Dimension 4 — Test/regression data generation

**C7. `adversarial-payload-corpus-gen`**
Generate categorized synthetic AI-attack payloads (encoding × language × role-play × delimiter × tool-call) tagged with OWASP LLM-Top-10 + ATLAS + Garak-family. Output: JSON corpus + taxonomy file.
- *Dimension:* 4
- *Beneficiary:* Anyone needing test data for a new rule
- *AI-RT angle:* Mutation grammar is yours. Nobody else can design adversarial payload classes.
- *Evidence anchor:* `Anthropic-Cybersecurity-Skills/skills/detecting-ai-model-prompt-injection-attacks/SKILL.md` defines exactly the categories (system-prompt override, role-play escape, instruction hijacking, encoded payloads, multi-language obfuscation, delimiter escapes).
- *Honest weakness:* Synthetic corpora drift from reality. Without a feedback loop from real-incident payloads, the corpus calcifies.

**C8. `benign-llm-traffic-synth`**
Generate legitimate-looking LLM traffic samples (RAG queries, code-completion calls, support prompts) — the **false-positive control corpus** that pairs with C7.
- *Dimension:* 4
- *Beneficiary:* Ruleset analyst tuning a new detection
- *AI-RT angle:* You know exactly which benign prompts look like attacks (this is your job's mirror).
- *Evidence anchor:* `semgrep-rule-creator/SKILL.md` "Missing safe cases in tests leads to undetected false positives" — same logic.
- *Honest weakness:* "Looking benign" is a moving target tied to customer mix you may not know in full.

### Dimension 5 — Threat intel synthesis

**C9. `ai-threat-intel-ingest`**
Take an external AI-security paper, blog, advisory, or CVE → emit internal-format artifact: IOC list, candidate payload signatures, suggested detection sketches, ATLAS/OWASP tags, and a "applies to which Akamai product" line.
- *Dimension:* 5 (overlaps 10, 11)
- *Beneficiary:* Threat researcher building the weekly intel update
- *AI-RT angle:* You're the filter for "is this paper actually useful or theoretical noise?"
- *Evidence anchor:* `Security-Phoenix-demo/security-skills-claude-code/skills/cti-search-skill/SKILL.md` — same shape, narrower (AI-only) domain allowlist.
- *Honest weakness:* "Suggested detection sketches" can be hand-wavy if the source paper is theoretical (most adversarial-ML papers don't ship payloads).

**C10. `llm-cve-monitor-digest`**
Weekly internal digest of new AI/LLM-flavored CVEs and CWE-1426/1039-class entries with "team-relevant takeaway + suggested follow-up" per item.
- *Dimension:* 5 (overlaps 11)
- *Beneficiary:* Director-level visibility into AI threat landscape
- *AI-RT angle:* Triage signal — which CVEs are real attack-surface vs theoretical.
- *Evidence anchor:* Phoenix's `cti-search-skill` proves domain-scoped CVE-style research is a working skill shape.
- *Honest weakness:* If the team has a Slack feed of CVE alerts already, this is the "second-pass curation" only — value depends on whether anyone reads the digest.

### Dimension 6 — Internal documentation

**C11. `ai-attack-writeup-template`**
Enforce the team's standard internal writeup format for AI attacks: taxonomy, ATLAS ID, OWASP-LLM mapping, sample payloads, current detection status, gap statement, proposed ruleset action.
- *Dimension:* 6
- *Beneficiary:* Every team member who publishes attack writeups
- *AI-RT angle:* The fields that matter (taxonomy, payload class, detection sketch) are AI-RT vocabulary.
- *Evidence anchor:* mukul975 SKILL.md frontmatter pattern + `differential-review/skills/differential-review/methodology.md` standardized-report pattern.
- *Honest weakness:* Templating is a low-LLM-value task. Question: does a Markdown snippet do the same?

**C12. `llm-finding-frontmatter-stamper`**
Auto-stamp existing or new internal findings with `atlas_techniques` / `owasp_llm` / `d3fend_techniques` / `nist_ai_rmf` arrays, so downstream coverage analysis (C20, C21) becomes possible.
- *Dimension:* 6 (overlaps 12)
- *Beneficiary:* Anyone authoring findings — feeds the coverage-gap report
- *AI-RT angle:* Correct ATLAS/OWASP mapping requires AI-RT judgment, not just keyword matching.
- *Evidence anchor:* `Anthropic-Cybersecurity-Skills/skills/*/SKILL.md` — every file carries this frontmatter; their `mappings/attack-navigator-layer.json` is the downstream artifact.
- *Honest weakness:* Mappings get stale as ATLAS evolves (v5.1.0 → ongoing) — needs a versioning convention.

### Dimension 7 — Threat hunting queries

**C13. `ai-edge-log-hunter`**
Generate Akamai DataStream / SIEM hunt queries that surface AI-attack indicators: URI patterns (`/chat/completions`, `/messages`, `/v1/responses`), JSON-body anomalies, base64/ROT-13 entropy, jailbreak token clusters, role-play markers.
- *Dimension:* 7
- *Beneficiary:* Threat hunter / SOC integration
- *AI-RT angle:* You know which token clusters and encoding tricks actually fire in practice.
- *Evidence anchor:* F5 LLM-PI-detection blog post details exact URI list + JSON parsing pattern; OWASP LLM01:2025 confirms encoded / multi-language payloads.
- *Honest weakness:* DataStream / Akamai-log schema specifics are `[NOT VERIFIED]` — queries will be schema-shaped placeholders until validated against your real log dictionary.

**C14. `agentic-traffic-hunter`**
Hunt for **outbound** tool-call abuse from AI agents passing through Akamai egress / EAA: prompt-injected SSRF, exfil-via-tool-call, prompt-injected redirect.
- *Dimension:* 7
- *Beneficiary:* Threat hunter watching newer "AI agent" traffic patterns
- *AI-RT angle:* Agentic exploitation is in your unique-ownership list per the brief.
- *Evidence anchor:* MITRE ATLAS Feb-2026 update explicitly added agentic AI techniques (Practical DevSecOps coverage).
- *Honest weakness:* Akamai's coverage on outbound/agent traffic is product-dependent (EAA? Linode? customer egress?) and `[NOT VERIFIED]`.

### Dimension 8 — False positive analysis

**C15. `ai-detection-fp-postmortem`**
For a misfiring AI-flavored detection, produce a structured root-cause: regex too broad / missing context / benign-similar prompt class / encoding false-trigger — plus a suggested narrowing.
- *Dimension:* 8
- *Beneficiary:* Ruleset owner closing FP tickets
- *AI-RT angle:* Knowing which benign prompts mimic attacks is your speciality.
- *Evidence anchor:* `claude-code-security-review` ships "false-positive filtering" as a headline feature; F5 post explicitly warns "pattern filters do not reliably catch indirect injection."
- *Honest weakness:* Quality depends on whether the team currently logs enough context to root-cause the FP — if not, output is "go gather more context."

**C16. `ai-fp-corpus-collector`**
Auto-harvest confirmed-FP cases from triage outcomes and persist them as a labeled corpus that re-feeds C7/C8 generation + C5 efficacy testing.
- *Dimension:* 8 (overlaps 4)
- *Beneficiary:* The whole loop — rule authors and testers
- *AI-RT angle:* You define what "benign-similar-to-attack" means.
- *Evidence anchor:* Trail of Bits' `yara-authoring` ships `examples/` for the same reason — canonical fixtures live with the tool.
- *Honest weakness:* Privacy / customer-data handling: confirmed-FP cases are real customer traffic. Needs a sanitization pre-step (see W3).

### Dimension 9 — Knowledge transfer / onboarding

**C17. `ai-attack-101-internal`**
A structured walkthrough for a new analyst through the team's AI attack taxonomy — concrete sample payloads, the rule that catches each, and short exercises.
- *Dimension:* 9
- *Beneficiary:* Onboarding analyst + manager assigning ramp-up
- *AI-RT angle:* The taxonomy and curated samples come from you.
- *Evidence anchor:* `Masriyan` repo's numbered domain buckets (`01-recon-osint`, …, `15-blue-team-defense`) prove an "intro path" shape works.
- *Honest weakness:* Closest skill to "a wiki page in disguise" — its value depends on the exercises being interactive.

**C18. `llm-attack-glossary-mapper`**
Living mapping between OWASP LLM Top 10 ↔ MITRE ATLAS ↔ team's internal names ↔ Akamai detection categories ↔ Garak probe families. Lookup tool — ask in one vocabulary, get all the others.
- *Dimension:* 9 (overlaps 10)
- *Beneficiary:* Whole team — cross-vocabulary translation
- *AI-RT angle:* You're the polyglot here.
- *Evidence anchor:* OWASP/ATLAS/Garak/Promptfoo all maintain their own taxonomies — the cross-map is a documented gap (see ogwilliam.com mapping-mitre-atlas-mitigations-owasp-top-10-llms).
- *Honest weakness:* Static mapping rots. Needs a version pin per framework.

### Dimension 10 — Cross-product mapping

**C19. `ai-attack-product-coverage-map`**
Given an AI-attack technique (ATLAS ID / OWASP LLM-XX), return which Akamai products plausibly defend it (AAP, KSD, Bot Manager, FfA, ETP, EAA, ASE, ASM) and at which control layer, with confidence notes.
- *Dimension:* 10
- *Beneficiary:* Director-level coverage questions, internal architecture discussions
- *AI-RT angle:* You hold the attack-side mental model.
- *Evidence anchor:* Akamai product set per brief; FfA is distinct from AAP per Akamai newsroom.
- *Honest weakness:* Defense-side claims need product-team validation — risk of overstating coverage. Mark every entry as "claim pending product-owner confirm."

**C20. `ai-defense-stack-recipe`**
Given an attack scenario, output an end-to-end *internal* defense recipe spanning Akamai products: which signal at AAP, which at FfA, which at Bot Manager, where Identity Cloud / EAA plays in. Living architecture cookbook.
- *Dimension:* 10
- *Beneficiary:* Threat ops + cross-product working groups
- *AI-RT angle:* Attack scenario design is yours.
- *Evidence anchor:* `Anthropic-Cybersecurity-Skills/skills/implementing-llm-guardrails-for-security/SKILL.md` does the same for NeMo Guardrails / Guardrails AI — same shape, different stack.
- *Honest weakness:* Brushes very close to customer-facing deployment guides — must be drafted as internal architecture only, not as advisories.

### Dimension 11 — CVE / research paper digest

**C21. `ai-paper-to-team-takeaway`**
Read an academic AI-security paper → emit a 5-bullet team summary + 3 explicit follow-up actions (new payload class, new rule sketch, new ATLAS technique to track).
- *Dimension:* 11
- *Beneficiary:* Whole team — turns reading into action items
- *AI-RT angle:* Triage of "is this paper actually exploitable in production?"
- *Evidence anchor:* `differential-review/SKILL.md` "Output-Driven: Always generate comprehensive markdown report file" + risk-table rubric.
- *Honest weakness:* Action quality depends on paper quality — many adversarial-ML papers are theoretical.

**C22. `ai-research-feed-curator`**
Daily/weekly scan of arXiv categories + key blogs + selected Twitter accounts → curated reading list **scored for team relevance** ("affects our detection coverage" / "useful primitive" / "skip").
- *Dimension:* 11 (overlaps 5)
- *Beneficiary:* Director + team — keeps everyone aligned on the frontier
- *AI-RT angle:* You're the relevance scorer.
- *Evidence anchor:* `cti-search-skill` curates 300+ security domains — same pattern, narrower scope.
- *Honest weakness:* Slack-feed-territory — has to be more selective than a generic CVE feed or it'll be ignored.

### Dimension 12 — Ruleset coverage gap analysis

**C23. `ai-coverage-gap-report`**
Diff the team's current AI-relevant ruleset against (a) MITRE ATLAS techniques, (b) OWASP LLM Top 10, (c) the team's internal taxonomy, (d) the Garak probe set → emit a coverage matrix with prioritized gaps.
- *Dimension:* 12
- *Beneficiary:* Director (quarterly coverage view); ruleset planning
- *AI-RT angle:* Translation between attack frameworks and the team's ruleset is yours.
- *Evidence anchor:* `Anthropic-Cybersecurity-Skills/ATTACK_COVERAGE.md` is exactly this artifact for MITRE ATT&CK Enterprise — port it to AI tactics.
- *Honest weakness:* Output is only as good as the "current ruleset" inventory we feed in. If rule metadata is poor (no descriptions, no tags), the diff is poor.

**C24. `atlas-navigator-layer-export`**
Generate a MITRE ATT&CK / ATLAS Navigator-compatible layer JSON of the team's AI coverage — visualizable in the Navigator UI for exec presentations and gap reviews.
- *Dimension:* 12
- *Beneficiary:* Director, executive briefings
- *AI-RT angle:* Mapping rules-to-techniques is your call.
- *Evidence anchor:* `Anthropic-Cybersecurity-Skills/mappings/attack-navigator-layer.json` — proven artifact format.
- *Honest weakness:* Pure visualization — only useful if leadership actually opens the Navigator.

---

## 5. Wild Cards (5 unconventional ideas)

**W1. `redteam-vs-akamai-self-play`** — Agentic loop: take a target rule + a seed payload, mutate the payload until it bypasses, log the bypass class, then propose a hardened rule. Repeat until convergence. Why wild: it's an internal arms-race loop, ethically sensitive even internally, and it can produce payloads that escape your sandbox if not careful. Evidence anchor: `raptor` is the same shape for binary-exploit gen.

**W2. `ai-attack-bug-bar-calibrator`** — Distribute 10 unlabeled sample alerts to multiple analysts, collect their independent severity labels, then output a "rubric drift report" showing inter-analyst disagreement and pinpointing rubric ambiguity. Why wild: it doesn't produce detections — it measures the team's own consistency. Soft skill in disguise. Director's criterion "helps performing tasks consistently across team" maps onto this almost too literally.

**W3. `internal-incident-postmortem-redactor`** — Take a real customer incident's traffic capture (already collected by another team), auto-redact customer identifiers and payload-tail PII, **preserve the AI-attack pattern**, and emit a sanitized fixture the team can re-run forever. Why wild: it sits adjacent to customer data — single mistake leaks; tight boundary policing required. But high learning leverage.

**W4. `prompt-injection-fuzzer-from-grammar`** — Define a grammar of PI mutations (encoding × role-play × language × delimiter × tool-call vector), expand combinatorially, label each generated payload with predicted bypass class. Why wild: this is a fuzzer DSL more than a "skill"; debatable whether SKILL.md is the right packaging vs. a CLI.

**W5. `ai-rule-naming-canonicalizer`** — Enforces a strict canonical naming scheme across all AI-related custom rules and detections: `ai_<owasp-llm-id>_<attack-class>_<variant>` style with a linter that flags non-conforming names. Why wild: pure hygiene play; sounds boring but eliminates the "what rule actually catches this?" pain in coverage analysis and FP triage.

---

## 6. Coverage Map

| Dimension | Title | Candidates | Count |
|---|---|---|---|
| 1 | WAF rule authoring | C1, C2 | 2 |
| 2 | Internal alert/incident triage | C3, C4 | 2 |
| 3 | Detection efficacy testing | C5, C6 | 2 |
| 4 | Test/regression data generation | C7, C8 | 2 |
| 5 | Threat intel synthesis | C9, C10 (+ C22 overlap) | 2 |
| 6 | Internal documentation | C11, C12 | 2 |
| 7 | Threat hunting queries | C13, C14 | 2 |
| 8 | False positive analysis | C15, C16 | 2 |
| 9 | Knowledge transfer / onboarding | C17, C18 | 2 |
| 10 | Cross-product mapping | C19, C20 (+ C18 overlap) | 2 |
| 11 | CVE / paper digest | C21, C22 | 2 |
| 12 | Ruleset coverage gap analysis | C23, C24 (+ C12 feed) | 2 |
| Wild | Unconventional | W1, W2, W3, W4, W5 | 5 |
| | **Total** | | **29** |

Every dimension has ≥ 1 candidate. Thinnest dimensions are 3, 5, 10, 11 — each at exactly 2. If you want me to expand any further, those are the under-served corners.

---

## 7. Public Inspiration

| # | Source | What it gave us | Link |
|---|---|---|---|
| 1 | Trail of Bits skill marketplace — `semgrep-rule-creator`, `yara-rule-authoring`, `variant-analysis`, `differential-review` | Rule-authoring skill shape; "rationalizations to reject" pattern; examples/ directory convention | https://github.com/trailofbits/skills |
| 2 | mukul975 `Anthropic-Cybersecurity-Skills` | Cross-framework frontmatter pattern (atlas + owasp + d3fend + nist), `ATTACK_COVERAGE.md` shape, ATT&CK-Navigator-layer JSON export | https://github.com/mukul975/Anthropic-Cybersecurity-Skills |
| 3 | Phoenix Security skills | Dual-workflow (guided vs vulnerability-driven) rule generator; CTI domain allowlist pattern | https://github.com/Security-Phoenix-demo/security-skills-claude-code |
| 4 | OWASP LLM Top 10 v2025 (LLM01 Prompt Injection) | Direct vs indirect PI taxonomy; explicit detection / mitigation playbook | https://genai.owasp.org/llmrisk/llm01-prompt-injection/ |
| 5 | MITRE ATLAS v5.1.0 / Feb 2026 update | 16 tactics / 84 techniques inc. AML.T0051, T0054, T0020; agentic AI techniques added | https://atlas.mitre.org/ |
| 6 | NVIDIA Garak (120+ probes) | Probe taxonomy (promptinject, dan, encoding, leakreplay, packagehallucination, malwaregen, xss, tap) — direct input to C5, C7, C18, C23 | https://github.com/NVIDIA/garak |
| 7 | Promptfoo Red Team plugins (50+) | Plugin taxonomy mapped to OWASP LLM Top 10 — alternate input to same skills | https://www.promptfoo.dev/docs/red-team/plugins/ |
| 8 | F5 community post "LLM Prompt Injection Detection & Enforcement" | Concrete HTTP request-body parsing pattern for LLM API URIs (`/chat/completions`, `/messages`, `/completions`, `/generate`); weighted regex tiers; BLOCK / SANITIZE / LOG_ONLY actions — exact recipe for C13 | https://community.f5.com/kb/contest-entries/llm-prompt-injection-detection--enforcement/345742 |
| 9 | Akamai Firewall for AI product brief + newsroom | Confirms detection categories (PI, jailbreak, DLP, toxic content, adversarial AI, DoS) — drives C2 & C19 | https://www.akamai.com/newsroom/press-release/akamai-firewall-for-ai-enables-secure-ai-applications-with-advanced-threat-protection |
| 10 | Anthropic Agent Skills best practices | SKILL.md frontmatter rules (name ≤64 chars, description ≤1024 chars, gerund form, third person, "pushy" description, body <500 lines, progressive disclosure) | https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices |

---

## 8. Strategic Note

**Defensibility against "isn't this just ChatGPT?"**
The most defensible dimensions are the ones where the input *and* the output are both Akamai-shaped: dimension 1 (rule authoring against the team's actual rule DSL), dimension 8 (FP root-causing against the team's actual rule corpus and benign-traffic mix), dimension 12 (coverage gap analysis against the team's actual ruleset inventory). Anyone with ChatGPT and OWASP-LLM-Top-10 can produce a "list of prompt injection patterns." Nobody outside the team can produce "here is the AAP-shaped rule whose unit-test corpus passes against your fixture set and whose ATLAS tag matches your coverage matrix." Dimensions 9 (onboarding), 11 (paper digests), and 5 (CTI ingestion) are the *least* defensible — they're high-value but the moat is curation effort, not unique knowledge, and "ChatGPT + a good prompt" gets 70% of the way there.

**Learning curve to adopt.**
Lowest-friction adoption: dimensions 2 (triage), 6 (documentation templates), 9 (onboarding) — these change *form* not *behavior*, so analysts just write their existing work into a new shape. Highest-friction: dimensions 3 (efficacy testing) and 7 (hunt queries) — they require the team to plug a new tool into staging infra / SIEM, both of which carry approval cycles and shared-system risk. Dimension 1 sits in the middle: useful immediately to one analyst, but only valuable team-wide once the team agrees on a rule-style canon — which itself may need a meeting before the skill helps. Dimension 12 (coverage gap) is high-friction *to bootstrap* (needs every existing rule tagged via C12 first), but once bootstrapped is the highest-leverage director-facing artifact in this whole list.

---

## 9. Verification (per the brief)

- ≥15 candidates? **24 + 5 wildcards = 29 ✓**
- All 12 dimensions ≥1 candidate? **✓ (every dimension has exactly 2)**
- Every candidate has an evidence anchor? **✓ (brief, repo path, or public source cited per row)**
- Zero customer-facing skills? **✓ — C20 and W3 sit nearest the line; both explicitly scoped to internal-only artifacts**
- Wild cards non-empty? **✓ (5)**
- ≥4 repos cloned and inspected? **✓ (8 cloned and inspected: trailofbits/skills, MrMoshkovitz/awesome-claude-skills, MrMoshkovitz/awesome-claude-code, MrMoshkovitz/raptor, Security-Phoenix-demo/security-skills-claude-code, mukul975/Anthropic-Cybersecurity-Skills, Masriyan/Claude-Code-CyberSecurity-Skill, anthropics/claude-code-security-review)**

---

## 10. What I did NOT do (deliberate omissions)

- I did not rank, score, or recommend a winner. You asked for expansion of the candidate space, not selection.
- I did not draft any SKILL.md files. Research only.
- I did not fabricate chat IDs to fill the Evidence Inventory's frequency column. The `?` marks are real and intentional.
- I did not search GitHub by star count programmatically — the sandbox has no `gh` CLI here. Web-search snippets identified the high-relevance repos and I cloned those directly.
- I did not read or copy code from cloned repos. I extracted structural patterns and frontmatter conventions only, per the brief.
