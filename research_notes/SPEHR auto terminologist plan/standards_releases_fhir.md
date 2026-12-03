# Clinical Terminology Standards, Release Cycles, Licensing, Maps and FHIR Terminology Services (state as of Dec 2026)

Research note: direct fetches to nlm.nih.gov and loinc.org through WebFetch were blocked by the session's network policy. Primary-source pages were read through the Exa fetch/search tool instead, so they are still primary sources. Today's date for this note is 2026-12-03.

## Q1. Release cadence, distribution format, licensing and API access per standard

### Takeaway
Each standard has its own release calendar, so an ingestion pipeline has to run on several schedules at once:
- **Monthly:** RxNorm (first Monday, plus weekly updates) and SNOMED CT International (monthly since 2022). LOINC goes monthly in 2027.
- **Twice a year:** SNOMED CT US Edition (March and September) and LOINC (February and August, until 2027).
- **Annual, effective October 1, with an April 1 mid-year update:** ICD-10-CM and ICD-10-PCS.
- **Quarterly:** HCPCS Level II (January, April, July, October).
- **CPT:** an annual code set effective January 1, plus three early releases a year for immunization and Category III codes.
- **Continuous, ad hoc:** CVX and MVX.

Licensing falls into four groups:
- **UMLS license:** SNOMED CT (US Affiliate License through NLM), RxNorm full release, and VSAC.
- **Free account login:** LOINC.
- **Paid license:** AMA CPT.
- **Public files:** CMS ICD-10, HCPCS, and CDC CVX/MVX.

### Cited Findings

**SNOMED CT US Edition and International Edition (NLM / SNOMED International)**
- The US Edition is a standalone release that combines the US Extension and International content. NLM distributes it to licensed users through UMLS Terminology Services (UTS), which requires an Affiliate License. — [NLM US Edition](https://www.nlm.nih.gov/healthit/snomedct/us_edition.html)
- NLM states: "While the SNOMED CT International Edition has moved to monthly releases, the US Edition of SNOMED CT will remain on the current bi-annual release schedule of March and September." — [NLM US Edition](https://www.nlm.nih.gov/healthit/snomedct/us_edition.html)
- The current US Edition is version 20260901, released September 1, 2026. It has 286 new active US Extension concepts and is based on the **July 2026** International Edition, not the most recent month. It ships with the SNOMED CT to ICD-10-CM reference set (>142,000 source concepts mapped), a separate Transitive Closure resources download, and a separate SNOMED CT to ICD-10-CM Mapping Resources download. Each download has its own MD5 hash. — [NLM US Edition](https://www.nlm.nih.gov/healthit/snomedct/us_edition.html)
- The March 2026 US Edition was based on the January 2026 International Edition and added 114 new US Extension concepts. — [NLM Tech Bull ma26](https://www.nlm.nih.gov/pubs/techbull/ma26/brief/ma26_Changes_in_the_March_2026_US_Ed.html) (search snippet)
- **Recent schema-impacting changes:**
  - The maximum length of FSNs and synonyms rose from 255 to 4,096 characters starting with the July 2026 International Edition. The first US Edition with descriptions longer than 255 characters will be **March 2027**. NLM warns that "no further warnings regarding this change will be issued."
  - Concept Non Current (CNC) indicators were deprecated in the January 2026 International Edition. The remaining 111 were inactivated in February 2026.
  - [NLM Tech Bull so26](https://www.nlm.nih.gov/pubs/techbull/so26/brief/so26_snomed_us.html)
- International Edition release dates show the monthly pattern: June 1, July 1, August 1, and September 1, 2026; October 2026 was published Sept 28; November 2026 was published Oct 30. Files are RF2 packages with MD5 hashes. The first descriptions longer than 255 characters appeared in the **August 2026** International release (258, 264 and 263 characters, all drug/vaccine products). — [NLM International Edition](https://www.nlm.nih.gov/healthit/snomedct/international.html)
- NLM posts an "Early Visibility Release Notice" page for planned changes to upcoming International packages. — [NLM International Edition](https://www.nlm.nih.gov/healthit/snomedct/international.html)
- **Downloads:** you must agree to the UMLS Metathesaurus License and have a UTS login. — [NLM Tech Bull so26](https://www.nlm.nih.gov/pubs/techbull/so26/brief/so26_snomed_us.html)
- **Snowstorm** (SNOMED International) is open source and:
  - can host multiple extensions alongside the International Edition
  - is fully compliant with ECL v2.0
  - keeps full history when a full RF2 package is imported
  - requires its native API, not FHIR, to create code systems and import SNOMED content
  - [IHTSDO/snowstorm GitHub](https://github.com/IHTSDO/snowstorm/); [Snowstorm FHIR docs](https://github.com/IHTSDO/snowstorm/blob/master/docs/using-the-fhir-api.md)

**LOINC (Regenstrief)**
- The current version is **2.83**, released 2026-08-19 as `Loinc_2.83.zip` (88.52 MB, with an MD5). Downloading needs a LOINC login, and use is governed by the LOINC License. The zip contains the LOINC table files plus accessory files. — [LOINC Downloads](https://loinc.org/downloads/)
- **Cadence change:** "Regenstrief Institute updates LOINC every six months, in February and August. **This cadence will be changing to monthly in 2027.**" A Download API exists "for automated processing of new LOINC files." — [LOINC Downloads](https://loinc.org/downloads/). The "How to access LOINC" page still says "twice each year." — [loinc.org/get](https://loinc.org/get)
- **Release-date conflict:** the downloads page dates 2.83 to 2026-08-19, while the LOINC Ontology announcement says LOINC 2.83 was "released August 24, 2026." — [LOINC Ontology 2.83 news](https://loinc.org/news/announcing-the-release-of-loinc-ontology-version-2-83)
- **LOINC Terminology Service (FHIR R4):**
  - Base URL `https://fhir.loinc.org`; serves LOINC 2.83 and earlier versions back to 2.69 on explicit request.
  - Requires a LOINC username and password (Basic Auth).
  - Labeled **BETA** and "not recommend[ed]… in a production setting."
  - Resources: CodeSystem; ValueSet (answer lists, LOINC Groups); ConceptMap (LOINC Part to SNOMED CT, LOINC to RadLex); Questionnaire.
  - Operations: $lookup, $expand, $validate-code, $translate.
  - The versioning parameter is `version`, except ValueSet, which uses `valueSetVersion`. Before the 2026-08-27 update, ConceptMap and ValueSet versions were carried as a URI suffix.
  - [LOINC FHIR TS](https://loinc.org/kb/api/fhir)

**RxNorm (NLM) and NDC linkage**
- **Full monthly release:** `RxNorm_full_MMDDYYYY.zip` (current: November 2, 2026), plus weekly updates. Release dates fall on the first Monday of the month (e.g., 01/05/2026, 02/02/2026, 03/02/2026, 04/06/2026, 05/04/2026, 06/01/2026, 07/06/2026, 08/03/2026, 09/08/2026, 10/05/2026, 11/02/2026). — [NLM RxNorm Files](https://www.nlm.nih.gov/research/umls/rxnorm/docs/rxnormfiles.html)
- **Format:** pipe-delimited Rich Release Format (`.RRF`) in UTF-8. MetamorphoSys is not needed, and Oracle/MySQL load scripts are provided. — [NLM RxNorm Files](https://www.nlm.nih.gov/research/umls/rxnorm/docs/rxnormfiles.html)
- **Licensing:**
  - The full release requires the UMLS license and the RxNorm Terms of Service.
  - The "Current Prescribable Content" subset (`RxNorm_full_prescribe_*.zip`) needs **no license**.
  - [NLM RxNorm Files](https://www.nlm.nih.gov/research/umls/rxnorm/docs/rxnormfiles.html)
- **Automated download:** use the stable "current" URLs `https://download.nlm.nih.gov/umls/kss/rxnorm/RxNorm_full_current.zip` and `.../RxNorm_weekly_current.zip`, with steps at documentation.uts.nlm.nih.gov/automating-downloads.html. — [NLM RxNorm Files](https://www.nlm.nih.gov/research/umls/rxnorm/docs/rxnormfiles.html)
- **RxNav APIs** (`rxnav.nlm.nih.gov/REST/...`) are updated after each full monthly release, and clients may cache results. — [RxNav APIs](https://lhncbc.nlm.nih.gov/RxNav/APIs/index.html)
- **getNDCStatus** (`/REST/ndcstatus.json?ndc=&start=&end=&history=&altpkg=`):
  - Accepts the CMS 11-digit NDC or the 5-3-2, 5-4-1 and 4-4-2 formats.
  - Returns a status of ACTIVE, OBSOLETE, ALIEN (only in a non-RxNorm source such as FDA, LEGACY or MEDICARE) or UNKNOWN.
  - Returns `ndcHistory` records (originalRxcui, activeRxcui, startDate/endDate as YYYYMM).
  - `altpkg=1` falls back to an alternate packaging.
  - [getNDCStatus](https://lhncbc.nlm.nih.gov/RxNav/APIs/api-RxNorm.getNDCStatus.html)
- **getNDCProperties:**
  - Properties come from DailyMed SPL (SAB=MTHSPL in RXNSAT) and from the FDA NDC Directory / legacy FDA records.
  - Accepts an NDC (2-segment, 3-segment or 11-digit), an RxCUI, or an SPL Set ID.
  - Returns active NDCs only by default.
  - [getNDCProperties](https://lhncbc.nlm.nih.gov/RxNav/APIs/api-RxNorm.getNDCProperties.html)
- **US Core / USCDI:** RxNorm is the extensible binding for medications. "USCDI recommends the National Drug Codes (NDC) as an optional terminology… supplied as an additional coding element," and systems that rely on NDC can use NLM's NDC-to-RxNorm mappings. — [US Core 8.0.1 MedicationRequest](http://hl7.org/fhir/us/core/STU8.0.1/StructureDefinition-us-core-medicationrequest.html)

**UMLS / UTS API**
- The UMLS REST API (`https://uts-ws.nlm.nih.gov/rest/...`) authenticates with an `apiKey` query parameter taken from the UTS profile. Ticket-granting-ticket authentication was deprecated, with support ending May 2023. A key-validation endpoint lets third-party apps confirm that a user is a UMLS licensee. — [UTS Authentication](https://documentation.uts.nlm.nih.gov/rest/authentication.html); [NLM Tech Bull 2022AA](https://www.nlm.nih.gov/pubs/techbull/mj22/mj22_umls_2022aa_release.html)
- UMLS releases are named "AA" (e.g., 2022AA, available May 2, 2022). The Metathesaurus held about 4.55M concepts from 222 sources in 2022AA. — [NLM Tech Bull 2022AA](https://www.nlm.nih.gov/pubs/techbull/mj22/mj22_umls_2022aa_release.html)

**ICD-10-CM / ICD-10-PCS (CDC NCHS / CMS)**
- **FY 2027 files:**
  - Apply to discharges and encounters from Oct 1, 2026 to Mar 31, 2027.
  - ICD-10-CM: POA Exempt Codes, Conversion Table, Code Descriptions in Tabular Order, Addendum, Code Tables/Tabular/Index, and Coding Guidelines.
  - ICD-10-PCS: Order File (long and abbreviated titles), Version Update Summary, Codes File, Conversion Table, Code Tables and Index, Addendum, and Guidelines.
  - [CMS ICD-10](https://www.cms.gov/medicare/coding-billing/icd-10-codes)
- **April 1 mid-year updates are now routine:**
  - CMS announced 93 new ICD-10-PCS codes and CDC announced 2 new ICD-10-CM codes effective April 1, 2027, for Apr 1 to Sep 30, 2027.
  - There was also an April 1, 2026 set for both.
  - The pattern is a split fiscal year: Oct 1 to Mar 31, then Apr 1 to Sep 30.
  - [CMS ICD-10](https://www.cms.gov/medicare/coding-billing/icd-10-codes)
- ICD-10 applies to all HIPAA covered entities, not just Medicare and Medicaid. — [CMS ICD-10](https://www.cms.gov/medicare/coding-billing/icd-10-codes)

**HCPCS Level II (CMS)**
- Quarterly Alpha-Numeric HCPCS files (ZIP) are published as public use files, effective January, April, July and October. The January 2027 file was updated 11/24/2026, October 2026 on 09/23/2026, July 2026 on 06/17/2026, and April 2026 on 03/18/2026. CMS no longer publishes the Table of Drugs or the HCPCS Index. — [CMS HCPCS Quarterly Update](https://www.cms.gov/medicare/coding-billing/healthcare-common-procedure-system/quarterly-update)
- Files are often re-posted after first publication (e.g., the January 2026 file was "Updated 01/12/2026"), so pipelines should watch for re-issued files, not just new quarters. — [CMS HCPCS Quarterly Update](https://www.cms.gov/medicare/coding-billing/healthcare-common-procedure-system/quarterly-update)

**CPT (AMA)**
- Most Category I changes go into the annual code set and take effect Jan 1. Category I immunization, Category III, PLA and MAAA codes follow separate schedules. The CPT Editorial Panel meets three times a year (Feb, May, Sept), and decisions are published about 15 days after each meeting. Each update has a release date and an effective date, with an implementation period between them. — [AMA CPT Editorial Panel process](https://www.ama-assn.org/about/cpt-editorial-panel/cpt-editorial-panel-process)
- **Category I immunization early release** (three a year since 2025). Example cycle:

  | Panel meeting | Released | Effective |
  |---|---|---|
  | Feb 2026 | Apr 1, 2026 | Jul 1, 2026 |
  | May 2026 | Jul 1, 2026 | Oct 1, 2026 |
  | Sep 2026 | Oct 1, 2026 | Jan 1, 2027 |

  [AMA Cat I immunization early release PDF](https://www.ama-assn.org/system/files/category-1-early-release.pdf); [AMA transparency page](https://www.ama-assn.org/about/cpt-editorial-panel/transparency-and-feedback-channels-cpt-editorial-panel-process)
- **Category III changed in July 2026:** releases went from twice to three times a year, and the lag to the effective date dropped from 6 months to 3. Schedule for the 2029 cycle:

  | Panel meeting | Released | Effective |
  |---|---|---|
  | Feb 2027 | Apr 1, 2027 | Jul 1, 2027 |
  | May 2027 | Jul 1, 2027 | Oct 1, 2027 |
  | Sep 2027 | Oct 1, 2027 | Jan 1, 2028 |

  Deleted Category III codes are always effective Jan 1. — [AMA Cat III early release PDF](https://www.ama-assn.org/system/files/category-3-early-release.pdf); [AMA transparency page](https://www.ama-assn.org/about/cpt-editorial-panel/transparency-and-feedback-channels-cpt-editorial-panel-process)
- Immunization long descriptors are kept in a running PDF (e.g., 90616 and 90639 mRNA influenza codes released Apr 1, 2026, effective Jul 1, 2026). FDA approval status flags change separately from code release. — [AMA vaccine long descriptors](https://www.ama-assn.org/system/files/vaccine-long-descriptors.pdf)

**CVX / MVX (CDC NCIRD)**
- CDC NCIRD maintains CVX (vaccine administered). The code table includes active and inactive vaccines so historical records can still be sent.
- Pairing CVX with MVX (manufacturer) identifies the trade-name vaccine. The codes are for HL7 v2.3.1/2.5.1 immunization messages.
- Statuses are Active, Inactive, Pending, Non-US, and Never Active. Each row carries a "Last Updated" date, and an archive page holds the CVX version used for certification.
- [CDC CVX](https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=cvx)
- **Certification baseline:** "HL7 Standard Code Set CVX—Vaccines Administered, dated through June 15, 2022" and the "NDC—Vaccine NDC Linker, dated July 19, 2022." — [45 CFR 170.207(e)](https://www.ecfr.gov/current/title-45/section-170.207)

**UCUM**
- ONC adopts "The Unified Code for Units of Measure, Version 2.1, November 21, 2017" (§170.207(m)(2)). — [45 CFR 170.207](https://www.ecfr.gov/current/title-45/section-170.207)
- US Core uses `http://unitsofmeasure.org` with value sets ucum-common, ucum-vitals-common, ucum-bodyweight and others. — [US Core 9.0.0 Terminology](https://hl7.org/FHIR/us/core/terminology.html)

**NUCC Health Care Provider Taxonomy**
- The code is a 10-character alphanumeric value in three levels: Provider Grouping, Classification, and Area of Specialization. NUCC has maintained it since 2001, and it is used in X12N HIPAA transactions and NPI enumeration. — [NUCC Provider Taxonomy](https://www.nucc.org/index.php/code-sets-mainmenu-41/provider-taxonomy-mainmenu-40)
- It is distributed as PDF and CSV, with "New Codes" and "Modifications" lists published per update. **Vendors that put it into commercial products must complete a license request form.** — [NUCC Provider Taxonomy](https://www.nucc.org/index.php/code-sets-mainmenu-41/provider-taxonomy-mainmenu-40)
- ONC references the "Medicare Provider and Supplier Taxonomy Crosswalk, 2021" (§170.207(r)(2)). — [45 CFR 170.207](https://www.ecfr.gov/current/title-45/section-170.207)

### Inferences
- A release-ingestion scheduler needs about six distinct triggers:
  - monthly (RxNorm first Monday; SNOMED International about the 1st; LOINC monthly from 2027)
  - twice a year (SNOMED US: Mar and Sep)
  - Oct 1 and Apr 1 (ICD-10-CM/PCS)
  - quarterly (HCPCS)
  - three times a year (CPT immunization and Category III, plus the annual Jan 1 CPT set)
  - continuous polling (CVX/MVX "Last Updated" dates)
- Release date and effective date have to be stored separately. CPT, ICD-10 and HCPCS all publish codes ahead of the date they become valid.
- The US Edition lags the International Edition by about 2 months (Sept US is based on July International). An organization that loads International monthly alongside US will see concepts in International that are not yet in US. Pick one edition for the US production branch.
- DB column widths for SNOMED descriptions must be at least 4,096 characters before the March 2027 US Edition.
- Checksums (MD5) are published for SNOMED, LOINC and RxNorm. Ingestion should verify them.
- LOINC moving to monthly in 2027 changes value-set refresh frequency and LOINC Ontology alignment. Plan for that now.

### Gaps
- I could not get the exact AMA CPT annual data-file release date (historically about Sept 1 for the next Jan 1), the CPT license terms and fees, or AMA CPT API/developer program details, because the AMA release-schedule page returned not-found. I found no source for the CPT Category I PLA and MAAA quarterly schedule.
- UMLS "AB" (November) timing was not confirmed in a 2026 source. Only the "AA = May" pattern was confirmed (2022AA, May 2, 2022).
- I did not confirm the NUCC taxonomy cadence (historically effective Jan 1 and Jul 1) or the UCUM release history and license, beyond ONC's version citation.
- I did not fetch MVX table details or CDC's CVX-to-CPT and CVX-to-NDC crosswalk files.
- I did not confirm the specific LOINC license clauses, such as the attribution and "no modification of LOINC codes" requirements.
- I did not confirm the NLM FHIR terminology service for UMLS (besides VSAC FHIR) or whether RxNav exposes a FHIR endpoint.

## Q2. Official maps and crosswalks, and how rule-based/conditional maps are applied

### Takeaway
The main official maps are:
- **SNOMED CT to ICD-10-CM** (NLM): an extended map refset with map groups, priorities, rules (`TRUE`, `OTHERWISE TRUE`, `IFA <concept>`, age and gender) and advice, released with each US Edition.
- **RxNorm and NDC**: NDCs held in RXNSAT and exposed by RxNav, with full history.
- **LOINC and SNOMED**: the **LOINC Ontology**, a SNOMED RF2 extension released twice a year.
- **ICD-9 and ICD-10 GEMs**: frozen since FY2018 and no longer maintained by CMS.

Use the CMS ICD-10 Conversion Tables for year-to-year ICD-10 code changes.

### Cited Findings

**SNOMED CT to ICD-10-CM (NLM)**
- **Purpose:** semi-automated generation of ICD-10-CM codes from SNOMED-encoded data for reimbursement and statistics. Two use cases:
  - real-time, in the problem-list application, using patient context (age, gender) and co-morbidities
  - retrospective coding by coding professionals, with textual advice shown where rule processing is unavailable
  - [NLM SNOMED CT to ICD-10-CM Map](https://www.nlm.nih.gov/research/umls/mapping_projects/snomedct_to_icd10cm.html)
- **Rule-based structure:** "each possible target code is represented as a 'map rule'… Related map rules are grouped into a 'map group'. Map rules within a map group are evaluated in a prescribed order at run-time… Each map group will resolve to at most one ICD-10-CM code." A concept that needs several ICD-10-CM codes gets several map groups. — [NLM map page](https://www.nlm.nih.gov/research/umls/mapping_projects/snomedct_to_icd10cm.html)
- **Scope:** all active pre-coordinated concepts in Clinical findings, Events, and Situations with explicit context. — [NLM map page](https://www.nlm.nih.gov/research/umls/mapping_projects/snomedct_to_icd10cm.html)
- **Methodology:** dual independent mapping by trained specialists, with discordant maps resolved by a third expert. — [NLM map page](https://www.nlm.nih.gov/research/umls/mapping_projects/snomedct_to_icd10cm.html)
- **Release:** updated with each US Edition (March and September), including the annual ICD-10-CM update. — [NLM map page](https://www.nlm.nih.gov/research/umls/mapping_projects/snomedct_to_icd10cm.html)
- **Files:**
  - Refset 6011000124106 |ICD-10-CM complex map reference set|
  - `der2_iisssccRefset_ExtendedMap{Full|Snapshot}_US1000124_YYYYMMDD.txt` under `Refset/Map`
  - human-readable version: `tls_Icd10cmHumanReadableMap_US1000124_YYYYMMDD.tsv`
  - [NLM map page](https://www.nlm.nih.gov/research/umls/mapping_projects/snomedct_to_icd10cm.html)
- **License:** users must be licensed for both SNOMED CT and ICD-10-CM. — [NLM map page](https://www.nlm.nih.gov/research/umls/mapping_projects/snomedct_to_icd10cm.html)
- **I-MAGIC** (Interactive Map-Assisted Generation of ICD Codes) is NLM's reference algorithm, with a demo and implementation guide. — [NLM map page](https://www.nlm.nih.gov/research/umls/mapping_projects/snomedct_to_icd10cm.html)
- **Map member fields** (from SNOMED International's ICD-10 map spec, which the NLM map follows):
  - **mapGroup:** each group yields one target.
  - **mapPriority:** "Only the first Map member meeting the run-time criteria is taken."
  - **mapCategoryId:** e.g., 447637006 |properly classified|, 447638001 |cannot be classified with available data|.
  - **mapRule** and **mapAdvice:** advice is pipe-separated human-readable text.
  - **mapTarget**
  - [SNOMED ICD-10 Map Data Sets](https://docs.snomed.org/snomed-ct-specifications/snomed-ct-to-icd-10-map-specification/map-structure/4-map-data-sets)
- **mapRule forms:**
  - `IFA <SCTID |FSN|> [op value]` evaluates the existence of a finding (including descendants) or an observable/value in the patient record. Age rules use `>=` for lower bounds and `<` for upper bounds.
  - `TRUE` always applies.
  - `OTHERWISE TRUE` is the default in the last priority row.
  - The ABNF grammar is in Appendix A.
  - [SNOMED Map Data Sets](https://docs.snomed.org/snomed-ct-specifications/snomed-ct-to-icd-10-map-specification/map-structure/4-map-data-sets); [Appendix A mapRule grammar](https://docs.snomed.org/snomed-ct-specifications/snomed-ct-to-icd-10-map-specification/appendices/appendix-a-maprule-grammar-and-formatting)
- **Gender and age context examples:**
  - 8619003 |Infertile| maps with `IFA 248152002 |Female|` → N97.9 and `IFA 248153007 |Male|` → N46. A default member marks the concept non-classifiable without gender.
  - Bronchitis maps to J20.9 under age 15, else J40.
  - [SNOMED Mapping Context](https://docs.snomed.org/snomed-ct-specifications/snomed-ct-to-icd-10-map-specification/mapping-heuristics/6.3-mapping-context-gender)

**RxNorm and NDC**
- NDC history tracks which RxCUI an NDC pointed to in each release (start and end as YYYYMM). activeRxcui may differ from originalRxcui when the concept was remapped. — [getNDCStatus](https://lhncbc.nlm.nih.gov/RxNav/APIs/api-RxNorm.getNDCStatus.html)
- NDC sources include RxNorm-asserted NDCs and those from DailyMed SPL (MTHSPL), FDA and others. The `rxnormNdc` flag shows whether the NDC is in the RxNorm NDC set. — [getNDCStatus](https://lhncbc.nlm.nih.gov/RxNav/APIs/api-RxNorm.getNDCStatus.html); [getNDCProperties](https://lhncbc.nlm.nih.gov/RxNav/APIs/api-RxNorm.getNDCProperties.html)

**LOINC and SNOMED CT: the LOINC Ontology**
- Regenstrief and SNOMED International signed a cooperative agreement in Oct 2022 and renewed it in 2025. The LOINC Ontology is a SNOMED CT extension that "creates SNOMED CT and LOINC codes for all concepts that are shared between the terminologies." Regenstrief owns and manages it. — [LOINC KB Ontology intro](https://loinc.org/kb/ontology/introduction); [SNOMED Mar 2025 news](https://www.snomed.org/news/snomed-international-and-loinc%C2%AE-announce-renewed-collaboration-agreement-and-upcoming-production-release-of-the-loinc-ontology)
- The first production release was end of March 2025 (more than 35,000 concepts, quantitative lab tests). — [SNOMED Mar 2025 news](https://www.snomed.org/news/snomed-international-and-loinc%C2%AE-announce-renewed-collaboration-agreement-and-upcoming-production-release-of-the-loinc-ontology)
- **LOINC Ontology v2.83** (announced Oct 22, 2026):
  - aligned with the July 1, 2026 International Edition and LOINC 2.83
  - released in module `11010000107 |LOINC Extension module|` in standard RF2
  - more than 46,000 concepts
  - covers 99 of the top 100 and 1,759 of the top 2,000 lab concepts
  - project home moved from loincsnomed.org to loinc.org/ontology
  - [LOINC Ontology 2.83 news](https://loinc.org/news/announcing-the-release-of-loinc-ontology-version-2-83)
- **Cadence and deployment:**
  - Planned twice a year, in March and September, after the preceding month's LOINC release.
  - Deployment needs the national release, its dependent International Edition, and the LOINC Extension package whose International dependency aligns.
  - Mismatched dependencies can leave references to inactive concepts, which you resolve through SNOMED history.
  - [SNOMED LOINC IG §6.3](https://docs.snomed.org/implementation-guides/loinc-implementation-guide/technical-application/6.3-deploying-the-loinc-ontology)
- The LOINC FHIR server exposes ConceptMaps for LOINC Part to SNOMED CT. — [LOINC FHIR TS](https://loinc.org/kb/api/fhir)

**ICD-9-CM and ICD-10 GEMs**
- GEMs are bidirectional: forward (ICD-9 → ICD-10) and backward (ICD-10 → ICD-9). Each row is source code, target code, and a 5-digit flag string. — [CMS GEM Overview](https://www.cms.gov/Medicare/Coding/ICD10/downloads/ICD-10_Implementation_and_GEM_Overview_Presentation.pdf)
- **Flag positions:**
  1. Approximate (1) or Identical (0)
  2. No Map (target `NODX`/`NOPCS`)
  3. Combination: maps to more than one code
  4. Scenario number
  5. Choice list

  Example: `T1500xA 9300 10111` + `T1500xA E914 10112` means both codes are needed (combination, scenario 1, choice lists 1 and 2). — [CMS GEM Overview](https://www.cms.gov/Medicare/Coding/ICD10/downloads/ICD-10_Implementation_and_GEM_Overview_Presentation.pdf)
- **Status:** the 2018 GEMs were the last. "There is no FY 2019 [or FY 2020] GEMs file," and CMS transmittals state "GEMs mapping is no longer provided by CMS as of October 1, 2019." — [CMS GEM archive](https://www.cms.gov/medicare/coding-billing/icd-10-codes/icd-10-cm-icd-10-pcs-gem-archive); [CMS Transmittal 11342](https://www.cms.gov/files/document/r11342otn.pdf)
- **Year to year:** each ICD-10-CM and ICD-10-PCS release includes a **Conversion Table** that tracks code changes between versions, and the April releases have one too. — [CMS ICD-10](https://www.cms.gov/medicare/coding-billing/icd-10-codes)

### Inferences
- A map engine for the SNOMED to ICD-10-CM extended map should do the following:
  - group rows by (referencedComponentId, mapGroup)
  - sort by mapPriority
  - evaluate mapRule against the patient context (finding-existence via subsumption, age, gender)
  - take the first true row per group
  - drop groups whose chosen target is null or category 447638001, or send them for human review with mapAdvice
- Advice strings such as "POSSIBLE REQUIREMENT FOR AN EXTERNAL CAUSE CODE" or "THIS CODE MAY BE USED…" belong in coder-facing UI, not in automated output. This is inferred from the advice field's definition; I did not see an exhaustive advice list.
- The SNOMED map is only as current as the US Edition (twice a year). ICD-10-CM changes on April 1 may not be reflected until the next US Edition. Validate map targets against the active ICD-10-CM code file for the encounter date.
- Treat GEMs as frozen legacy artifacts, for historical ICD-9 data only.

### Gaps
- I did not retrieve the full list of mapAdvice phrases in the NLM ICD-10-CM map technical guide (PDF), or the specific age-rule SCTIDs (e.g., 445518008 |Age at onset|, 424144002 |Current chronological age|); these are not verified here.
- I did not confirm any official CVX-to-SNOMED or CVX-to-RxNorm crosswalk.
- I did not confirm any CMS-published HCPCS-to-CPT or CPT-to-SNOMED map; I am not aware of an official one.

## Q3. VSAC value sets and eCQM annual updates

### Takeaway
CMS publishes eCQM specifications **every May** for the next calendar year's reporting (May 8, 2025 for CY2026; May 14, 2026 for CY2027). VSAC publishes the matching value set package under a fixed **program expansion profile** named "eCQM Update YYYY-MM-DD", together with a Binding Parameter Specification, a retired/legacy codes list, a code system version list and direct reference codes. Value sets are identified by OID. VSAC separates the **definition version**, which the steward publishes, from the **expansion version**, which has three kinds: Latest, steward, and program release.

### Cited Findings
- **Published packages:**
  - CY2026: May 8, 2025, expansion version "eCQM Update 2025-05-08". — [eCQI news May 2025](https://ecqi.healthit.gov/updated-ecqm-specifications-and-implementation-resources-2026-reporting/performance-period)
  - Next package: May 14, 2026, expansion version "eCQM Update 2026-05-14".
  - Each package has downloads for Hospital Inpatient, Hospital Outpatient and Eligible Clinicians, in Excel and SVS XML/text, plus the Binding Parameter Specification, Retired/Legacy Codes, Code System Versions, and Direct Reference Codes.
  - [VSAC](https://vsac.nlm.nih.gov/)
- **Three VSAC expansion types:**
  - **Latest:** uses the "Most Recent Code Systems in VSAC" profile, drops retired codes, and is regenerated whenever any code system updates ("Persistence is not guaranteed").
  - **Steward expansion:** pinned to a version, persistent (e.g., 20230615).
  - **Program Release expansion:** the sponsor, such as CMS or HL7 C-CDA, picks code system versions; persistent (e.g., "eCQM Update 2023-05-04").
  - [VSAC expansions](https://vsac.nlm.nih.gov/valueset/expansions)
- **Value set definition (VSD):** the author builds a VSD with metadata and a Content Logical Definition (CLD). The **steward reviews, approves and publishes**, and VSAC assigns the definition version. An expansion profile is a program's rule set: allowable code system versions, plus whether inactive concepts in the CLD are included. — [eCQI Value Set Development](https://ecqi.healthit.gov/value-set-information/value-set-development)
- **Historical codes:** value sets with look-back periods may need retired codes. Authors must put them in the CLD and confirm that the expansion profile's "Legacy/Retired Codes" rule applies "the most recent code system version that includes the code in an active status." — [eCQI Value Set Development](https://ecqi.healthit.gov/value-set-information/value-set-development)
- **Binding Parameter Specification:** documents, per measure and QDM datatype, the code system version, value set definition version and expansion profile used. CMS "decides in advance which code system versions they will use." VSAC access requires a free UMLS license. — [CMS 2026 eCQM Logic & Guidance](https://ecqi.healthit.gov/sites/default/files/2026-eCQM-Logic-and-Guidance.pdf); [VSAC](https://vsac.nlm.nih.gov/)
- eCQMs are not eligible for reporting until finalized through rulemaking for each program. — [eCQI news May 2025](https://ecqi.healthit.gov/updated-ecqm-specifications-and-implementation-resources-2026-reporting/performance-period)
- VSAC is also the official source for CMS **dQM** (digital quality measure) value sets and for C-CDA value sets. — [eCQI VSAC tool](https://ecqi.healthit.gov/tool/value-set-authority-center-vsac); [VSAC](https://vsac.nlm.nih.gov/)
- **VSAC FHIR Terminology Service:**
  - Base URL `https://cts.nlm.nih.gov/fhir/` (FHIR 4.0.1; UAT at uat-cts); Basic Auth with the UMLS API key.
  - Value sets are addressed by OID (names are not unique).
  - Supports read, $expand (with filter), $validate-code, CodeSystem $lookup (with version or date), and $subsumes.
  - CodeSystem resources list all codes only if there are fewer than 1,200.
  - [VSAC FHIR API](https://www.nlm.nih.gov/vsac/support/usingvsac/vsacfhirapi.html)
- VSAC offers a Value Set Comparison Tool to diff against past annual update releases. — [eCQI news May 2025](https://ecqi.healthit.gov/updated-ecqm-specifications-and-implementation-resources-2026-reporting/performance-period)

### Inferences
- For eCQM work, pin expansions to the program-release expansion profile. Using "Latest" makes measure results change mid-year as code systems update.
- Ingest the "Code System Versions" file to decide which terminology versions must stay loaded side by side. Older code system versions must remain queryable.
- Rows in the Retired/Legacy codes list are a natural input for drift reports: codes valid for measures but inactive in current terminology.

### Gaps
- I did not confirm whether CMS publishes an eCQM addendum or mid-cycle value set updates each year.
- I did not confirm the exact OID root conventions (e.g., 2.16.840.1.113762.1.4.* for VSAC-authored sets, 2.16.840.1.113883.3.464.* for NCQA) from a source in this session. They are visible in the VSAC FHIR examples and US Core tables but not documented as conventions.
- I did not check the eCQM shift to FHIR/dQM (QI-Core-based) timelines.

## Q4. FHIR R4 terminology module, bindings, US Core, and open-source server support

### Takeaway
FHIR R4 has three terminology resources: CodeSystem defines codes, ValueSet selects codes, and ConceptMap maps codes. Large external terminologies such as SNOMED, LOINC and RxNorm are "externally known" to servers rather than distributed as CodeSystem resources. Clients call the operations $expand, $validate-code, $lookup, $subsumes, $translate and $closure.

US Core uses required and extensible bindings and draws its value sets mostly from VSAC. Server support differs:
- **Ontoserver:** fullest support (ECL, supplements, $closure, syndication).
- **Snowstorm:** best for SNOMED (ECL, implicit maps including the extended ICD-10 map), but can't take POSTed ConceptMaps or CodeSystems.
- **HAPI FHIR:** general purpose, with no SNOMED ECL and no intensional ValueSet expansion as of the 2025 tests.

### Cited Findings
- **Terminology service model:** "A FHIR terminology service is simply a set of functions built on the definitions provided by a collection of CodeSystem, ValueSet and ConceptMap resources, with additional inherently known terminologies." A conformant server declares `instantiates: http://hl7.org/fhir/CapabilityStatement/terminology-server`. — [FHIR R4 Terminology Service](https://hl7.org/fhir/R4/terminology-service.html)
- Large code systems are "not appropriate" to distribute via CodeSystem. Servers advertise supported external systems with the `capabilitystatement-supported-system` extension. The special value set `http://hl7.org/fhir/ValueSet/@all` means all value sets on the server. — [FHIR R4 Terminology Service](https://hl7.org/fhir/R4/terminology-service.html)
- The R4 terminology service page has maturity level 4 (Trial Use). The "Using Codes" page is Normative. Codes are system + version + code + display. System URIs are case sensitive. — [FHIR R4 Terminology Service](https://hl7.org/fhir/R4/terminology-service.html); [FHIR R4 Terminologies](https://hl7.org/fhir/R4/terminologies.html)
- **US Core binding semantics:**
  - **Required:** one code from the value set SHALL be used. For CodeableConcept this applies to at least one coding, and text-only is not valid.
  - **Extensible:** a code from the value set SHALL be used when an appropriate concept exists; otherwise alternate codes MAY be used. Text-only SHOULD NOT be used.
  - US Core conformance statements CONF-0018 to 0027 formalize this.
  - [US Core General Requirements](https://build.fhir.org/ig/HL7/US-Core/general-requirements.html); [US Core Requirements Tables](https://hl7.org/fhir/us/core/requirements.html)
- **US Core terminology policy:**
  - Each US Core version publishes an Expansion Parameters snapshot of terminology versions, "However, US Core does not require a specific version of terminology to be used," and implementers "SHOULD use the published versions or later versions."
  - Value sets come from VSAC, FHIR core, US Core, PHIN VADS and THO.
  - US Core links VSAC value sets to the VSAC FHIR Terminology Service.
  - [US Core 9.0.0 Terminology](https://hl7.org/FHIR/us/core/terminology.html)
- **Example US Core bindings (8.0.1 MedicationRequest):**

  | Element | Strength | Value set |
  |---|---|---|
  | medication[x] | extensible | VSAC "Medication Clinical Drug" (RxNorm), pinned 20240606 |
  | reasonCode | extensible | US Core Condition Codes |
  | route | extensible | VSAC |
  | dose[x] | preferred | Common UCUM units |
  | category:us-core | required | |

  CONF-0247: "unless RxNorm does not cover the concept, the RxNorm code SHALL be used." — [US Core 8.0.1 MedicationRequest](http://hl7.org/fhir/us/core/STU8.0.1/StructureDefinition-us-core-medicationrequest.html); [US Core Requirements](https://hl7.org/fhir/us/core/requirements.html)
- **US Core versions:** 9.0.0 is current, and a 10.0.0 ballot exists. The CVX value set (Immunization) comes from VSAC OID 2.16.840.1.113762.1.4.1010.6. — [US Core 9.0.0 Terminology](https://hl7.org/FHIR/us/core/terminology.html); [US Core 10.0.0-ballot](https://build.fhir.org/ig/HL7/US-Core/general-requirements.html)
- **Snowstorm FHIR:**
  - R4 terminology module built on HAPI-FHIR, persisted in Elasticsearch.
  - Supports CodeSystem $lookup, $validate-code and $subsumes; ValueSet CRUD, $expand and $validate-code; ConceptMap $translate.
  - SNOMED implicit value sets and maps, and `metadata?mode=terminology`.
  - FHIR packages can load CodeSystem and ValueSet, but "import of ConceptMaps is not yet implemented."
  - [Snowstorm FHIR docs](https://github.com/IHTSDO/snowstorm/blob/master/docs/using-the-fhir-api.md)
- **Server comparison (Dec 2025, HL7 Australia):**
  - **Ontoserver** (CSIRO): R4/R5, ECL 2.2, operations $lookup, $validate-code, $expand, $translate, $find-matches, $subsumes, $diff, $validate and more; syndication.
  - **Snowstorm:** R4, ECL 2.0, Apache 2.0 license.
  - **HAPI:** any terminology can be loaded, but terminology is "best-effort" with no syndication.
  - $closure is only testable on servers that allow POST.
  - [HL7 AU Terminology Server Comparison](https://confluence.hl7.org/spaces/HAFWG/pages/220695015/Terminology+Server+Comparison)
- **Independent test (Apr 2025: HAPI 7.6.0, Snowstorm 10.7.0, Ontoserver 6.22.5):**
  - **HAPI:** no SNOMED ECL $expand, no intensional ValueSet expansion, no SNOMED implicit ConceptMap $translate.
  - **Snowstorm:** best $translate for SNOMED (simple maps, association refsets, and extended maps such as SNOMED to ICD-10), but no POST of CodeSystem or ConceptMap, so no custom-terminology $translate or supplements.
  - **Ontoserver:** the only one supporting CodeSystem supplements, LOINC Part value sets and $find-matches.
  - [Rath Panyowat blog](https://en.rath.asia/blog/2025/04/27/comparing-3-fhir-terminology-services/) (secondary but hands-on)
- **SNOMED implicit URL conventions:**
  - ECL value sets: `http://snomed.info/sct?fhir_vs=ecl/<expr>`
  - implicit ConceptMaps: e.g., `http://snomed.info/sct?fhir_cm=447562003` for the ICD-10 map
  - [HL7 AU comparison](https://confluence.hl7.org/spaces/HAFWG/pages/220695015/Terminology+Server+Comparison)
- SNOMED on FHIR's priority list puts $expand (implicit ECL value sets) first, then $lookup, $validate-code, $subsumes, $closure, $translate and $find-matches. — [SNOMED on FHIR](https://snomed.atlassian.net/wiki/spaces/FHIR/pages/133153136/Implementing+Terminology+Services+with+SNOMED+CT)

### Inferences
- A practical architecture:
  - Snowstorm (or Ontoserver) for SNOMED and its implicit maps.
  - HAPI or Ontoserver for LOINC, RxNorm, ICD-10, CPT, HCPCS and local CodeSystems and ConceptMaps.
  - VSAC FHIR as the authority to sync value sets from.
  - All behind a single facade that implements $validate-code and $translate.
- Validation should use the binding strength from the profile: required means reject, extensible means warn when a non-value-set code is used for a concept that exists in the value set, preferred and example mean informational.
- Because US Core does not pin terminology versions, validators should accept "published or later." A drift check should still flag codes that are inactive in the current version.

### Gaps
- I did not fetch the R4 operation definitions in detail: $expand parameters (`activeOnly`, `includeDesignations`, `system-version`, `force-system-version`), $validate-code outputs, or the $closure algorithm. Use https://hl7.org/fhir/R4/valueset-operation-expand.html and related pages.
- I did not fetch HAPI FHIR terminology loading docs (`hapi-fhir-cli upload-terminology` for SNOMED, LOINC, ICD-10-CM and custom; deferred storage; ValueSet pre-expansion).
- tx.fhir.org (HL7's reference server, used by the IG Publisher) and the FHIR Terminology Ecosystem IG were not researched.
- I did not confirm the exact US Core Condition required and extensible bindings, the Observation LOINC binding strengths, or the Quantity UCUM requirement in this session.

## Q5. Detecting and handling retirements, inactivations and history; terminology drift

### Takeaway
Each standard signals change differently:
- **SNOMED:** `active` flags plus inactivation reasons, and historical association refsets (REPLACED BY, SAME AS, POSSIBLY EQUIVALENT TO, POSSIBLY REPLACED BY, PARTIALLY EQUIVALENT TO, etc.).
- **RxNorm:** concept status values (Active, Obsolete, Remapped, Quantified, NotCurrent) and NDC history.
- **ICD-10:** Addenda and Conversion Tables.
- **CVX:** status columns.
- **VSAC:** Latest expansions that drop retired codes, while program expansions keep legacy codes.

"Terminology drift" is the divergence between stored codes, value sets and maps and the current terminology releases. Detecting it means diffing each release against what is in use.

### Cited Findings
- **SNOMED historical association refsets:**
  - Link an inactive component (referencedComponentId) to active target(s) (targetComponentId), and refsetId says the association type.
  - Types: POSSIBLY EQUIVALENT TO (900000000000523009), MOVED TO/FROM, REPLACED BY (900000000000526001), SAME AS (900000000000527005), WAS A, SIMILAR TO (unused), ALTERNATIVE, REFERS TO.
  - New in 2022: **POSSIBLY REPLACED BY (1186921001)** and **PARTIALLY EQUIVALENT TO (1186924009)**. PARTIALLY EQUIVALENT TO means "all applied potential replacements must be implemented within the clinical record."
  - [SNOMED Historical Association Refsets](https://docs.snomed.org/snomed-ct-specifications/snomed-ct-release-file-specification/reference-set-release-file-specification/5.2-reference-set-types/5.2.1-content-reference-sets/5.2.1.4-association-reference-set/5.2.5.1-historical-association-reference-sets); [SNOMED April 2022 release notes](https://conf.spaces.snomed.org/wiki/spaces/RMT/pages/131958105/SNOMED+CT+April+2022+International+Edition+-+SNOMED+International+Release+notes)
- **SNOMED inactivation reason to association cardinality:**

  | Inactivation reason | Association | Cardinality |
  |---|---|---|
  | Ambiguous | POSSIBLY EQUIVALENT TO | 1..* |
  | Duplicate | SAME AS | 1..1 |
  | Erroneous | REPLACED BY | 1..1 |
  | Outdated | REPLACED BY | 0..1 |
  | Outdated | POSSIBLY REPLACED BY | 0..* |
  | Outdated | none | |
  | Classification-derived | REPLACED BY | 0..1 |
  | Classification-derived | PARTIALLY EQUIVALENT TO | 0..* |
  | Meaning unknown | none | |
  | Non-conformance to editorial policy | none | |
  | Non-conformance to editorial policy | REPLACED BY | |
  | Non-conformance to editorial policy | ALTERNATIVE | |

  [SNOMED Editorial Guide – Changes to Components](https://docs.snomed.org/snomed-ct-specifications/snomed-ct-editorial-guide/readme/authoring/general-modeling/changes-to-components)
- Inactivation indicator refsets (e.g., 900000000000547002 for relationships) carry the reason. — [SNOMED Refset Guide – Maintenance](https://docs.snomed.org/snomed-ct-practical-guides/snomed-ct-reference-set-guide/3-requirements-and-use-cases/3.2-use-cases/3.2.6-maintenance-and-management)
- **SNOMED ECL history supplements** (e.g., `<< 195967001 {{ + HISTORY-MIN }}`) let you expand value sets to include inactive concepts that historically mapped into the hierarchy. — [HL7 AU comparison](https://confluence.hl7.org/spaces/HAFWG/pages/220695015/Terminology+Server+Comparison)
- **RxNorm concept status** (getRxcuiHistoryStatus):
  - **Active**
  - **Obsolete** (SUPPRESS=O)
  - **Remapped** (gone from RXNCONSO, remapped through RXNATOMARCHIVE)
  - **Quantified** (SUPPRESS=E, non-dispensable without a quantity factor)
  - **NotCurrent**
  - **Unknown**

  The API also reports releaseStartDate/EndDate and activeStartDate/EndDate (MMYYYY). `findActiveProducts` approximates an inactive RxCUI with current concepts for analytics. — [getRxcuiHistoryStatus](https://lhncbc.nlm.nih.gov/RxNav/APIs/api-RxNorm.getRxcuiHistoryStatus.html)
- **NDC status:** ACTIVE, OBSOLETE, ALIEN or UNKNOWN, with per-period RxCUI history. — [getNDCStatus](https://lhncbc.nlm.nih.gov/RxNav/APIs/api-RxNorm.getNDCStatus.html)
- **ICD-10-CM/PCS:**
  - Each release has an Addendum (adds, deletes, revisions) and a Conversion Table, issued twice a year (Oct 1 and Apr 1).
  - For Medicare, deleted codes are not valid for payment after the effective date. Example: in 2018 CMS said deleted codes were not valid after Sept 30, 2018, even though Medicare systems implemented the new codes later, in January 2019.
  - [CMS ICD-10](https://www.cms.gov/medicare/coding-billing/icd-10-codes); [CMS Lab NCDs ICD-10](https://www.cms.gov/medicare/coverage/determination-process/basics/lab-ncds-icd-10)
- **CPT:** deleted Category III codes are effective Jan 1. — [AMA Cat III PDF](https://www.ama-assn.org/system/files/category-3-early-release.pdf)
- **CVX:** codes for inactive vaccines are kept so historical records can still be sent, and per-row "Last Updated" dates allow change detection. — [CDC CVX](https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=cvx)
- **VSAC:** the "Latest" expansion drops retired codes and changes whenever a code system updates, while program expansions are persistent and can keep legacy codes. — [VSAC expansions](https://vsac.nlm.nih.gov/valueset/expansions); [eCQI Value Set Development](https://ecqi.healthit.gov/value-set-information/value-set-development)
- **Release-dependency drift:** when a national edition and an extension depend on different International versions, "there may be references to inactive concepts between releases," which SNOMED history resolves. — [SNOMED LOINC IG §6.3](https://docs.snomed.org/implementation-guides/loinc-implementation-guide/technical-application/6.3-deploying-the-loinc-ontology)

### Inferences
- **Diff pipeline per release:**
  1. Load the new version alongside the old one.
  2. Compute added, inactivated, reactivated and display-changed codes.
  3. For each inactivated code, resolve successors: SNOMED associations, RxNorm remaps, ICD-10 conversion tables, CVX notes.
  4. Join against the usage inventory: local value sets, ConceptMaps, order catalogs, CDS rules, problem-list and allergy pick lists, and patient data counts.
  5. Classify as auto-remap (SAME AS, single REPLACED BY, RxNorm Remapped to a single target), terminologist review (POSSIBLY EQUIVALENT TO, POSSIBLY REPLACED BY, PARTIALLY EQUIVALENT TO, multiple remaps), or retire (no successor).
- Never rewrite historical patient data. Keep the original code and add a translation coding (FHIR CodeableConcept supports multiple codings). Re-point value sets and pick lists only.
- **Drift kinds to monitor:**
  - **Content drift:** a code becomes inactive.
  - **Semantic drift:** a display or definition changes, or a subsumption change alters intensional value set membership.
  - **Map drift:** a map target is no longer valid in the target system's current version.
  - **Binding drift:** a value set version used by an IG or measure differs from the one deployed.
- **Impact analysis inputs:** expansion diffs of every intensional value set (old vs new), SNOMED-to-ICD-10-CM target validity vs the current ICD-10-CM file, and VSAC "Latest" vs pinned expansions.

### Gaps
- I found no single authoritative definition of "terminology drift." The breakdown above is an inference and should be presented as one. Academic literature on drift and impact analysis was not searched.
- I did not confirm LOINC deprecation mechanics: STATUS values (ACTIVE, TRIAL, DISCOURAGED, DEPRECATED), the MapTo.csv replacement file, and the "Change Snapshot" file.
- I did not confirm how HCPCS marks terminated codes (term date and action code fields in the HCPCS file).

## Q6. USCDI v3/v4 (and later) and ONC certification terminology requirements

### Takeaway
USCDI v3 became the required certification baseline on **January 1, 2026** (HTI-1). After the 2025 executive order on sex and gender data, ONC used enforcement discretion and released **USCDI v3.1**, which removes certain SOGI elements. HTI-5 adopts v3.1.

Developers can voluntarily move ahead through SVAP:
- USCDI v5 since Aug 29, 2025.
- **USCDI v6** since Aug 29, 2026. v6 was finalized July 2026 and adds Care Plan and Family Health History.

Code-level minimum versions sit in 45 CFR 170.207:

| Domain | Minimum version |
|---|---|
| SNOMED CT US Edition | March 2022 |
| LOINC | 2.72 |
| RxNorm | Dec 4, 2023 |
| CVX | through June 15, 2022 |
| NDC Vaccine Linker | July 19, 2022 |
| UCUM | 2.1 |
| CDC Race & Ethnicity | 1.2 |
| ICD-10-CM / PCS, CPT/HCPCS | HIPAA code sets |

The **HTI-5 final rule** (Oct 28, 2026; effective Dec 28, 2026, with some parts effective Jan 1, 2027) removed 14 criteria, including family health history, CQM filter and CDS.

### Cited Findings
- HTI-1 adopted USCDI v3 as the Certification Program baseline as of January 1, 2026. — [ONC HTI-1](https://healthit.gov/regulations/hti-rules/hti-1-final-rule/)
- **USCDI v3.1 sequence:**
  - On March 21, 2025, consistent with EO 14168, ONC exercised enforcement discretion over certain USCDI v3 data elements.
  - It then released USCDI v3.1, which removes them.
  - The HTI-5 proposed rule (Dec 15, 2025) proposed adopting v3.1.
  - USCDI v5 and v3.1 were in the 2025 SVAP, usable from Aug 29, 2025.
  - [ONC Standards Bulletin 2026-1](https://healthit.gov/standards-and-technology/onc-standards-bulletin/onc-standards-bulletin-2026-1/); [AHIMA HTI-5 summary](https://www.ahima.org/media/rpuhz2qv/hti-5-summary-faq.pdf)
- **2026 SVAP:** announced June 30, 2026 and usable from **August 29, 2026**. It includes **USCDI v6**, with updated test tools by December 2026. Previously approved SVAP versions stay available unless superseded. — [ONC SVAP](https://healthit.gov/certification-health-it/certification-criteria/standards-version-advancement-process-svap/); [2026 SVAP PDF](https://isp.healthit.gov/sites/default/files/2026-07/2026%20Standards%20for%20Approval_508.pdf)
- **HTI-5 final rule** (91 FR 67992, Oct 28, 2026):
  - Effective Dec 28, 2026, with some amendatory instructions effective Jan 1, 2027.
  - Removed 14 of 60 criteria and revised 7.
  - **Removed:** CDS (a)(9); family health history (a)(12), from Jan 1, 2027; security tags (b)(7)/(b)(8); care plan (b)(9); CQM filter (c)(4), from Jan 1, 2027; patient health information capture (e)(3); automated numerator and measure calculation (g)(1)/(g)(2); C-CDA creation performance (g)(6); app access (g)(7)/(g)(9), from Jan 1, 2027; Direct (h)(1)/(h)(2).
  - **Revised:** DSI (b)(11), removing source attributes and risk management; transitions of care (b)(1), with C-CDA creation and transmission retained until Jan 1, 2030.
  - The rule says Care Plan and Family Health History are "adopted USCDI data elements, as of version 6 finalized in July 2026" and points to FHIR exchange through **US Core 9.0.0 / CI build**.
  - [Federal Register HTI-5 final](https://www.federalregister.gov/documents/full_text/html/2026/10/28/2026-21943.html); [ONC HTI-5 criteria table](https://healthit.gov/resources/hti-5-final-rule-removals-or-revisions-of-certification-criteria/); [McDermott summary](https://www.mcdermottlaw.com/insights/oncs-hti-5-final-rule-trims-health-it-certification-requirements-charts-fhir-forward-course/)
- **HTI-4** (in the FY2026 IPPS final rule) added three electronic prior authorization API criteria, a real-time prescription benefit criterion, a revised e-prescribing criterion, and modular API criteria. HTI-5 kept these. — [Federal Register HTI-5 final](https://www.federalregister.gov/documents/full_text/html/2026/10/28/2026-21943.html)
- **45 CFR 170.207 vocabulary standards** (eCFR version 2025-08-04, with a link to the Oct 28, 2026 amendment):

  | Paragraph | Domain | Standard |
  |---|---|---|
  | (a)(1) | Problems | SNOMED CT US Edition, March 2022 |
  | (b) | Procedures | HIPAA code sets (ICD-10-PCS, CPT/HCPCS, CDT via 45 CFR 162.1002) |
  | (c)(1) | Lab tests | LOINC 2.72 (Feb 16, 2022) |
  | (d)(1)(i) | Medications | RxNorm Dec 4, 2023 Full Update |
  | (d)(2) | Drugs | NDC |
  | (e)(1)/(e)(2) | Immunizations | CVX through June 15, 2022; NDC Vaccine Linker July 19, 2022 |
  | (f)(3) | Race and ethnicity | CDC Race & Ethnicity Code Set v1.2 (July 8, 2021) |
  | (g)(2) | Preferred language | RFC 5646 |
  | (i) | Encounter diagnoses | ICD-10-CM via HIPAA |
  | (m)(2) | Units | UCUM 2.1 |
  | (n), (o) | Sex, SOGI | SNOMED/LOINC; the HL7 v3 AdministrativeGender options expired Jan 1, 2026 |
  | (p) | SDOH assessments | Specific LOINC codes and answer lists |
  | (r)(2) | Provider type | Medicare Provider/Supplier Taxonomy Crosswalk 2021 |
  | (s)(2) | Payer | PHDSC Source of Payment Typology v9.2 |

  [45 CFR 170.207](https://www.ecfr.gov/current/title-45/section-170.207)
- The "at a minimum" language in §170.207 lets certified systems use newer versions than the adopted baseline, e.g., "Sex must be coded in accordance with, at a minimum, the version of SNOMED CT U.S. Edition codes specified in paragraph (a)(1)." — [45 CFR 170.207](https://www.ecfr.gov/current/title-45/section-170.207)

### Inferences
- **Compliance floor vs practice:** certification sets minimum versions from 2022–2023, but US Core and VSAC expect "published or later." Production systems should run current releases and only use the 170.207 versions as a validation floor.
- Since HTI-5 removed or weakened record-capture criteria such as family health history and CQM filter in favor of USCDI/FHIR exchange, terminology conformance is now enforced mainly through US Core profile bindings and USCDI element vocabularies.
- An auto-terminologist should map USCDI data elements to their required code systems and US Core value sets, and track which USCDI version (v3.1 baseline, v5 or v6 through SVAP) the organization targets.

### Gaps
- I did not obtain per-element vocabulary tables for USCDI v4, v5 or v6, such as which elements need SNOMED vs LOINC vs RxNorm or the new v4/v5 elements (Medication Adherence, Facility Information, Portable Medical Orders, etc.).
- I did not confirm exactly which 170.207 standards HTI-5 removed or updated (the eCFR shows "Link to an amendment published at 91 FR 67992"). The current eCFR text may have changed after Dec 28, 2026.
- I did not confirm the USCDI v4 status: it was never adopted by regulation and was SVAP-approved in 2024. The search results did not explicitly cover v4.
- I did not confirm the US Core version to USCDI version mapping (e.g., US Core 6.1 ↔ v3, 7.0 ↔ v4, 8.0 ↔ v5, 9.0 ↔ v6) from a primary source in this session.
