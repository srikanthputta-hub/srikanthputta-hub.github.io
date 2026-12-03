# VSAC authoring packets for SPEHR's five dormant value sets

Prepared 2026-12-03 for entry in the VSAC Authoring Tool. Each packet tells you either to **import an existing VSAC set by OID** or to **author a new set** in VSAC, with the fields laid out the way the Authoring Tool asks for them.

**How the codes were checked.** RxNorm codes were checked one by one against RxNav (`historystatus` and `related`), RxNorm release of 02-Nov-2026; every code listed below came back `Active` with the stated term type. SNOMED CT codes were checked with `CodeSystem/$validate-code` on tx.fhir.org against **SNOMED CT International 20260701**. A deliberately fake code (`1234567`) came back `result=false`, so the check does reject unknown codes. SPEHR's VSAC gateway (`umls-proxy`) and NLM's UTS/VSAC hosts were not reachable from this session, so VSAC-side facts (OIDs, stewards, expansion sizes) come from public mirrors of VSAC content (CSIRO Ontoserver, mostly snapshots from 2017–2022) and from the eCQI Resource Center. **Before importing any reused OID, open it in VSAC and confirm it is still Active and maintained.** When you author, VSAC will re-validate every code against the current SNOMED US Edition (20260901) and RxNorm; anything it flags overrides this document.

## What SPEHR actually matches on (read this first)

A value set only works if its codes are the exact strings the consumer compares against. Every SPEHR consumer below uses **exact string equality on the extensional code list** (`extensionalContains`, [safety-alerts-matching.ts:L80](https://github.com/srikanthputta-hub/spehr/blob/478660c/supabase/functions/_shared/safety-alerts-matching.ts#L80)). There is no hierarchy or TTY normalization at match time. So whatever you author, SPEHR sees only the codes in the imported expansion.

| Set (exact name SPEHR expects) | Consumer (file:line) | Code system matched | Field compared |
|---|---|---|---|
| **Anticoagulants** | Safety Rule 2, bleed risk ([safety-alerts-engine.ts:L515–L541](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/safety-alerts-engine.ts#L515)) | RxNorm | `medication_orders.rxnorm_code` |
| **NSAIDs** | Safety Rule 2 ([safety-alerts-engine.ts:L139](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/safety-alerts-engine.ts#L139)); *also* a Drug-Allergy dependency row "NSAIDs" (purpose `nsaid-hypersensitivity`) | RxNorm | `medication_orders.rxnorm_code` |
| **High-Acuity ED Presentations** | Safety Rule 3 ([L620–L651](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/safety-alerts-engine.ts#L620)); CDS watcher ([useCdsSuggestionsWatcher.ts:L97](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/hooks/useCdsSuggestionsWatcher.ts#L97)); cohort strip ([useCohortCounts.ts:L18–L83](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/hooks/useCohortCounts.ts#L18)) | SNOMED CT | Rule 3: SNOMED codes in *approved* `nlp_audit_logs`; cohort: `conditions.snomed_code` |
| **Sepsis Indicators** | Safety Rule 4 ([L654–L670](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/safety-alerts-engine.ts#L654)); CDS "Sepsis Bundle" ([cds-order-sets.ts:L144](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/cds-order-sets.ts#L144)) | SNOMED CT | SNOMED codes in *approved* `nlp_audit_logs` |
| **Penicillin Class Drugs** | Drug-Allergy dependency row (purpose `penicillin`); Safety Rule 1 scans *every* published set whose name shares a token with the allergy substance ([L406–L426](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/safety-alerts-engine.ts#L406)) | RxNorm | `medication_orders.rxnorm_code` |

**Granularity matters for the drug sets.** SPEHR writes mixed RxNorm term types to `medication_orders.rxnorm_code` (live DB): ingredient (IN) codes such as apixaban 1364430, aspirin 1191 and amoxicillin 723; salt (PIN) codes such as clopidogrel bisulfate 236991 and azithromycin monohydrate 1298839; and one clinical-drug (SCD) code, amoxicillin 875 MG / clavulanate 125 MG Oral Tablet 562508. Most VSAC medication sets are SCD/SBD-level, so they would match none of SPEHR's IN/PIN orders. For example, the already-imported "Anticoagulants for VTE Prophylaxis" (2.16.840.1.113762.1.4.1147.130) is 16 SCDs and contains **no** SPEHR code, so binding it to "Anticoagulants" would not fire Rule 2 for apixaban. The packets below are therefore **ingredient-level: IN plus PIN, plus MIN where combination products matter**. The durable fix is in SPEHR: normalize the ordered RxCUI to its ingredient through RxNav before matching. That is a code change, not a value-set change, and belongs in Phase 0.

**Naming and linking.** When a VSAC set is imported, SPEHR stores its VSAC name and auto-links every `value_set_dependencies` row whose `value_set_name` matches that name **exactly** ([value-set-registry.ts](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/value-set-registry.ts)). The High-Acuity cohort strip looks up `custom_value_sets.name = 'High-Acuity ED Presentations'` directly. So either give the VSAC set exactly the name in the table, or, after importing a set with a different name, have a steward set `value_set_dependencies.value_set_id` by hand and rename the SPEHR row.

**Two blockers no value set fixes.** (1) Rules 3 and 4 fire only on `nlp_audit_logs` rows with `status = 'approved'`. There are **0** approved rows today (live DB), so these rules stay silent even after the sets are published. (2) The CDS watcher reads only top-level `"SNOMED CT"` / `snomed` string arrays in `standardized_output`, while the live rows store codes under `stream_a`/`stream_b`, which the safety engine reads. So the CDS order-set path may never see the codes. Both are code issues for Phase 0.

---

## 1. Anticoagulants: author new (reuse candidate noted)

**Reuse check.**
- **2.16.840.1.113762.1.4.1021.9 "Anticoagulant ingredient specific"** (TJC EH Steward, extensional RxNorm, 10 ingredient codes, mirror version 20170811). This matches SPEHR's granularity and contains apixaban 1364430. It lacks edoxaban, bivalirudin, desirudin and all salt (PIN) forms, and its currency could not be confirmed. It is an acceptable stopgap import if it is still Active in VSAC.
- **2.16.840.1.113762.1.4.1206.19 "Anticoagulant Medications"** (eCQM 2026). Its inclusion criteria list **clopidogrel and prasugrel**, which are antiplatelets. Not a fit unless you deliberately want antiplatelets in.
- **2.16.840.1.113762.1.4.1147.130** (already imported) is SCD-level and VTE-prophylaxis-only. Not a fit.

**Recommendation:** author the set below.

| VSAC field | Value |
|---|---|
| Name | Anticoagulants |
| Code system | RxNorm (validated against 02-Nov-2026) |
| Definition type | Extensional |
| Clinical focus | Systemic anticoagulant drugs at ingredient level, for bleeding-risk decision support when two anticoagulants, or an anticoagulant and an NSAID, are active together. |
| Data element scope | Medication order or active medication; matched on the ordered RxNorm ingredient or precise-ingredient code. |
| Inclusion criteria | RxNorm IN and PIN concepts for vitamin K antagonists, direct oral anticoagulants (factor Xa and direct thrombin inhibitors), unfractionated heparin, low-molecular-weight heparins, fondaparinux, and parenteral direct thrombin inhibitors. |
| Exclusion criteria | Antiplatelet agents (aspirin, P2Y12 inhibitors), thrombolytics, clinical-drug (SCD/SBD) and pack concepts, and non-US-marketed forms. |

**Codes (30): 13 IN + 17 PIN, all RxNav Active**

| RxCUI | Term (exact RxNorm name) | TTY |
|---|---|---|
| 1364430 | apixaban | IN |
| 1114195 | rivaroxaban | IN |
| 1037042 | dabigatran etexilate | IN |
| 1037041 | dabigatran etexilate mesylate | PIN |
| 1599538 | edoxaban | IN |
| 1599564 | edoxaban tosylate | PIN |
| 11289 | warfarin | IN |
| 114194 | warfarin sodium | PIN |
| 82118 | warfarin potassium | PIN |
| 5224 | heparin | IN |
| 9877 | heparin sodium | PIN |
| 20044 | heparin calcium | PIN |
| 235473 | heparin, porcine | PIN |
| 314659 | heparin sodium, porcine | PIN |
| 1856273 | heparin, bovine | PIN |
| 236025 | heparin sodium, bovine | PIN |
| 67108 | enoxaparin | IN |
| 221095 | enoxaparin sodium | PIN |
| 67109 | dalteparin | IN |
| 82137 | dalteparin sodium | PIN |
| 69646 | tinzaparin | IN |
| 104466 | tinzaparin sodium | PIN |
| 235995 | tinzaparin sodium,porcine | PIN |
| 321208 | fondaparinux | IN |
| 322154 | fondaparinux sodium | PIN |
| 15202 | argatroban | IN |
| 1546207 | argatroban anhydrous | PIN |
| 60819 | bivalirudin | IN |
| 2380556 | bivalirudin trifluoroacetate | PIN |
| 114934 | desirudin | IN |

**Deliberately excluded:** aspirin 1191, clopidogrel 32968 / clopidogrel bisulfate 236991, prasugrel 613391 (antiplatelets, not anticoagulants); SCD/SBD forms such as apixaban 2.5 MG Oral Tablet 1364435 (SPEHR orders at IN level).

**Needs clinical judgment:**
1. **Antiplatelets.** SPEHR's most common real combination is apixaban (79 orders) with aspirin (92) or clopidogrel bisulfate (10). Leaving antiplatelets out means Rule 2 never fires on these combinations. Clinically they do raise bleeding risk. Options: add them here (the name then becomes inaccurate), add aspirin to NSAIDs (see packet 2), or author a separate "Antiplatelet Agents" set and extend Rule 2 to read it (a code change).
2. **Heparin flushes.** At ingredient level, low-dose heparin line flushes match too. Decide whether that is acceptable or whether Rule 2 needs dose or route logic.
3. **Desirudin and tinzaparin** are no longer US-marketed (an inference, not checked). Keep them for completeness or drop them.

## 2. NSAIDs: author new (both reuse candidates rejected)

**Reuse check.**
- **2.16.840.1.113762.1.4.1213.9 "NSAIDs"** (Meaningful Drug Interaction Alerts Steward, 184 codes). SCD-level, so it would match none of SPEHR's ingredient-level orders. Rejected.
- **2.16.840.1.113762.1.4.1200.168 "NSAID Ingrediant"** (Cliniwiz Steward, 22 IN). **Contains acetaminophen 161, dihydroergotamine 3418 and sumatriptan 37418, none of which are NSAIDs.** Acetaminophen is ordered 22 times in SPEHR, so importing this set would fire false bleed alerts for apixaban plus acetaminophen. Rejected. This is a concrete example of why reuse still needs review.

| VSAC field | Value |
|---|---|
| Name | NSAIDs |
| Code system | RxNorm (02-Nov-2026) |
| Definition type | Extensional |
| Clinical focus | Systemic non-steroidal anti-inflammatory drugs at ingredient level, for bleeding-risk decision support with concurrent anticoagulants. |
| Data element scope | Medication order or active medication; matched on the ordered RxNorm IN or PIN code. |
| Inclusion criteria | RxNorm IN and PIN concepts for propionic acid derivatives, acetic acid derivatives, oxicams, fenamates, COX-2 selective inhibitors, nabumetone and diflunisal, in systemically administered forms. |
| Exclusion criteria | Acetaminophen; triptans and ergots; topical-only salt forms; aspirin and other salicylates (pending decision 1 below); non-US-marketed salt forms. |

**Codes (34): 19 IN + 15 PIN, all RxNav Active**

| RxCUI | Term | TTY | | RxCUI | Term | TTY |
|---|---|---|---|---|---|---|
| 5640 | ibuprofen | IN | | 1429044 | ibuprofen, sodium salt | PIN |
| 36761 | ibuprofen lysine | PIN | | 7258 | naproxen | IN |
| 142442 | naproxen sodium | PIN | | 35827 | ketorolac | IN |
| 28200 | ketorolac tromethamine | PIN | | 3355 | diclofenac | IN |
| 203214 | diclofenac sodium | PIN | | 81997 | diclofenac potassium | PIN |
| 140587 | celecoxib | IN | | 41493 | meloxicam | IN |
| 5781 | indomethacin | IN | | 1294612 | indomethacin sodium | PIN |
| 258329 | indomethacin sodium trihydrate | PIN | | 6142 | ketoprofen | IN |
| 28199 | ketoprofen lysine | PIN | | 24605 | etodolac | IN |
| 31448 | nabumetone | IN | | 8356 | piroxicam | IN |
| 10237 | sulindac | IN | | 32613 | oxaprozin | IN |
| 660767 | oxaprozin potassium | PIN | | 4502 | flurbiprofen | IN |
| 91351 | flurbiprofen sodium | PIN | | 3393 | diflunisal | IN |
| 4331 | fenoprofen | IN | | 267171 | fenoprofen calcium | PIN |
| 257844 | mefenamate | IN | | 6693 | mefenamic acid | PIN |
| 10636 | tolmetin | IN | | 42935 | tolmetin sodium | PIN |
| 588003 | meclofenamate | IN | | 6677 | meclofenamate sodium | PIN |

**Deliberately excluded:**
- diclofenac epolamine 40968 (topical patch) and diclofenac diethylammonium 236125 (topical gel): topical-only salts with minimal systemic exposure;
- piroxicam cinnamate 33787 and piroxicam-beta-cyclodextrin 68115: not US-marketed (an inference);
- acetaminophen 161, sumatriptan 37418 and dihydroergotamine 3418: not NSAIDs;
- aspirin 1191, acetylsalicylate sodium 314293 and salsalate 36108: see decision 1.

Two corrections were caught during validation. RxCUI 6835, which looks like mefenamic acid, is actually **methimazole**. Mefenamic acid's ingredient code is **257844 "mefenamate"**; 6693 "mefenamic acid" is the PIN.

**Needs clinical judgment:**
1. **Aspirin.** Including aspirin 1191 (and acetylsalicylate sodium 314293) makes Rule 2 fire on SPEHR's most common real combination, apixaban plus aspirin. Low-dose aspirin is chemically an NSAID and clinically a bleeding risk with a DOAC, but it is usually managed as an antiplatelet. Decide here, or under packet 1.
2. **One name, two consumers.** A Drug-Allergy dependency row is also named "NSAIDs" (purpose `nsaid-hypersensitivity`), and exact-name linking will bind both rows to this set. For NSAID *hypersensitivity*, aspirin cross-reactivity (aspirin-exacerbated respiratory disease) argues **for** including aspirin. For *bleed risk* you may want it out. If the answers differ, rename one dependency (for example to "NSAID Hypersensitivity Allergens") so each binds to its own set.
3. **Route.** At ingredient level, ophthalmic ketorolac is indistinguishable from IV ketorolac. Accept the false positives or add route logic to Rule 2.
4. **Salsalate**, a non-acetylated salicylate with little antiplatelet effect: include or not.

## 3. Penicillin Class Drugs: author new (existing published set is incomplete for SPEHR)

**Reuse check.**
- **2.16.840.1.113762.1.4.1078.731 "Penicillin Allergy RXNORM"** (177 codes, already imported and published in SPEHR on 2026-11-23). It contains amoxicillin 723 and SPEHR's amoxicillin/clavulanate SCD 562508, and no cephalosporins. But SPEHR's stored expansion has **no ampicillin 733, penicillin G 7980, penicillin V 7984, piperacillin 8339 or piperacillin/tazobactam 74169** (live DB). So a penicillin-allergic patient ordered pip/tazo or ampicillin is not caught through this set.
- **2.16.840.1.113762.1.4.1196.1370 "Beta lactam ingredients for allergy determination RXNORM"** (222, also published). It does contain those ingredients, but it also contains cephalosporins (for example ceftriaxone 2193). Its name shares no token with an allergy substance written as "Penicillin", so Rule 1's name match does not use it for penicillin allergies.

**Check in VSAC first:** if the current VSAC expansion of .731 now includes ampicillin, penicillin G/V and piperacillin, a re-sync plus a manual binding of the "Penicillin Class Drugs" dependency to .731 may be enough. Otherwise author:

| VSAC field | Value |
|---|---|
| Name | Penicillin Class Drugs |
| Code system | RxNorm (02-Nov-2026) |
| Definition type | Extensional |
| Clinical focus | Penicillin-class antibiotics at ingredient level (including beta-lactamase-inhibitor combinations), for drug-allergy decision support in patients with a documented penicillin allergy. |
| Data element scope | Medication order; matched on the ordered RxNorm IN, PIN, MIN or SCD code. |
| Inclusion criteria | RxNorm IN and PIN concepts for natural, aminopenicillin, antistaphylococcal, carboxy- and ureido-penicillins; US-marketed MIN combinations with clavulanate, sulbactam or tazobactam; and any SCD that SPEHR's order catalog writes directly. |
| Exclusion criteria | Cephalosporins, carbapenems and monobactams (separate sets); non-US multi-ingredient combinations (for example with ambroxol or bromhexine). |

**Codes (39): 10 IN + 24 PIN + 4 MIN + 1 SCD, all RxNav Active**

- **IN:** amoxicillin 723 · ampicillin 733 · penicillin G 7980 · penicillin V 7984 · piperacillin 8339 · nafcillin 7233 · oxacillin 7773 · dicloxacillin 3356 · ticarcillin 10591 · carbenicillin 2015
- **PIN:** amoxicillin anhydrous 1297882 · amoxicillin trihydrate 133008 · amoxicillin sodium 267360 · ampicillin trihydrate 203115 · ampicillin (anhydrous) 221058 · ampicillin sodium 81953 · hetacillin potassium 1299048 · penicillin G potassium 203133 · penicillin G benzathine 7982 · penicillin G procaine 7983 · penicillin G sodium 9900 · penicillin V benzathine 18926 · penicillin V potassium 203195 · penicillin V calcium 236517 · piperacillin anhydrous 1546000 · piperacillin sodium 203134 · nafcillin sodium 9893 · nafcillin sodium monohydrate 485026 · oxacillin sodium 9898 · dicloxacillin sodium 267257 · ticarcillin disodium 142447 · carbenicillin disodium 258332 · carbenicillin indanyl sodium 56461 · carbenicillin phenyl sodium 42580
- **MIN:** amoxicillin / clavulanate 19711 · ampicillin / sulbactam 1009148 · piperacillin / tazobactam 74169 · clavulanate / ticarcillin 113931
- **SCD:** amoxicillin 875 MG / clavulanate 125 MG Oral Tablet 562508 (SPEHR writes this code directly)

**Needs clinical judgment:**
1. **Cephalosporin cross-reactivity.** Keep cephalosporins out of this set (current allergy practice does not treat all cephalosporins as contraindicated), and decide separately whether a "Cephalosporin Drugs" set, which already has its own dependency row, should include only side-chain-similar first-generation agents such as cephalexin and cefadroxil. Note that SPEHR currently **codes cephalosporin allergies as SNOMED 764146007 "Penicillin"** ([allergen-map.ts:L21–L78](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/allergen-map.ts#L21)), so a cefazolin-allergic patient is treated as penicillin-allergic regardless of any value set. Fix that mapping first.
2. **Discontinued agents** (ticarcillin, carbenicillin, hetacillin): keep for historical orders or drop.
3. **SCDs.** The single SCD is a workaround for SPEHR's order catalog. If the catalog changes, this list drifts unless ingredient normalization is added to the matcher.

## 4. Sepsis Indicators: author new (reuse candidates partial)

**Reuse check.**
- **2.16.840.1.113762.1.4.1200.137 "Sepsis"** (Cliniwiz Steward, SNOMED, 53 codes, mirror version 20201122). Includes Sepsis 91302008, but also obstetric, neonatal and "chronic bronchial sepsis" concepts. It **lacks Septic shock 76571007** and SIRS. A partial fit.
- **2.16.840.1.113883.17.4077.3.2046 "Septic Shock"** (ACEP/AMA-PCPI, grouping, 37 mixed SNOMED/ICD-10-CM/UMLS codes): septic shock only.
- **2.16.840.1.113883.17.4077.3.2035 "Severe Sepsis"** (ACEP/AMA-PCPI, grouping, 6 organism-specific SNOMED codes): too narrow.
- **2.16.840.1.113883.3.666.5.1129 "Sepsis (Diagnosis)"** is already referenced in SPEHR's `medical_terminology` table (stored as if it were a code). Its contents could not be retrieved. **Check it in VSAC**: it may be the best reuse option.

| VSAC field | Value |
|---|---|
| Name | Sepsis Indicators |
| Code system | SNOMED CT (validated against International 20260701; confirm in VSAC against US Edition 20260901) |
| Definition type | **Intensional (recommended):** descendant-or-self of 91302008 \|Sepsis\|, which per the SNOMED hierarchy includes Septic shock 76571007 and its subtypes, plus 238149007 \|Systemic inflammatory response syndrome\| if decision 1 says yes. **Extensional fallback:** the core list below. |
| Clinical focus | Documented sepsis, severe sepsis and septic shock diagnoses that should prompt the hour-3 sepsis bundle. |
| Data element scope | Diagnosis or problem concept extracted from clinical narrative (approved NLP output) or documented as a condition. |
| Inclusion criteria | Sepsis and all its subtypes, including organism-specific sepsis and sepsis with acute organ dysfunction; septic shock and its subtypes. |
| Exclusion criteria | Isolated signs and symptoms (fever, chills, raised temperature, tachycardia); localized infections without systemic involvement; bacteremia without sepsis. |

**Extensional core (6, all `result=true`):** 91302008 Sepsis · 76571007 Septic shock · 10001005 Bacterial sepsis · 447931005 Clinical sepsis · 238150007 Sepsis syndrome · 449082003 Sepsis caused by Gram negative bacteria. The intensional definition is preferred: because SPEHR matches exact codes, any sepsis subtype not enumerated (for example a "Sepsis due to urinary tract infection" code) would silently miss. An intensional set's VSAC expansion carries the subtypes into SPEHR's code list on import.

**Deliberately excluded:**
- 386661006 Fever, 43724002 Chill and 50177009 Temperature elevated. They are present on 91, 10 and 10 SPEHR patients respectively (live DB); including them would fire a CRITICAL sepsis alert on routine fever.
- 5758002, which `cds-order-sets.ts` triggers as "Infection" but SNOMED names **Bacteremia**. That label in [cds-order-sets.ts:L101–L112](https://github.com/srikanthputta-hub/spehr/blob/478660c/src/lib/cds-order-sets.ts#L101) is wrong and should be corrected.

**Needs clinical judgment:**
1. **SIRS (238149007).** SIRS can be non-infectious, so include it or not.
2. **Obstetric and neonatal sepsis subtypes** in an adult ED/inpatient demo: keep them (they come with the intensional definition) or exclude them.
3. **Septic shock overlap.** The CDS module already handles 76571007 with a separate "Septic Shock" order set that supersedes the Sepsis Bundle, so including it here is safe for CDS. Safety Rule 4 would also fire on it, which is likely desired.

## 5. High-Acuity ED Presentations: author new (no VSAC equivalent found)

**Reuse check.** No VSAC set expresses "high-acuity ED presentation"; it is a local operational concept. The published **Ischemic Stroke** grouping (2.16.840.1.113883.3.117.1.7.1.247, TJC, 200 codes incl. 109 SNOMED) could be a component, but see decision 1.

| VSAC field | Value |
|---|---|
| Name | High-Acuity ED Presentations |
| Code system | SNOMED CT (International 20260701; confirm in VSAC against US Edition 20260901) |
| Definition type | Extensional (or intensional with descendant-or-self on each code; see decision 3) |
| Clinical focus | Immediately life-threatening emergency presentations that warrant immediate physician review (ESI level 1–2–type conditions). |
| Data element scope | Diagnosis, problem or presenting condition, from approved NLP output or an active condition. |
| Inclusion criteria | Cardiac arrest; acute coronary syndromes; acute stroke and intracranial hemorrhage; shock states including septic shock; anaphylaxis; acute respiratory failure and acute pulmonary edema; status epilepticus and coma; pulmonary embolism; aortic dissection; gastrointestinal hemorrhage; diabetic ketoacidosis. |
| Exclusion criteria | Chronic or historical forms of the same conditions; nonspecific symptoms (chest pain, dyspnea, abdominal pain); isolated vital-sign findings. |

**Codes (17, all `result=true`):**

| SNOMED | Display | | SNOMED | Display |
|---|---|---|---|---|
| 410429000 | Cardiac arrest | | 57054005 | Acute myocardial infarction |
| 394659003 | Acute coronary syndrome | | 230690007 | Cerebrovascular accident |
| 422504002 | Ischemic stroke | | 274100004 | Cerebral hemorrhage |
| 27942005 | Shock | | 76571007 | Septic shock |
| 39579001 | Anaphylaxis | | 65710008 | Acute respiratory failure |
| 19242006 | Pulmonary edema | | 230456007 | Status epilepticus |
| 371632003 | Coma | | 59282003 | Pulmonary embolism |
| 308546005 | Dissection of aorta | | 74474003 | Gastrointestinal hemorrhage |
| 420422005 | Diabetic ketoacidosis | | | |

**Validated but held out pending judgment:** stroke signs SPEHR actually records: 289195008 Slurred speech (10 patients), 95666008 Weakness of face muscles (10), 278286009 Right hemiparesis (4), and 286933003 Confusional state (10).

**Needs clinical judgment:**
1. **Ischemic stroke and CVA as chronic problem-list entries.** SPEHR has **104 patients** with an active `conditions` row of 422504002 "Ischemic stroke" (live DB), which looks like history rather than an acute presentation. With these codes in the set, the cohort strip would count all 104 as high-acuity. Either drop 422504002/230690007 and rely on the acute signs, or fix SPEHR so historical strokes are not stored as active conditions.
2. **Symptoms vs diagnoses.** Should acute stroke signs (slurred speech, facial weakness, hemiparesis) or acute confusion count? They are what the NLP pipeline actually extracts.
3. **Descendants.** An extensional list matches only these exact codes. "Acute ST segment elevation myocardial infarction", for example, would not match 57054005. Choose intensional descendant-or-self per code (larger expansion, more complete) or keep the short list.
4. **ACS overlap.** The CDS module also expects an "Acute Coronary Syndrome Presentations" set, which **does not exist in SPEHR either** (live DB), so the ACS order set is dormant too. Decide whether ACS codes live here, there, or both.

## After you publish in VSAC

1. In SPEHR's Value Set Library, import by OID. Or let the Auto Terminologist's VSAC publication poll pick it up, if the OID is recorded on the request.
2. Confirm the imported `custom_value_sets.name` matches the dependency name exactly. If not, have a steward bind `value_set_dependencies.value_set_id` (ids: Anticoagulants `c7c385cd…`, NSAIDs `935c6f74…` and `4d99ba55…`, High-Acuity `27809592…`, Sepsis Indicators `a438f2bf…`, Penicillin Class Drugs `38c9e846…`).
3. Promote the imported draft to published after clinical review. Consumers read only `published` rows.
4. Test with a seeded patient: an apixaban order plus an NSAID order (Rule 2); an approved NLP note containing 91302008 (Rule 4); and an active condition from the High-Acuity list (cohort strip).
