# SPEHR current-state audit: terminology and the "Auto Terminologist"

Scope: read-only audit of `srikanthputta-hub/spehr` at `origin/main` commit `478660c` (checked out detached on 2026-12-03) and read-only SELECT queries against the live Supabase project `qxyvmvtecnnwqeqaouzh` on 2026-12-03 (~10:40–11:05 UTC). No files, commits or DB rows were changed.

Citation conventions:
- Code: `[path:Lnn](https://github.com/srikanthputta-hub/spehr/blob/478660c/path#Lnn)`. Line numbers are from commit 478660c.
- Live DB: `[DB]` means a SELECT I ran against `qxyvmvtecnnwqeqaouzh` on 2026-12-03. Row counts are exact `count(*)` unless marked approximate (`n_live_tup`).
- `CLAUDE.md` is the repo's own briefing file. It is cited where it states intent, and the notes say where it no longer matches the code.

---

## Q1. Where is the Auto Terminologist implemented, and what do its "server-side cycle", "proactive sweep" and "review flags" actually do?

### Takeaway
The real engine is `supabase/functions/_shared/auto-terminologist-cycle.ts` (1,513 lines). It runs every 10 minutes from pg_cron job 34, which calls the `auto-terminologist-cycle` edge function (deployed v9). Every open browser tab also runs the same code through `useAutoTerminologist()` at the app root, and a DB lease decides which caller runs a given cycle. Today the cycle is mostly stuck:
- The 174 pending requests already carry a recommendation, so the demand pass skips them.
- The VSAC discovery attempts are used up, so nothing is staged.
- The "UMLS-first" step has never succeeded once.
- The proactive sweep re-files the same coverage gaps every cycle. This inflates `occurrence_count` (the top request is at 2,788) and writes about 27.7k "requested" log rows.

Nothing has been drafted, staged or published by the engine since 2026-11-12.

### Cited Findings

**Entry points and wiring**
- UI: the "Auto Terminologist" subtab is one of 7 Medical Dictionary subtabs (`library | crossmap | audits | matrix | safety | autoterm | taxonomy`). `subtab === "autoterm"` renders `<AutoTerminologistActivity />`. — [src/routes/system-admin.tsx:L5183-5185, L5762-5800](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/routes/system-admin.tsx#L5183)
- `AutoTerminologistActivity.tsx` (2,177 lines) does not run the engine. It reads and writes these tables directly through the anon Supabase client:
  - `auto_terminologist_log`
  - `terminology_requests`
  - `custom_value_sets`
  - `value_set_dependencies`
  - `terminology_activity_log`

  It also calls `umls-proxy` once (`vsacExpand`) for one-click VSAC import. — [AutoTerminologistActivity.tsx:L340-L740, L839-L1041](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/dictionary/AutoTerminologistActivity.tsx#L340)
- Its "health summary" is computed in the browser:
  - "Stale Value Sets" means `published_at` is older than 365 days. Note that the server pass uses 183 days.
  - "Dormant Consumer Rules" means `value_set_dependencies` rows with `value_set_id IS NULL`.
  - "Open Gaps by Age" is an uncapped fetch of `terminology_requests`.

  — [AutoTerminologistActivity.tsx:L208, L973-L1018](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/dictionary/AutoTerminologistActivity.tsx#L208)
- Server trigger: the `auto-terminologist-cycle` edge function creates a service-role client. It then:
  - claims the `auto_terminologist` lease (`claim_automation_lease` RPC), logs "Cycle started (edge function)";
  - builds a VSAC client only if `UMLS_API_KEY` is set and `VSAC_AUTO_STAGE_MODE != off`;
  - runs `runAutoTerminologistCycle`, then releases the lease.

  CORS is `*`. — [supabase/functions/auto-terminologist-cycle/index.ts](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/auto-terminologist-cycle/index.ts)
- pg_cron: job 34 `auto-terminologist-cycle-10min`, schedule `*/10 * * * *`, does `net.http_post` to `…/functions/v1/auto-terminologist-cycle` with a Bearer key. It is active. — [DB: `cron.job`]
- Edge function `auto-terminologist-cycle`: ACTIVE, version 9, `verify_jwt: true`, last updated 2026-11-28. That matches the last repo change to the shared cycle (PR #90, 2026-11-28). — [DB: list_edge_functions]; [git log of _shared/auto-terminologist-cycle.ts]
- Browser trigger: `useAutoTerminologist()` is mounted in `__root.tsx`. It ticks every 60 s, tries to claim the same lease with a random `TAB_ID`, and runs the same shared cycle through a re-export with no VSAC gateway. — [src/routes/__root.tsx:L163](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/routes/__root.tsx#L163); [src/hooks/useAutoTerminologist.ts](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/hooks/useAutoTerminologist.ts); [src/lib/auto-terminologist-cycle.ts](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/auto-terminologist-cycle.ts)
- Lease state: `automation_leases` row `auto_terminologist`, `last_run_at` 2026-12-03 10:40:05, held by `edge-fn:909ee67e…`. So the cron path is the one actually running. — [DB]
- DB functions the cycle relies on:
  - `claim_automation_lease`
  - `heartbeat_automation_lease`
  - trigger function `guard_auto_staged_value_set`, a BEFORE INSERT/UPDATE trigger on `custom_value_sets`. It only restrains `service_role` callers from creating or promoting auto-staged rows beyond `draft`.

  — [DB: pg_proc, information_schema.triggers]
- Global kill switch: `system_settings.automation_enabled` (id=1) is checked first. If it is off, the cycle writes an `automation_watchdog_logs` row and returns. — [_shared/auto-terminologist-cycle.ts:L1305-L1355](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L1305)

**The cycle runs these passes in order** — [_shared/auto-terminologist-cycle.ts:L1336-L1513](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L1336)

0. **VSAC discovery** (`runVsacDiscoveryPass`, `_shared/vsac-discovery.ts` plus `_shared/vsac-client.ts`). Server only.
   - It searches the VSAC FHIR catalog (`ValueSet?name:contains=`, HTTP Basic with the UMLS key).
   - It grades candidates deterministically by overlap with the seed codes (`MIN_SEED_COVERAGE = 0.5`).
   - Then it either records a preview (`ready_to_import`) or, in `draft` mode, inserts an inert draft with provenance.
   - Limits: batch of 3 requests, `MAX_DISCOVERY_ATTEMPTS = 3`, 24 h cooldown, 40 s deadline, 40-request budget.
   - `parseStageMode` defaults to `preview` when the env var is unset or unknown.

   — [_shared/vsac-discovery.ts:L61-L99](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/vsac-discovery.ts#L61); [vsac-client.ts:L396-L432, L529, L641-L724](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/vsac-client.ts#L396)
1. **Demand pass** (`processPendingTerminologyRequests`). It reads every `terminology_requests` row with `status='pending'`, sorted by priority and then age.
   - *Deprecate* rows have four outcomes:
     - No target: gated.
     - Target is a draft: rejected.
     - Target is in review or published: the target `custom_value_sets.status` becomes `deprecation-suggested`, a `change_history` entry is appended, and the request status becomes `drafted`.
     - Any other target status: rejected.
   - *Create* rows go through these steps:
     - (a) `tryUmlsSuggestion` runs first, on every pending create row with a name, every cycle. It does a UMLS `search` on `requested_name` with `searchType: "words"`. If at least 3 results have a code of the right shape, it **overwrites `seed_codes`** with the UMLS hits and sets `status='umls-suggested'`.
     - (b) Otherwise `runQualityGate`, a boolean check: codes present, display present, vocabulary in {SNOMED CT, ICD-10, RxNorm, LOINC}, display not too short, no duplicates, code shape matches the vocabulary.
     - (c) If the gate passes and `recommended_type` is already set, the row is **skipped**.
     - (d) Otherwise it stamps a "Suggestion Brief" (`recommendDefinitionType`: extensional / intensional / grouping, binding strength, possible existing match, known VSAC candidates) and logs `recommendation_stamped`. No value set is created.

   — [L462-L748](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L462); quality gate [L296-L358](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L296); UMLS-first [L401-L460](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L401); skip [L656](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L656)
2. **Drug-Allergy pair auto-link** (`runPairAutoLinkPass`). For `value_set_dependencies` rows where consumer = "Safety Alerts Engine · Drug-Allergy" and `value_set_id IS NULL`, it links a published value set whose name matches exactly. — [L852-L911](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L852)
3. **VSAC publication poll** (`runVsacPublicationPollPass`). For requests where a human linked an OID, it calls `vsacExpand` at most every 20 h and sets `ready_to_import` plus `vsac_expansion_preview` once codes come back. — [L752-L850](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L752)
4. **Proactive sweep** (`runProactiveSweepPass`). It takes up to 15 Admitted patients ordered by `patients.terminology_sweep_checked_at`, skipping any checked within the last 4 h. For each patient it files a request with `requestTerminologyUpdate()` (consumer "Auto Terminologist · Proactive Sweep") in three cases:
   - (a) If the patient has any active allergy: every medication whose `rxnorm_code` is in no published value set. The request is named `Drug-Allergy coverage for "<first allergy>"`.
   - (b) Every active allergy substance whose name tokens match no published value-set name. Named `Allergy-class coverage for "<substance>"`, with **empty seed codes**.
   - (c) Every active condition whose SNOMED or ICD-10 code is in no published value set. Named `Condition coverage for "<display_text>"`.

   — [L943-L1112](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L943). The `patients.terminology_sweep_checked_at` column was added by migration `20261117201000_auto_terminologist_server_side_cycle.sql`.
5. **Staleness / "review flags"** (`runValueSetStalenessPass`). For each published value set whose `published_at`, or latest "Re-synced from VSAC" `change_history` entry, is older than 183 days, it logs `review_due` to `auto_terminologist_log` and `terminology_activity_log`. Within one isolate this happens at most once per day per value set. **Nothing is written to the value set itself**: there is no `review_due` column. This is what "review flags" means. — [L1114-L1205](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L1114)
6. **Dormancy** (`runValueSetDormancyPass`). For published value sets with zero `value_set_dependencies` references and `published_at` older than 183 days, it files a `deprecate` request (consumer "Auto Terminologist · Dormancy Sweep"). — [L1207-L1285](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L1207)
7. **Summary**: one `auto_terminologist_log` row per cycle (`heartbeat` if nothing was acted on, otherwise `cycle_summary`) and one `automation_watchdog_logs` row. — [L1462-L1500](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L1462)

**Live behaviour (DB, 2026-12-03)**
- Latest `cycle_summary` (10:40): "Scanned 174 pending request(s) — 0 recommendation(s) stamped, 21 gated, 0 deprecation(s) suggested, 0 rejected. VSAC discovery: 0 request(s) worked — 0 staged as draft, 0 previewed, 0 no match (0 API call(s)). Drug-Allergy pairs auto-linked: 0. VSAC OIDs checked: 0 … Proactive sweep: 5 patient(s) checked, 11 gap(s) filed. Value sets due for review: 0/24. Dormancy sweep: 0 …". — [DB: auto_terminologist_log]
- `auto_terminologist_log` (36,210 rows), by action:

  | action | rows | dates |
  |---|---|---|
  | requested | 27,658 | 2026-11-17 → today |
  | gap_from_approval | 4,498 | Sep 25 → Nov 25 |
  | heartbeat | 2,150 | |
  | cycle_summary | 1,398 | |
  | vsac_no_match | 433 | |
  | drafted | 83 | all on 2026-11-12 |
  | vsac_error | 9 | |
  | deprecation-suggested | 2 | |
  | recommendation_stamped | 2 | |
  | umls-suggested-import | **0** | |
  | vsac_auto_staged | **0** | |
  | vsac_auto_previewed | **0** | |

  — [DB]
- `terminology_requests` (177 rows):
  - By status: 174 `pending` (create), 2 `resolved` (deprecate), 1 `sent_to_vsac`.
  - By consumer: 151 Proactive Sweep, 12 Safety Alerts Engine, 11 Safety Alerts Engine · Drug-Allergy, 2 Value Set Library manual deprecation, 1 Auto Admin.
  - 175 already have `recommended_type` set (155 extensional, 20 intensional).
  - VSAC discovery outcomes: 137 `no_match` with attempts = 3 (exhausted), 10 `no_match` with attempts = 2, 3 `search_error` with attempts = 3, 25 never attempted.
  - 21 pending rows have empty `seed_codes` and the note "No seed codes supplied — no scan match available yet".

  — [DB]
- All 9 `vsac_error` messages read "VSAC refused the catalog search (VSAC rejected the request (HTTP 400))". — [DB]
- The top requests by `occurrence_count`:

  | request | consumer | occurrence_count |
  |---|---|---|
  | `Drug-Allergy coverage for "Penicillin"` | Proactive Sweep | 2,788 |
  | `Drug-Allergy coverage for "Sulfa"` | Proactive Sweep | 1,373 |
  | `Condition coverage for "Coronary Artery Disease"` | Proactive Sweep | 1,257 |
  | `Condition coverage for "Hypertension"` | Proactive Sweep | 1,202 |

  The Penicillin row's seed codes are Lisinopril 29046, Apixaban 1364430, Amoxicillin 723 and others: 14 unrelated drugs merged into one request "for Penicillin". Rows are still being updated every cycle (`updated_at` 11:00:2x). — [DB]
- Many stored briefs say "Could not reach UMLS to check <code>'s descendant hierarchy — recommend extensional for now". Others say "Maps to a single SNOMED CT hierarchy node … (133 concepts)". — [DB: terminology_requests.reasoning]; text source [_shared/value-set-registry.ts:L909](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/value-set-registry.ts#L909)

### Inferences
- **The demand pass is effectively a no-op.** `recommendDefinitionType` already runs inside `requestTerminologyUpdate()` at insert time ([value-set-registry.ts:L1248](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/value-set-registry.ts#L1248)). So nearly every row arrives with `recommended_type` set, and the cycle then skips it at L656. Only the 21 seedless rows reach the gate, and they fail it every cycle.
- **The "requested" log spam (about 27.7k rows) comes from the per-request log tracker.** `requestLogTracker` is a module-level `Map` (L374). In the edge function each invocation is effectively a cold isolate, so the "log only when changed or stale" guard never holds, and every gated row is logged every 10 minutes. The same applies to `staleFlagTracker` (L1122) for review-due flags, which would re-log daily or more often once any value set passes 183 days.
- **`tryUmlsSuggestion` has never produced a suggestion (0 log rows ever).** The most likely cause is that it searches the boilerplate `requested_name` (e.g. `Condition coverage for "GERD"`) with UMLS `searchType=words`, and that search requires every word to match. The VSAC pass already strips this prefix (`QUOTED_REQUEST_NAME`, [vsac-discovery.ts:L231](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/vsac-discovery.ts#L231); `cleanedSearchKeyword`, [value-set-registry.ts:L654](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/value-set-registry.ts#L654)). This is inferred from the code and the zero-success logs; I did not test it against UMLS.
  - If it ever did succeed, it would *replace* real, chart-derived seed codes with UMLS word-search hits. That contradicts the stated "real coded seed_codes" invariant.
- **The proactive sweep is noisy and semantically wrong:**
  - (1) It re-files the same gap on every 4 h re-check of every admitted patient. That turns `occurrence_count` into "number of sweep visits", not real demand, and the "Needs Your Review" impact sort ranks by this number.
  - (2) Drug-Allergy requests name only the *first* allergy and include every drug that is in no value set at all (lisinopril, atorvastatin), whatever its relation to that allergy.
  - (3) Condition requests are named after `conditions.display_text`, which is often free text from the chief complaint ("Severe chest pain for the last two hours", "Post-discharge follow-up for …"). The result is near-duplicate requests for the same SNOMED code (29857009, 386661006, 267036007, …).
  - (4) Allergy-class requests have empty seed codes, so they can never pass the gate.
- Every create request also runs `recommendDefinitionType` and its UMLS calls *before* the insert is attempted, including each duplicate re-file (11 per cycle). That work is thrown away on the merge path ([value-set-registry.ts:L1226-L1345](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/value-set-registry.ts#L1226)).
- **The pair auto-link pass can never link anything.** The 11 Drug-Allergy dependency names ("Penicillin Class Drugs", "Penicillin Allergy RXNORM(optum)", …) match no published value-set name exactly (the published row is "Penicillin Allergy RXNORM").
- "Server-side cycle" is real and reliable as a scheduler; heartbeats arrive every 10 minutes. What it does each cycle is mostly bookkeeping. Its actual terminology output since 2026-11-12 is zero drafts, zero imports and zero recommendations.

### Gaps
- I could not read the edge function's runtime env, so I don't know whether `VSAC_AUTO_STAGE_MODE` is set. The logs show only `vsac_no_match`/`vsac_error`, never `previewed`/`staged`, so the mode can't be told from data.
- I did not query edge-function logs (`query_logs`), so the exact cause of the VSAC HTTP 400s and of the "Could not reach UMLS" briefs is unconfirmed.
- I did not execute a UMLS search to prove the `words` search returns nothing for boilerplate names.

---

## Q2. Inventory of terminology-related code (what each piece really does)

### Takeaway
There is a lot of terminology code. The pieces that do real work:
- `umls-proxy` (a live UMLS/RxNav/VSAC gateway)
- `coding-pipeline.ts` (the six-stream admission coder)
- `terminology-resolver.ts`
- `ValueSetLibrary` (with real VSAC import and re-sync)
- `CrossMapStudio`
- the Safety Alerts engine's value-set matching
- the Auto Terminologist cycle

Several pieces are dead or decorative: components imported but never rendered (`QaGovernanceQueue`, `ValueSetBuilder`, `AutoApiEventsFeed`, `AutoApiCard`, `LiveTerminologyMatrixPanel`), a localStorage-only NLP audit trail, an unused CHV translation table, and a gutted `fhir-terminology` function. Terminology "truth" is also split across many hardcoded maps.

### Cited Findings

**Medical Dictionary tab (`MedicalDictionary()` in system-admin.tsx)** — [L5183-L5810](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/routes/system-admin.tsx#L5183)
- Loads `medical_terminology` (315 rows) as the "dictionary". A "Search Terminology" dialog runs a debounced (400 ms) UMLS search through `umls-proxy` and saves rows into `medical_terminology`. There is a delete-safety check that counts referencing `conditions`/`lab_orders`/`medication_orders` rows. — [L5260-L5690](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/routes/system-admin.tsx#L5260)
- Subtab renders:
  - `library` → `ValueSetLibrary`
  - `crossmap` → `CrossMapStudio`
  - `audits` → `NlpAuditLogsPanel` + `NlpApprovalTrail`
  - `matrix` → the in-file `LiveTerminologyMatrix` (L3073)
  - `safety` → in-file `SafetyQueue` + `CdsOverridesFeed`
  - `autoterm` → `AutoTerminologistActivity`
  - `taxonomy` → in-file `TaxonomyTree`, built by `terminology-taxonomy.ts` from `medical_terminology` and the "latest 15 admissions" usage filter

  — [L5793-L5810](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/routes/system-admin.tsx#L5793)
- Imported but **never rendered** (grep for JSX usage finds nothing):
  - `QaGovernanceQueue` (L126; would read `nlp_qa_queue` through server fns `getQaQueue/approveQaItem/rejectQaItem` in `auto-api.functions.ts`; that table has 0 rows)
  - `ValueSetBuilder` (L128; uses server fns `saveValueSet/listValueSets`)
  - `AutoApiEventsFeed` (L124; `auto_api_events` has 0 rows)
  - `AutoApiCard` (L118)

  — [system-admin.tsx:L118-L128](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/routes/system-admin.tsx#L118); [src/lib/auto-api.functions.ts:L106-L280](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/auto-api.functions.ts#L106)
- `LiveTerminologyMatrixPanel.tsx` is not wired in, with a comment explaining why. Its queries select `patient_mrn` from `lab_results`/`vitals`/`procedures` (the real column there is `mrn`) and `display` from `procedures` (no such column). — [system-admin.tsx:L134-L144](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/routes/system-admin.tsx#L134); [LiveTerminologyMatrixPanel.tsx:L29-L63](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/dictionary/LiveTerminologyMatrixPanel.tsx#L29)
- `TerminologyMetricsStrip` (in Step8Surfacing) is deliberately not rendered. — [system-admin.tsx:L119-L123](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/routes/system-admin.tsx#L119)
- `AutoApiManualBanner` renders only when `system_settings.auto_api_enabled` is off. It is a static notice; its text claims MySpehr CHV sub-lines also hide. — [src/components/admin/AutoApiManualBanner.tsx](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/AutoApiManualBanner.tsx); [useAutomationEnabled.ts:L244-L260](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/hooks/useAutomationEnabled.ts#L244)
- `TerminologyStatusStrip` reads its cache-hit rate and last-resolved time from `terminology_audit`, value-set counts from `custom_value_sets`, and pings `umls-proxy`. — [TerminologyStatusStrip.tsx](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/dictionary/TerminologyStatusStrip.tsx)
- `CrossMapStudio` (678 lines) does single and batch crosswalks through `umls-proxy` (3 invokes) and uses `TranslateCard` from `FhirOpCards`. `ValueSetLibrary` uses `ExpandCard`. These cards are the "FHIR Terminology Server ($lookup/$expand/$translate)": a presentation layer over umls-proxy, not a FHIR server. — [CrossMapStudio.tsx:L15](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/dictionary/CrossMapStudio.tsx#L15); [ValueSetLibrary.tsx:L44](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/dictionary/ValueSetLibrary.tsx#L44); [CLAUDE.md "Medical Dictionary — 7 sections"]
- `NlpApprovalTrail` reads `nlp_audit_logs`. `NlpAuditLogsPanel` runs `runSixStreamPipeline` and `approveMrnCoding` from `coding-pipeline.ts`. — [NlpAuditLogsPanel.tsx:L7](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/dictionary/NlpAuditLogsPanel.tsx#L7)

**Libraries**
- `terminology-lookup.ts`: browser-side `fetch` to public NLM Clinical Tables (`clinicaltables.nlm.nih.gov` for icd10cm, loinc_items, snomedct_problems) and RxNav (`rxnav.nlm.nih.gov/REST/rxcui/{code}/properties.json`). It needs no key. It fills Display/Category/Description for the Add Terminology dialog. — [terminology-lookup.ts:L1-L125](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/terminology-lookup.ts#L1)
- `terminology-taxonomy.ts`: pure function. It builds code-system → category → leaf trees from `medical_terminology` rows. — [terminology-taxonomy.ts](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/terminology-taxonomy.ts)
- `terminology-resolver.ts`: the UMLS-backed resolver. It applies a confidence threshold (default 0.55) and writes every attempt to `terminology_audit`. — [terminology-resolver.ts:L1-L132](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/terminology-resolver.ts#L1)
- `umls-client.ts` resolves ICD-10, SNOMED, RxNorm, MedDRA, LOINC, CHV and SNOMED→ICD crosswalk. Its header says "Hardcoded vocabulary lookups are explicitly forbidden". `terminology-search.ts` is the type-ahead wrapper. — [umls-client.ts:L1-L240](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/umls-client.ts#L1); [terminology-search.ts](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/terminology-search.ts)
- `nlp-engine.ts`: a deterministic token matcher of narrative text against `medical_terminology.display`, plus aliases. Its audits persist **only in localStorage** (`spehr.nlp_audits.v1`). It is used by `AdmitPatientModal` and system-admin. — [nlp-engine.ts:L1-L11, L378-L416](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/nlp-engine.ts#L378)
- `coding-pipeline.ts` ("Six-Stream Coding Pipeline") has six streams:
  - A: chief complaint/HPI to SNOMED, via Gemini `nlp-extract-concepts`, then CHV, SNOMED and a 3-word retry, then an ICD-10 crosswalk
  - B: PMH map
  - C: medications to RxNorm, hardcoded map first, then RxNav
  - D: allergies
  - E: vitals LOINC
  - F: lab_results LOINC

  It writes one `nlp_audit_logs` row. `approveMrnCoding` confirms conditions and approves medication orders. It also logs uncovered SNOMED codes as `auto_terminologist_log.action='gap_from_approval'` and **does not file a `terminology_requests` row**, so those gaps go nowhere. — [coding-pipeline.ts:L1-L16, L73, L1254-L1326](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/coding-pipeline.ts#L1254)
- Hardcoded terminology maps that bypass UMLS:
  - `drug-rxnorm-map.ts` (101 lines)
  - `pmh-map.ts` (152)
  - `allergen-map.ts` (116)
  - `lab-loinc-map.ts` (33)
  - `vitals-loinc-map.ts` (16)
  - `fhir-bundle.ts` `LAB_LOINC_BY_NAME`. This has Troponin **T** 89579-7, while the app orders Troponin **I** 10839-9.
  - the DB function `auto_code_patient_complaint()`, a regex on chief complaint mapping to hardcoded SNOMED/ICD/CPT. Example: chest pain becomes SNOMED 29857009, ICD `I20.9` "Angina pectoris, unspecified", and CPT 93010.

  — [fhir-bundle.ts:L942-L957](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/fhir-bundle.ts#L942); [DB: pg_proc auto_code_patient_complaint]
- `safety-conflicts.ts` covers the Joint Commission "Do Not Use" abbreviations and `nlp_custom_rules` (0 rows). Per its header, its drug-allergy conflict queue is persisted in **localStorage**. It also reads `cross_reactivity_rules` and `drug_interaction_rules` (both 0 rows). — [safety-conflicts.ts:L1-L16, L75-L131, L226-L264](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/safety-conflicts.ts#L1)
- `safety-alerts-engine.ts`:
  - **Rule 1 (Drug-Allergy)** scans **all** published value sets. It fires when the ordered RxNorm code is an extensional member *and* the value-set name tokens match the allergy substance, or the allergy's coded substance is a member. Dependency rows are not used.
  - **Rules 2–4** (Anticoagulants + NSAIDs bleed, High-Acuity ED Presentations, Sepsis Indicators) load value sets *by dependency name* through `loadPublishedValueSetsForConsumer({consumer:"Safety Alerts Engine"})`.

  — [safety-alerts-engine.ts:L40-L120, L410-L470, L620-L650](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/safety-alerts-engine.ts#L40)
- `fhir-bundle.ts` (2,308 lines) builds FHIR R4 bundles. It uses system URIs for ICD-10-CM, SNOMED, LOINC and RxNorm and does best-effort SNOMED→ICD dual coding through the umls-proxy crosswalk (dependency row "Auto IT — Discharge Dual-Coding"). — [fhir-bundle.ts:L9-L26](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/fhir-bundle.ts#L9)
- `useBackgroundFhirSync` runs at the app root. It pushes encounter bundles for up to 200 recent discharged patients through `fhir-proxy` every 30 s and on realtime changes. It is not terminology logic; it carries whatever codes are on the rows. — [useBackgroundFhirSync.ts:L1-L20](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/hooks/useBackgroundFhirSync.ts#L1); [__root.tsx:L161](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/routes/__root.tsx#L161)
- `ensure-terminology.ts` grows `medical_terminology` on the fly and can store `LOCAL:<slug>` codes. The live DB has 0 `LOCAL:` rows. — [ensure-terminology.ts](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/ensure-terminology.ts); [DB]

**Edge functions** — [DB: list_edge_functions]; [CLAUDE.md "CRITICAL — Edge Functions"]

| Function | Status / version | What it is |
|---|---|---|
| `umls-proxy` | v12, ACTIVE | The single live gateway |
| `nlp-extract-concepts` | v12 | Calls Gemini `gemini-3.5-flash-lite` with `GEMINI_API_KEY` |
| `fhir-publish-valueset` | v9 | Pushes a value set to the FHIR server |
| `fhir-terminology` | v10 | Deployed code is the 410 "not implemented" shell (verified with get_edge_function) |
| `auto-terminologist-cycle` | v9 | The scheduled cycle |

### Inferences
- The "7 sections, ALL WORKING" claim in CLAUDE.md overstates things:
  - The Live Matrix replacement is unwired.
  - The QA queue, Value Set Builder and Auto API feed are dead UI.
  - The NLP audit and conflict queue in `nlp-engine`/`safety-conflicts` are per-browser localStorage. They are not shared, so they are not governance-grade.
- Terminology truth is fragmented across at least 7 hardcoded maps, a regex DB trigger, `medical_terminology`, `custom_value_sets` and the UMLS cache. A plan should consolidate around `custom_value_sets` plus the UMLS/VSAC path rather than add another layer.

### Gaps
- I did not read every line of `ValueSetLibrary.tsx` (2,166 lines), `CrossMapStudio.tsx` or `coding-pipeline.ts`. I covered their key functions and DB/API touchpoints only.
- I did not confirm whether `FhirOpCards`' `LookupCard` is rendered anywhere.

---

## Q3. Terminology tables, row counts and columns; coded columns on clinical tables and code quality

### Takeaway
Terminology state lives in about 20 tables. The core governed object is `custom_value_sets`: 26 rows, 24 published and 2 deprecated, all at version "1.0.0". Clinical coding is partial and uneven:
- conditions, medication_orders, lab_orders, radiology_orders and procedures(CPT) are fully coded;
- lab_results has 0 LOINC codes;
- vitals has 0.1% LOINC, stored as a non-atomic comma string;
- allergies has 0 RxCUI and wrong SNOMED codes;
- `umls_cui` is 0% populated everywhere.

`medical_terminology` holds 77 malformed "LOINC" rows.

### Cited Findings

**Terminology and governance tables** (exact counts) — [DB]

| Table | Rows | Key columns / notes |
|---|---|---|
| `custom_value_sets` | 26 (24 published, 2 deprecated) | id, name, system, codes jsonb, status, author, published_at, oid, vocabulary, type (extensional/intensional/grouping), intensional_rule, clinical_application, fhir_url, steward, peer_reviewer, version, change_history jsonb, binding_strength, fhir_published_at, intensional_clause, grouping_members, provenance |
| `terminology_requests` | 177 | requesting_consumer, requested_name, request_type, status, priority, seed_codes, quality_gate_notes, recommended_type, reasoning, suggested_root_concept, recommended_binding_strength, possible_existing_match, inclusion/exclusion_criteria, known_vsac_candidates, linked_vsac_oid, vsac_expansion_preview, occurrence_count, vsac_discovery_at/attempts/result, target_value_set_id, value_set_id, related_mrn |
| `value_set_dependencies` | 27 (11 linked, 16 unlinked) | consumer, consumer_file, value_set_name, value_set_id, lookup_mode (by_name / by_clinical_application / drug / allergen), required, purpose |
| `medical_terminology` | 315 (ICD-10 25, LOINC 121, RxNorm 121, SNOMED 43, "VSAC" 5) | code_system, code, display, category, description, status |
| `auto_terminologist_log` | 36,210 | run_at, message, value_set_id, confidence (vestigial), action, theme, codes_count |
| `terminology_activity_log` | 184 | feature, actor, action, message, ref_id, metadata |
| `terminology_audit` | 41 (all `auto-doc-cascade` RxNorm: 37 accepted / 4 rejected) | input_text, vocabulary, resolved_code, umls_cui, confidence, action, cache_hit, resolver |
| `umls_cache` | 898 (SNOMED 488, VSAC 158, ICD10CM 123, RxNorm 84, NDC 17, CHV 15, LNC 7, MDR 5); written as recently as today | cache_key (sha256 of action+params), response, vocabulary, expires_at (7-day TTL) |
| `umls_term_cache` | 33 | term, vocabulary, codes |
| `nlp_audit_logs` | 100 approximate; 96 `pending` / `auto-6-stream`, 0 approved | patient_mrn, raw_text, standardized_output, confidence_score, status, approved_by |
| `nlp_qa_queue` | 0 | |
| `nlp_custom_rules` | 0 | |
| `clinical_keyword_mappings` | 0 | |
| `chv_translations` | 0 | professional_term, vocabulary, source_code, umls_cui, consumer_term, reading_level |
| `cross_reactivity_rules` | 0 | |
| `drug_interaction_rules` | 0 | |
| `cds_suggestions` | 0 | |
| `auto_api_events` | 0 | |
| `clinical_safety_alerts` | 13 (all Drug-Allergy, all Rejected) | |
| `cds_overrides` | 5 | |
| `role_permissions` | 138 | |
| `user_roles` | 0 | |
| `automation_leases` | 4 | |
| `automation_watchdog_logs` | 293 | |

- `medical_terminology` code quality:
  - 77 of 121 LOINC rows are not LOINC codes. They are LOINC parts (`LP14890-5`), answer codes (`LA12540-3`) and UMLS `MTHU…` codes, and **every one has display "Comprehensive metabolic panel"**.
  - The 5 "VSAC" rows are value-set OIDs (Hospital Admission, Stroke, Antibiotics for Sepsis, Sepsis (Diagnosis), ED Visit) stored as if they were codes.

  — [DB]

**Clinical tables: coded columns, population and spot checks** — [DB]

| Table | Rows | Coded columns | Population and validity |
|---|---|---|---|
| conditions | 1,575 | snomed_code/display, icd10_code/display, umls_cui | SNOMED 1,575/1,575 (all shape-valid, 59 distinct); ICD-10 1,378 (all shape-valid); CUI 0; 1,106 rows where `display_text` ≠ `snomed_display` |
| medication_orders | 868 | rxnorm_code/display/tty, ingredient_rxcui, umls_cui, term_status | RxNorm 868/868 (15 distinct); ingredient_rxcui 96; CUI 0; term_status set on 5 |
| lab_orders | 114 | loinc_code/display, umls_cui | LOINC 114/114 valid (6 distinct: 718-7, 6690-2, 2160-0, 2345-7, 10839-9, 2157-6) |
| lab_results | 112 | loinc_code/display | **0/112 coded** (test names Creatinine, Glucose, Hemoglobin, Troponin I, WBC, CK) |
| vitals | 84,913 | loinc_code/display, loinc_map | Only 96 rows "coded", and those store a **comma-joined list** (`8867-4,8480-6,…`) in `loinc_code`; 84,817 null |
| procedures | 492 | cpt_code/display, snomed_code, icd10pcs_code, umls_cui | CPT 492/492 (6 distinct); SNOMED 0; ICD-10-PCS 0; CUI 0 |
| allergies | 375 | substance_rxcui, substance_snomed, reaction_snomed, reaction_meddra, *_umls_cui | substance_snomed 375; **substance_rxcui 0**; reaction_snomed 174; MedDRA 0; CUI 0; 5 distinct substances |
| radiology_orders | 254 | snomed_code/display, indication_icd10_code | SNOMED 254/254 (3 distinct); indication ICD-10 0 |
| patients | 912 | snomed_codes[], icd10_codes[], standardized_output | arrays populated on 519/912; `standardized_output` null on all 912 |

- Spot-check errors found:
  - **Allergies:** Penicillin *and* Cefazolin both carry SNOMED `764146007` ("Penicillin"). The cause is in `allergen-map.ts`, which maps cephalosporin/cefazolin/ceftriaxone/cefepime/cephalexin/cefuroxime/cefdinir, and amoxicillin, to 764146007 "Penicillin". It also codes morphine and opioids as the class 373492002 "Opioid", and ibuprofen as the class 372687004 "NSAID". — [allergen-map.ts:L21-L34, L60-L78](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/allergen-map.ts#L21); [DB: allergies]
  - **Conditions:** SNOMED 235595009 (GERD) pairs with ICD `K21.9` displayed as "GERD with esophagitis". K21.9 is GERD *without* esophagitis.
  - **Conditions:** symptom fragments are stored as conditions, e.g. "left arm radiation" coded 425677008 and "Post-discharge follow-up for …" rows.

  — [DB: conditions]
- **Medications:** RxNorm granularity is mixed. Lisinopril 29046, Aspirin 1191 and others are ingredients. Others are salt forms ("metoprolol tartrate" 203191, "clopidogrel bisulfate" 236991, "azithromycin monohydrate" 1298839, "morphine hydrochloride" 235751). "Metoprolol Tartrate" also appears under a second code, 866924. — [DB]
- The SNOMED condition codes I recognize all match their displays (e.g. 38341003 Hypertension, 422504002 Ischemic stroke, 49436004 AF, 44054006 T2DM, 53741008 Coronary arteriosclerosis). These were checked against my own knowledge, not live UMLS.

### Inferences
- The data is "coded" mainly through regex/hardcoded maps (the `auto_code_patient_complaint` trigger and the TS maps), not through UMLS validation. CUI columns exist everywhere and are never filled.
- Streams D (allergy RxCUI) and F (lab_results LOINC) of the six-stream pipeline evidently do not persist codes, despite the header's claims.

### Gaps
- I did not validate codes against live UMLS. "Valid" above means shape-valid plus my own spot knowledge.
- I am not certain of the exact correct SNOMED substance codes for codeine, morphine or sulfonamide. I only flag that class or shared codes are used.

---

## Q4. External terminology APIs: which are called, how keys are handled, live vs mocked

### Takeaway
UMLS UTS, RxNav and VSAC (`cts.nlm.nih.gov/fhir`) are genuinely live through server-side edge functions that hold `UMLS_API_KEY`. NLM Clinical Tables and RxNav are also called keylessly from the browser. Gemini is used for concept extraction. LOINC's own FHIR server and Snowstorm/SNOMED International are **not** used. Keys never reach the browser. However, `umls-proxy` can be called by anyone holding the public anon key, which makes it an open proxy spending the owner's UMLS quota.

### Cited Findings
- `umls-proxy` reads `UMLS_API_KEY` from the Deno env. Its endpoints:
  - `UTS = https://uts-ws.nlm.nih.gov/rest`: search, crosswalk, content/CUI, ancestors/descendants
  - `RXNAV = https://rxnav.nlm.nih.gov/REST`: rxcui, properties, related; no key
  - VSAC `https://cts.nlm.nih.gov/fhir/ValueSet/{oid}/$expand` and `ValueSet?…` search, with HTTP Basic auth

  — [umls-proxy/index.ts:L1-L26, L575-L694](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/umls-proxy/index.ts#L575)
- Actions (L802-L925): search, icd10, snomed, loinc, crosswalk, concept, chv, meddra, validate, rxnorm, rxnormDetail, rxnormRelated, resolveAndValidate, subsumes, vsacExpand, vsacSearch, icd10Resolve, hierarchyExpand. A crosswalk 404 falls back to "cui-atoms". Responses are cached in `umls_cache` for 7 days, keyed by sha256(action+params). — [umls-proxy/index.ts:L740-L1302](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/umls-proxy/index.ts#L740)
- `umls-proxy` is `verify_jwt: true` with CORS `*` and no further authorization check. With no real auth, every request is the anon role, so any holder of the public anon key can invoke it. — [DB: list_edge_functions]; [umls-proxy/index.ts:L18-L22](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/umls-proxy/index.ts#L18); [CLAUDE.md, "no login on spehr.live"]
- The `validate` action labels the returned *source code* as `cui` (`result: { cui: top.ui … }` with `returnIdType=sourceUi`). The field name is misleading. — [umls-proxy/index.ts:L1268-L1285](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/umls-proxy/index.ts#L1268)
- The VSAC client in the auto cycle (`_shared/vsac-client.ts`) uses the same `UMLS_API_KEY` as HTTP Basic `apikey:<key>`. It self-throttles to about 6.7 req/s and has a 40-request budget and a circuit breaker. — [CLAUDE.md "autonomous VSAC discovery"]; [vsac-client.ts:L396-L432](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/vsac-client.ts#L396)
- The VSAC catalog search is currently failing with HTTP 400 on some cycles (9 `vsac_error` rows). Expansion works: 17 real VSAC value sets were imported on 2026-11-23, and the cache holds 158 VSAC entries. — [DB]
- Browser-side keyless calls in `terminology-lookup.ts`: Clinical Tables (`icd10cm`, `loinc_items`, `snomedct_problems`) and RxNav. — [terminology-lookup.ts:L15-L70](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/terminology-lookup.ts#L15)
- `nlp-extract-concepts` calls the Google Gemini API (`gemini-3.5-flash-lite`, `GEMINI_API_KEY`). On error it returns `{concepts: []}`. — [nlp-extract-concepts/index.ts:L19-L51](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/nlp-extract-concepts/index.ts#L19)
- No references to `snowstorm`, `fhir.loinc.org` or `tx.fhir.org` were found in `src/` or `supabase/functions/` (grep for the API hostnames).
- `umls_cache` entries were written today (latest SNOMED 00:45, ICD10CM 10:40, RxNorm 10:10). That confirms the UMLS key is configured and live. — [DB]

### Inferences
- "Mocked" terminology mostly lives in the hardcoded maps and the regex trigger, not in fake API responses. The API layer itself is real.
- A plan should add server-side authorization or rate-limiting to `umls-proxy` before using it more heavily. That depends on the separate auth-hardening plan (`docs/edge-function-auth-hardening-plan.md`).

### Gaps
- I could not list the edge-function secrets, so I can't confirm whether `GEMINI_API_KEY` or `VSAC_AUTO_STAGE_MODE` are set.
- The cause of the VSAC 400s was not investigated (no log access used).

---

## Q5. Which value sets are published/wired, and where are they consumed?

### Takeaway
24 value sets are published: 7 locally authored "starter" sets with local OIDs and 17 real VSAC imports from 2026-11-23. Lab, allergy, diagnosis and CT sets are published, but **only some are consumed through explicit dependencies**:
- The diagnosis sets are wired to Admission Diagnosis Coding.
- The CT Abdomen and Pelvis set is wired to billing.
- The allergy sets are used only implicitly by Safety Rule 1's "scan all published" logic.
- The 4 lab sets have **no consumer at all**.

**"High-Acuity ED Presentations" does not exist in the DB**, so Safety Rule 3, the CDS order-set trigger and the analytics cohort strip that depend on it are dormant. The same goes for Anticoagulants, NSAIDs, Sepsis Indicators and all 11 Drug-Allergy dependency names.

### Cited Findings
- **Published value sets** — [DB: custom_value_sets]

  Local root OID `2.25.111443151077358796495519981874781396693.*`, created 2026-09-01 / 09-29:
  - Hemoglobin Lab Panels (LOINC, 4)
  - Type 2 Diabetes Mellitus (ICD-10, 5)
  - Drug-Allergy Reactions (MedDRA, 4)
  - Community-Acquired Pneumonia (6)
  - Opioid Analgesics (RxNorm, intensional, 4)
  - Specialist Consult Triggers (SNOMED, 7)
  - Chronic Condition Risk-Adjustment Diagnoses (ICD-10, 10, Billing)

  Real VSAC OIDs, all published 2026-11-23:
  - Labs: Hemoglobin lab test (11), Leukocyte count lab test (5), Creatinine Mass Per Volume (3), Glucose Lab Test Mass Per Volume (16)
  - Allergy and drug: Penicillin Allergy RXNORM (177), Penicillin Allergy SCT (61), Beta lactam ingredients… RXNORM (222), Sulfonamides (63), Allergy/Intolerance Substance, Environmental (66), Anticoagulants for VTE Prophylaxis (16)
  - Diagnoses: Hypertension (ICD, 37), CAP Pneumonia Diagnostic (ICD, 51), Ischemic Stroke (grouping, 200), AHA GWTG Hyperlipidemia (24), AHA GWTG Atrial Fibrillation (27)
  - Imaging: CT Abdomen and Pelvis (grouping, 44), CT Abdomen or Pelvis SCT (328)

  Deprecated: Isolation Precaution Diagnoses, Inpatient-Only Procedures (Starter Set).
- Publish migrations:
  - `20261124164406_publish_vsac_lab_test_value_sets.sql`
  - `20261124164456_publish_vsac_allergy_value_sets.sql`
  - `20261124170000_publish_diagnosis_value_sets_and_wire_admission.sql`
  - `20261124120000_wire_ct_abdomen_pelvis_value_set_to_billing.sql`

  All are applied live per `supabase_migrations.schema_migrations`. They mirror the UI's "Approve & Publish" fields. — [migrations](https://github.com/srikanthputta-hub/spehr/tree/478660c/supabase/migrations); [DB]
- **`value_set_dependencies`** — [DB]
  - Linked and published:
    - "Admission Diagnosis Coding" → the 5 diagnosis sets (`src/lib/diagnosis-value-set-map.ts`)
    - "Auto Admin — Invoice Imaging Charges" → CT Abdomen and Pelvis (`auto-doc.server.ts`, `billing-pricing.ts` `lookupImagingCpt`)
    - "Auto Admin — Invoice Risk-Adjustment Coding" → Chronic Condition Risk-Adjustment Diagnoses
    - "Auto Doc — Specialist Consult" → Specialist Consult Triggers (`ClinicalTriggersBanner.tsx`)
  - Linked but **deprecated**: "Auto Admin — Isolation/Status Flags" → Isolation Precaution Diagnoses ×2 and Inpatient-Only Procedures. Consumers load published sets only, so the isolation badge and inpatient-only suggestions are effectively off.
  - Unlinked: Safety Alerts Engine → Anticoagulants, NSAIDs, High-Acuity ED Presentations, Sepsis Indicators.
  - Unlinked: 11 Drug-Allergy rows, e.g. "Penicillin Class Drugs", "Penicillin Allergy RXNORM(optum)", "Penicillin/Beta-Lactam Allergens", "Cephalosporin Drugs/Allergens", "Sulfa Allergens", "Sulfonamide Drugs", "Iodinated Contrast Agents", "NSAID Hypersensitivity Allergens".
  - "Auto IT — Discharge Dual-Coding" is a dynamic placeholder with no value set.
- High-Acuity references in code:
  - `HIGH_ACUITY_VS_NAME = "High-Acuity ED Presentations"` ([useCohortCounts.ts:L18](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/hooks/useCohortCounts.ts#L18))
  - Safety Rule 3 ([safety-alerts-engine.ts:L45, L620-L650](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/safety-alerts-engine.ts#L620))
  - CDS order sets ([useCdsSuggestionsWatcher.ts:L97](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/hooks/useCdsSuggestionsWatcher.ts#L97))
  - the analytics strip ([CohortCountsStrip.tsx:L75-L140](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/analytics/CohortCountsStrip.tsx#L75))

  No `custom_value_sets` row has this name. — [DB]
- The 4 lab sets: grepping for their names in `src/` finds no consumer, and they have no dependency rows. — [grep]; [DB]
- Membership spot checks against published sets — [DB]:
  - Covered: amoxicillin 723 (Penicillin Allergy RXNORM and Beta-lactam); 718-7, 6690-2, 2160-0, 2345-7 (the lab sets); I10 (Hypertension); 74177 (CT Abdomen and Pelvis); 169071000 (CT Abdomen or Pelvis SCT).
  - Not in any published set: SNOMED 38341003 (Hypertension), 764146007 (penicillin substance), lisinopril 29046, 70618.
- Other consumers:
  - `ClinicalTriggersBanner`, `BedManagementBoard`, `nlp-validate.ts`, `diagnosis-value-set-map.ts` and `billing-pricing.ts` use `loadPublishedValueSetsForConsumer`.
  - `coding-pipeline.ts` coverage and `umls-validate-code.ts` filter `status='published'`.

  — [grep results]; [CLAUDE.md "Drafts must stay inert"]
- 1 of 26 value sets has ever been pushed to the FHIR server (`fhir_published_at` set only on the now-deprecated Isolation Precaution Diagnoses). — [DB]

### Inferences
- The earlier "publish + wire" work (allergy, labs) published content but mostly did not create consumer bindings. The diagnosis and CT work did create real bindings.
- The quickest real value from the Auto Terminologist would be to close the 16 unlinked dependency rows, for example by aliasing the "Anticoagulants" dependency to "Anticoagulants for VTE Prophylaxis" after clinical review, or by authoring High-Acuity and Sepsis sets. That would turn on dormant Safety and CDS rules.

### Gaps
- The task brief describes High-Acuity ED Presentations as published or wired. The live DB contradicts this. It may have existed on the old Lovable project (`fjncfbqwyrenoavhkvdr`; the roadmap mentions "production's 53 sets"), which I did not query.

---

## Q6. Governance: approval workflow, roles, versioning, audit trail, release tracking

### Takeaway
A governance *shape* exists: draft → review → published → deprecation-suggested → deprecated, with a steward gate, `change_history`, an activity log, VSAC provenance fields and a DB guard against the engine self-publishing. It is not enforceable:
- every role has the steward permission;
- RLS lets anon do anything on `custom_value_sets`;
- the actor is a hardcoded string;
- versions never change;
- `peer_reviewer` is always empty;
- the "protect published" trigger function is not attached.

### Cited Findings
- Status workflow:
  - `transitionStatus()` updates `status` and appends `{at, actor: "S.P.E.H.R. Terminology Services", change: "Status: x → y"}` to `change_history`, then logs to `terminology_activity_log`.
  - "Approve & Publish" and "Return to draft" are wrapped in `stewardGate("dictionary.steward_approve")`.
  - Deprecation now files a governed `deprecate` request instead of flipping status directly.

  — [ValueSetLibrary.tsx:L539-L580, L584-L623, L985-L1010](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/dictionary/ValueSetLibrary.tsx#L539)
- VSAC import and "Re-sync from VSAC" (steward-gated) append "Re-synced from VSAC — N codes, was M (…added, …removed)". The version is not bumped. — [ValueSetLibrary.tsx:L386-L500, L1390](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/dictionary/ValueSetLibrary.tsx#L386)
- Role gate source: `useRolePermissions()` reads `role_permissions` for the *UI-selected* `activeRole` and facility. There is no login. — [src/hooks/useRolePermissions.ts:L1-L50](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/hooks/useRolePermissions.ts#L1)
- The seed migration enabled `dictionary.steward_approve` only for Admin (RN, MD, PharmD, Finance and Reception were false). **Live, all 6 roles × 5 facilities are `is_active=true`** (30 rows). `role_permissions` RLS allows anyone to INSERT and UPDATE. — [20260930000000_seed_dictionary_steward_approve_permissions.sql:L35-L42](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/migrations/20260930000000_seed_dictionary_steward_approve_permissions.sql#L35); [DB: role_permissions, pg_policies]
- RLS — [DB: pg_policies]:
  - `custom_value_sets_all` is ALL for `public` using `true`.
  - `terminology_requests` allows anon insert, select and update.
  - `medical_terminology` allows anon insert, update and delete.
  - `value_set_dependencies` allows anon select and update.
  - `umls_cache` writes are service_role only.
- DB guards — [DB: pg_proc, information_schema.triggers]:
  - `guard_auto_staged_value_set` trigger is attached; it applies to service_role only.
  - The `protect_published_value_sets()` function exists. It would block published → draft and shrinking a published code list. It is **not attached to any trigger**.
- Versioning: all 26 rows have `version = "1.0.0"`. — [DB]
- Authorship and review — [DB]:
  - `peer_reviewer` is null on all 26.
  - `author` is null on the 17 VSAC imports.
  - `steward` holds the VSAC publisher (Optum, Mathematica, Joint Commission…) or "S.P.E.H.R. Terminology Services".
  - `provenance` is null on all 26: no auto-staged rows exist yet.
  - Most rows have 2 `change_history` entries (→review, →published).
- Audit and release tracking:
  - `terminology_activity_log` (184 rows; mostly 166 "drafted" entries from 2026-11-12)
  - `auto_terminologist_log`
  - `terminology_audit` (resolver attempts only)
  - `nlp_audit_logs`
  - There is no release/changeset table and no per-release manifest. `fhir_published_at` is the only "release" marker, and only 1 row has it.

  — [DB]
- CLAUDE.md admits the limit: "there is no login on spehr.live, so the DB trigger separates 'the engine' from 'everyone else' — it cannot tell which person published." — [CLAUDE.md, VSAC section]
- In the Activity panel, "drafted" deprecate requests wait for a human Approve/Dismiss (`approveDeprecation`/`dismissDeprecation`). — [AutoTerminologistActivity.tsx:L387-L520](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/dictionary/AutoTerminologistActivity.tsx#L387)

### Inferences
- The two-person rule (author ≠ reviewer), semantic versioning, release bundles and real identity are all missing. These are the main governance pieces a terminologist plan needs to add.
- Live drift from the seed (all roles can steward) suggests someone toggled the permissions in the UI. Without auth, the gate is decorative.

### Gaps
- I couldn't determine who flipped the steward permissions or when, beyond `updated_at` (which I did not query).

---

## Q7. Simulated or decorative vs genuinely functional; bugs, dead code, broken pieces

### Takeaway
**Genuinely functional:**
- the UMLS/RxNav/VSAC gateway and its cache
- VSAC import and re-sync in the Value Set Library
- the crosswalk studio
- the published-only value-set consumers (admission diagnosis, CT billing, risk adjustment, specialist consult, Safety Rule 1)
- the cron-driven cycle scheduler and lease

**Decorative, vestigial or broken:**
- most of the Auto Terminologist's per-cycle output
- the `confidence` column
- the steward gate
- several unrendered components
- localStorage-only audits and queues
- dormant safety/CDS rules
- the empty CHV, QA and rule tables
- the miscoded allergies and malformed dictionary LOINC rows

### Cited Findings (bugs and broken pieces, with location)
1. Requests can never progress: `recommended_type` is set at insert, so the demand pass skips them; attempts are exhausted. 174 rows are stuck pending. — [cycle.ts:L656](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L656); [DB]
2. Log flooding: 27,658 "requested" rows, because the module-level `requestLogTracker` resets per isolate. — [cycle.ts:L374, L641-L652](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L374); [DB]
3. `occurrence_count` is inflated by sweep re-visits (max 2,788), which corrupts the impact sort. — [value-set-registry.ts:L1296-L1345](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/value-set-registry.ts#L1296); [DB]
4. The sweep files Drug-Allergy requests containing unrelated drugs, named after the first allergy only; condition requests are named after free-text CC; allergy-class requests have empty seeds. — [cycle.ts:L1000-L1090](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L1000)
5. `tryUmlsSuggestion` never succeeds (0 log rows ever). If it did, it would overwrite real seed codes. — [cycle.ts:L401-L445, L617](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L401)
6. Pair auto-link uses exact name match against dependency names that don't exist as value sets, so it always links 0. — [cycle.ts:L852-L911](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L852); [DB]
7. Staleness thresholds are inconsistent: 183 days server-side vs `STALE_VALUE_SET_DAYS = 365` in the UI. — [cycle.ts:L137](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L137); [AutoTerminologistActivity.tsx:L208](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/dictionary/AutoTerminologistActivity.tsx#L208)
8. A doc comment says `draft` is the default stage mode, but `parseStageMode` defaults to `preview`. — [cycle.ts:L1332](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L1332); [vsac-discovery.ts:L93-L99](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/vsac-discovery.ts#L93)
9. CLAUDE.md is out of date. It says create requests draft through `safeUpsertValueSet()`, and that `runQualityGate` failure is "where a 'held, nothing drafts' symptom would show up". The current code never drafts from the demand pass; it only stamps a recommendation (the message at L705-L706 says "no value set created"). — [CLAUDE.md "Auto Terminologist (demand-mode)"]; [cycle.ts:L705](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/auto-terminologist-cycle.ts#L705)
10. `gap_from_approval` gaps (4,498 rows) are only logged and never filed as requests. — [coding-pipeline.ts:L1314-L1325](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/coding-pipeline.ts#L1314)
11. VSAC catalog search returns HTTP 400 intermittently (9 errors), and 137 requests are permanently exhausted at 3 attempts. — [DB]
12. Allergy miscoding: cephalosporins → "Penicillin" 764146007; class-level codes for morphine and ibuprofen; RxCUI never populated. — [allergen-map.ts:L21-L78](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/allergen-map.ts#L21); [DB]
13. `medical_terminology` has 77 non-LOINC "LOINC" rows all labelled "Comprehensive metabolic panel", and 5 "VSAC" rows that are OIDs. — [DB]
14. lab_results LOINC is 0%; vitals LOINC is 0.1% and stored comma-joined; CUI is 0% everywhere; radiology indication ICD-10 is 0%. — [DB]
15. ICD display error: K21.9 is labelled "with esophagitis". The regex trigger maps chest pain to I20.9 Angina. — [DB: conditions, auto_code_patient_complaint]
16. Dead or unrendered components: `QaGovernanceQueue`, `ValueSetBuilder`, `AutoApiEventsFeed`, `AutoApiCard`, `LiveTerminologyMatrixPanel` (schema mismatch), `TerminologyMetricsStrip`. — [system-admin.tsx:L118-L144](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/routes/system-admin.tsx#L118)
17. Vestigial: `auto_terminologist_log.confidence` and its UI display; `ACTIONABLE_STATUSES` includes "umls-suggested", which never occurs. — [AutoTerminologistActivity.tsx:L138](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/components/admin/dictionary/AutoTerminologistActivity.tsx#L138); [CLAUDE.md]
18. Unattached DB function `protect_published_value_sets()`. — [DB]
19. The browser hook runs the full cycle (sweep, request filing, value-set status writes) as **anon** from any open tab. That only works because of permissive RLS. — [useAutoTerminologist.ts](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/hooks/useAutoTerminologist.ts); [DB: pg_policies]
20. The `auto-terminologist-cycle` and `umls-proxy` edge functions have CORS `*` and only anon-JWT verification. — [auto-terminologist-cycle/index.ts](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/auto-terminologist-cycle/index.ts)
21. `fhir-terminology` is a deployed 410 shell, correctly unused. — [DB: get_edge_function]
22. Activity panel "Dormant Consumer Rules" currently shows 16 dormant rules: 4 Safety, 11 Drug-Allergy, 1 dual-coding placeholder. These are real counts, but the pair-link pass that is supposed to fix them can't. — [DB]

### Inferences
- The biggest leverage points for a plan:
  - (a) fix the request lifecycle so stamped requests surface for decision and the noise stops;
  - (b) collapse the sweep's gap filings onto one request per code, not per free-text display;
  - (c) bind the unlinked dependency names to real sets;
  - (d) fix source coding (allergen map, lab_results/vitals LOINC, CUI);
  - (e) make governance real (auth, two-person review, versioning).

### Gaps
- I did not run the app UI, so I can't say what the panel visually shows beyond what the code renders.
- I did not inspect `useCodingPipelineSweep` or `admit-patient.ts` in depth.

---

## Q8. MySpehr patient portal's use of terminology (CHV sub-lines)

### Takeaway
From this repo, MySpehr's CHV ("plain-English") sub-lines can only be seen indirectly. spehr contains a hand-written `chv-translations.ts` lay-text map that nothing in spehr imports, an empty `chv_translations` table, and a toggle comment saying the sub-lines hide when AUTO API is off. Inside spehr, "CHV" is otherwise used in reverse, as a lay→clinical step in the coding pipeline.

### Cited Findings
- `chv-translations.ts` holds a hand-written `BY_CODE` map of lay explanations for ICD-10, SNOMED and LOINC codes (e.g. "I63.9": "A stroke — a part of the brain has lost its blood supply.") and `translateCode()`. Its header says returning `null` makes "the patient portal hide the sub-line". No file in `src/` imports it. — [chv-translations.ts:L1-L93](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/chv-translations.ts#L1); [grep]
- The `chv_translations` table (professional_term, vocabulary, source_code, umls_cui, consumer_term, reading_level, language, source) has **0 rows**. — [DB]
- `useAutomationEnabled.ts` says that when `auto_api_enabled` is OFF, "MySpehr CHV sub-lines hide". That implies MySpehr reads the same `system_settings` flag. — [useAutomationEnabled.ts:L244-L250](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/hooks/useAutomationEnabled.ts#L244)
- In spehr, `umls-proxy` has a `chv` action (UMLS search with `sabs=CHV`). `coding-pipeline.ts` uses `resolveChv` as a fallback (lay → clinical) for chief complaints. `umls_cache` has 15 CHV entries. — [umls-proxy/index.ts:L866-L876](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/umls-proxy/index.ts#L866); [coding-pipeline.ts:L264-L267](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/coding-pipeline.ts#L264); [DB]
- CLAUDE.md: MySpehr is FHIR-native, reads the same Medblocks FHIR server and "does not talk to S.P.E.H.R. directly". Only spehr's code is in this repo. — [CLAUDE.md "Product topology"]

### Inferences
- MySpehr probably has its own copy of the CHV map, or calls UMLS CHV itself. If an Auto Terminologist plan wants a governed patient-facing vocabulary, the empty `chv_translations` table is the obvious home. Codes that MySpehr shows come from FHIR resources, so spehr's coding errors (e.g. cefazolin → "Penicillin") would surface to patients.

### Gaps
- The MySpehr repo was not read, so its actual CHV implementation is unknown.
