# The Clinical Terminologist Role in Corporate Healthcare: Duties, Governance, Deliverables (for an "Auto Terminologist" function inventory)

Research date: 2026-12-03. Evidence base: ~25 job postings and role descriptions (2023–2026), vendor documentation (IMO Health, Wolters Kluwer Health Language, FDB, Medi-Span, Oracle), NLM VSAC docs, SNOMED International docs, HL7/ISO mapping standards, and peer-reviewed mapping-quality studies. Older practice is flagged as such.

---

## 1. Concrete daily/weekly/quarterly responsibilities by organization type

### Takeaway
Across every employer type the job has the same core loop: take a request or an incoming source dictionary, research it, map it (or author a new term) against SNOMED CT / LOINC / RxNorm / ICD-10-CM / CPT/HCPCS, get it independently reviewed, release it on a versioned cycle, and re-check everything whenever a standard publishes a new release. What differs by employer is the main output: interface terms and maps at content vendors, drug knowledge-base records at drug-data vendors, code lists and claims edits at payers, and Epic/OMOP build plus governance policy at health systems and HIEs.

### Cited Findings

**(b) Terminology/content vendors: IMO Health**
- IMO's Clinical Informatics department "is responsible for the development and maintenance of content embodied in IMO products." Its Terminology Solutions group includes "clinical terminologists, nonclinical terminology analysts, coding professionals, tool developers, and database experts." The clinical terminologist role "begins with heads-down terminology work and includes clinical review of work performed by nonclinical terminology analysts." Posted pay was $130K–160K and the posting was removed Nov 2025. — [IMO Health Clinical Terminologist posting (Built In)](https://builtin.com/job/clinical-terminologist/7348672)
- Listed duties from the same posting: (1) research medical journals for "archaic to cutting-edge clinical terms," both for client-requested terms and for proactive term creation; (2) "populate and maintain complex, highly specialized terminology data sets"; (3) "link customer terms to IMO interface terminology, including new term creation and mapping of terms to standard terminologies such as SNOMED-CT," with "extensive analysis, QA processes, and customer communication"; (4) customer support on clinically intensive questions; (5) "review of updates to standardized terminologies and analysis of impacts to IMO content," followed by term creation and mapping updates; (6) domain support to sales and marketing; (7) "data analysis and discovery using database tools, including writing SQL queries"; (8) "feasibility and level of effort assessments"; (9) quality and process improvement projects. Requirements: MD/DO, RN, NP or PA, plus clinical experience; informatics training preferred. — [same](https://builtin.com/job/clinical-terminologist/7348672)
- The Sr. Clinical Terminologist – Oncology MD role (posted Jan 2026) adds specialty curation: "cancer diagnoses, staging systems, treatment protocols, biomarkers," mapped to SNOMED CT, ICD-O, RxNorm and LOINC. — [Sr. Clinical Terminologist – Oncology (job mirror)](https://wflink.b3p.synergize.co/remote-jobs/sr-clinical-terminologist-oncology-md)
- IMO's terminology organization has historically had three central teams: "Content Delivery, Clinical, and Mapping." Content Delivery covers "curating and creating our clinical terminology content… and how it's delivered to the customer," including staying "on top of government updates" (2021). — [IMO interview with V. Sivakumaran](https://www.imohealth.com/resources/in-my-opinion-talking-clinical-terminology-with-vidhya-sivakumaran/)
- IMO's Manager, Health Informatics Engineering leads "a team of terminology analysts." The role oversees terminology workflows, runs Agile/Scrum with Jira and Confluence, handles "departmental reporting related to productivity," and builds career paths toward "knowledge graph development" (2025). — [IMO Manager posting](https://builtin.com/job/manager-health-informatics-engineering/6628217)
- In IMO's AI products, clinical terminologists "understand and maintain the source data that populates vector databases and knowledge graphs" and "verify the accuracy and completeness of codes assigned to information extracted from free-text clinical narratives" (2024). — [IMO Health, Clinical AI's secret ingredient](https://www.imohealth.com/resources/imo-clinical-ais-secret-ingredient-human-intelligence/)
- IMO's stated scale: "5 million clinical terms and mappings to all major global coding systems" (2022). — [IMO Q&A](https://www.imohealth.com/resources/how-a-new-clinical-term-gets-made-qa-with-a-clinical-terminologist/)

**(b) Terminology/content vendors: Wolters Kluwer Health Language**
- The Content Management Consultant (Content & Terminology Solutions) reports to a "Manager, Terminology Operations." Duties: "maintain high quality proprietary content and terminology products following established protocols to include mappings between different medical code sets (for example, CPT to SNOMED and ICD-10 to SNOMED CT), value sets using standard terminologies (Sensitivity content), and terms (provider and consumer friendly)"; respond to customer content inquiries; "establish overall guidelines for each terminology maintenance project"; "estimate time and resources"; "ensure strong project process, data governance, and quality assurance"; "use AI where appropriate to improve delivery efficiency and data quality." Requirements: 5+ years building terminology products, plus a CPC/CCS/RHIT/RHIA credential, a clinical background, or informatics training. — [WK posting (NY Job Bank)](https://myjobsny.usnlx.com/albany-ny/content-management-consultant-content-terminology-solutions/C7CC2E1F9EA24A739D5D90A33687BAF8/job/); reposted Nov 30, 2026 [remotenex mirror](https://remotenex.us/remote-jobs/remote-content-management-consultant-content-terminology-solutions)
- WK consultant bios describe the work as "updating content through standard bodies and content maintenance related to ICD-10, SNOMED and PFTs," helping clients with mapping and content development, and "content monitoring." — [WK, RoseZetta Lima bio](https://www.wolterskluwer.com/en/expert-insights/review-revise-resolve-a-look-at-the-2024-updates-for-cpt); [WK, Katie Sutton bio](https://www.wolterskluwer.com/en/experts/katie-sutton)
- WK's payer-facing service, Medical Policy Management: "As billing standards update, our team reviews and identifies which of your policies are affected by changes… We collaborate with your team for consensus on removal of retired codes and addition of new codes… We manage up to 250 medical policies." Other services: Content Authoring and Governance (replacing "spreadsheet chaos") and a Data Management Blueprint (data model, migration plan, governance, workflow planning). — [WK Reference Data Management Services brochure](https://assets.contenthub.wolterskluwer.com/api/public/content/2528fa816b7c471ebbd04f4ecd5d642f)

**(b) Drug knowledge-base vendors: FDB and Medi-Span**
- FDB Clinical Pharmacist duties are explicitly daily. They "review drug information inheritance through knowledge base drug group rules using daily Apollo reports," "manage and respond to internal post-production data audit reports," "review daily data change reports and take action to resolve inconsistencies," "review assigned data audits and reports daily," "direct and perform data entry tasks and verify data entry performed by other team members," and field customer questions through Salesforce. Work is governed by "Editorial/DSG policies" (2026). — [FDB Clinical Pharmacist (Greenhouse)](https://job-boards.greenhouse.io/hearst/jobs/4396935009)
- FDB Research Associate (pharmacy technician level): "review and process manufacturer submissions," "data entry of coded and uncoded information into editorial systems," and "analyze and resolve discrepancies identified in audits and reports." — [FDB Research Associate](https://jobs.msccn.org/indianapolis-in/research-associate/D08B9523946F4B4383CA873A6CA51A4E/job/)
- FDB Data Structure Group: "determining the classification of drug products placed onto the database… research and analysis of the ingredients, route, strength and dosage form." — [CSHP FDB posting](https://www.cshp.org/page/JP_FDB)
- Medi-Span's editorial cadence: "daily surveillance of industry activity and primary literature," "weekly research to update information pertaining to medication guides, REMS, and U.S. drug shortages," and ongoing review of manufacturer announcements. The team is "nearly 150 advanced-degreed clinicians." A "Clinical Quality Control review" uses "complex 'edge test cases' for which a clinician must verify the results." — [Medi-Span Content and Editorial Process](https://www.wolterskluwer.com/en/solutions/medi-span/about/content-and-editorial-process)
- Medi-Span's clinical content organization has about 90 people, and a 2026 VP posting frames the remit as making content "increasingly machine-readable, and ready to support next-generation AI-enabled workflows." — [WK VP Clinical Content posting](https://wk.wd3.myworkdayjobs.com/en-US/External/job/VP--Clinical-Content-Management---PHT-Medispan_R0061111)

**(b) Solventum/3M HDD (older practice)**
- The 3M HDD mapping service used a "Delta Database" that "stores mapping decisions, questions, and answers," synced with client databases "every two hours." Its Excel-add-in "Mapping Environment" "prepopulates the mapping worksheet with the appropriate HDD concepts and terms," supports "workload distribution and monitoring," and uses row locking. The tooling produced a 33% reduction in weekly LOINC mapping time. This is an older AMIA paper, probably mid-2000s; I could not confirm the exact year. — [Managing Vocabulary Mapping Services (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC1560556/)
- I found no current (2023–2026) Solventum HDD or Optum terminologist postings with detailed duties (see Gaps).

**(a) EHR vendors: Oracle Health/Cerner (Epic and MEDITECH evidence is thin)**
- An Oracle Clinical Terminologist posting (BSN required; ER/ICU background preferred) lists terminology maintenance for SNOMED CT, ICD-10 and LOINC; mapping of clinical data; coding and classification support; "regular audits and reviews of clinical data"; "document terminology changes, data mapping decisions"; and "regular reports for leadership on terminology usage, issues, and improvements." — [Oracle Clinical Terminologist (LinkedIn)](https://www.linkedin.com/jobs/view/clinical-terminologist-at-oracle-4177584219)
- A Senior Clinical Terminologist at Oracle Cerner (2022–present) self-describes the work as: "create and maintains the validity of data mappings and ontology groupings across multiple standard terminologies"; "develop complex terminology content and programs for rules, registries, analytics"; "review client proprietary codes… to verify that correct medical terminologies are being utilized"; "maintained client custom quality measures catalog." Vocabularies named: SNOMED CT, LOINC, Multum, CVX, RxNorm, ICD. — [LinkedIn profile](https://linkedin.com/in/deepak-kumar-01b9b621)
- Former Cerner solution designers describe building SQL validation and CCL load scripts to load third-party content (IMO, PFT, ICD-10, SNOMED, Multum) into Millennium format, and "content mapping to merge proprietary codes to standard terminologies, including LOINC and SNOMED." — [LinkedIn profile](https://linkedin.com/in/joshua-pursley-34529872); [LinkedIn profile](https://linkedin.com/in/deann-prettyman-c-a-s-c-p-icp-apo-47a7a948)
- Oracle Millennium keeps client-specific "code sets," for example "Code Set 72 Clinical Event Codes" for Observation.code. Values "are only guaranteed unique in a specific EHR system." This is why each client's local codes need mapping. — [Oracle Millennium FHIR docs](https://docs.oracle.com/en/industries/health/millennium-platform-apis/mfrap/proprietary.html)
- VA EHRM contractor "Lead Terminologist": maps between VistA/CPRS and Oracle Health; maintains "subsets, value sets, and reference sets"; coordinates "terminology updates, version releases, and impact assessments"; does "terminology gap analysis"; integrates terminology into "CDS, order sets, alerts, and documentation templates"; facilitates "terminology work groups"; coordinates with NLM, SNOMED International and Regenstrief; works on SAFe 2-week iterations with quarterly Program Increments; writes "mapping specifications, guidelines, SOPs." — [Lead Terminologist (Clera)](https://www.getclera.com/jobs/customer-value-partners/lead-terminologist-dezd506ujvvo)

**(c) Payers and health plans**
- Payer "terminology" work is mostly done by coding and configuration analysts. Wellmark BCBS Health Services Coding Analyst (CPC required): "translate complex medical policy language into precise, actionable coding criteria for integration into claims systems"; FACETS table maintenance; "update coding files as required by code set revisions, HIPAA-AS, medical policy…"; "conduct impact analyses of proposed policy changes"; implement Optum/Cotiviti/Cognizant edits; "retain and archive documentation of decisions made." — [Wellmark posting](https://app.qureos.com/jobs/health-services-coding-analyst-cpc-required-1781660608328)
- Integra Partners Medical Coding Specialist (prior-auth and UM vendor) states the recurring cadence: "Support quarterly HCPCS, semiannual ICD-10-CM, annual and ad hoc payer… updates"; "monitor official sources"; "maintain revision histories, effective dates, and version control"; "maintain source documentation and rationale to support… audit needs"; "post-deployment validation"; "document implementation defects." — [Integra posting](https://jobs.msccn.org/troy-mi/medical-coding-specialist/2D8052CD70FE466DABE659BBB11A8BE6/job/)
- Health plan Configuration Data Analyst: "coordinate the loading, validation, and testing of third party software updates, rate changes, and code changes (CPT, Diagnosis, etc.)" in QNXT and similar systems. — [ACAP/SCFHP posting](https://www.communityplans.net/job/configuration-data-analyst/)
- Kaiser Permanente is both payer and provider. Its Convergent Medical Terminology (CMT) team fulfils "terminology request[s] for Procedures, diagnosis records coming from different KP markets," creates and maintains SNOMED subsets for "best practice alerts, population and healthcare management, quality measurements, and health information exchanges," and handles "SOX requirements with our release management process." Pay is $129K–167K (posted Oct 2026). — [KP posting](https://www.kaiserpermanentejobs.org/en/job/greenwood-village/it-consultant-iv-solutions-snomed-ct-clinical-coding-epic-ehr-informatics/641/95881732864)
- KP Compliance Consultant (coding terminology specialist) maintains the "diagnosis and procedure code master files" in KP HealthConnect (Epic), does "code validation for government-mandated regulatory updates, SOX compliance, and CMT QA projects," and co-chairs the "Inter-regional Coding Forum." — [KP Compliance Consultant](https://www.nalhe.org/job/compliance-consultant-ii-medical-coding/)
- CMT is KP's enterprise terminology system. It holds reference terminologies, end-user (interface) terminology, administrative classifications, analytics services and "request submission for new terms." KP donated the CMT content and tools to SNOMED International in 2010. — [SNOMED Data Analytics Guide, KP case study](https://docs.snomed.org/snomed-ct-practical-guides/snomed-ct-data-analytics-guide/appendix/12.1-project-case-studies/12.1.2-kaiser-permanente-usa)

**(d) Health systems, HIEs and data networks**
- UCLH (NHS, Epic since 2019) Clinical Terminologist, Band 8b. Responsibilities: SME for terminology in Epic across all modules; "triage terminology requests from clinicians and make best recommendations to the clinical group against SNOMED CT editorial policy and Epic build"; "make national requests to NHS England Terminology service"; "establish processes and procedures… for the addition of new terms and the removal of terms"; LOINC new-concept requests; SNOMED upgrades and OPCS 4.11 upgrade; OMOP standardization; SNOMED in the Caboodle warehouse; Python to "produce ICD and OPCS mapped codes against Epic import file format"; Ontoserver/Shrimp and ECL; uses CogStack/MiADE NLP to find gaps in structured capture; runs clinician awareness training. — [UCLH JD](https://www.healthjobsuk.com/documents?vdoc=10149943); [UCLH NHS Jobs posting](https://www.nhsjobs.com/job/UK/London/LONDON/University_College_London_Hospitals_NHS_Foundation_Trust/Informatics/Informatics-v7876207)
- SickKids eCHN (Canadian regional repository) Terminology Standards Analyst: "perform daily mappings of dictionary extracts" from RIS, LIS and medical records systems to LOINC and SNOMED; "QA by reviewing… output reports on terminology dictionary builds"; "evaluates clinical codes in HL7 message data flow"; site system upgrades with "post live data monitoring" (Feb 2025). — [SickKids posting (LinkedIn)](https://www.linkedin.com/jobs/view/healthcare-terminology-standards-analyst-remote-at-lensa-4244209566)
- An HIE/state-program Clinical Terminologist (OMOP; Utah; HK Tech) gives an unusually operational description. Responsibilities: "work the orphan-concept queue: review local codes the harmonization stage could not map, ordered by occurrence count, and map each to a standard concept or reject it as intentionally unmapped"; "evaluate machine-proposed targets (lexical search, hierarchy evidence, OHDSI Usagi exports) and accept, correct or replace them; no AI/LLM assistance is used in Year 1"; "approve concept-map releases as the credentialed terminologist of record, with a documented rationale per decision"; meet "the SOW's 30-day median orphan time-to-disposition"; run a "first-week mapping sprint" for each new partner's code sets, "reusing mappings across partners on the same EHR vendor"; check OMOP Standard concepts, domain and UCUM units; "coordinate Athena and UMLS releases… assess impact of deprecated or re-mapped concepts, and re-validate existing maps"; review US Core bindings and ValueSets. Required ability: "document a mapping decision so that an auditor or a second terminologist can reproduce it." — [HK Tech posting (SimplyHired)](https://www.simplyhired.com/job/fXAaXaHoKInQX2xvxVTTunm4YLjtBUifleFdMzdVDDTa4lK-uEvz5A)
- RWD and data companies:
  - Truveta: "identifying, creating, or validating mapping between medical terms from various healthcare system to standardized Terminologies and extending them"; preferred experience includes "annotating training data for machine learning models" (2026). — [Truveta posting](https://job-boards.greenhouse.io/truveta/jobs/5990400004)
  - Tempus: "manage the adjudication of, and quality control pipelines for, new clinical concepts"; "maintain and extend modeled ontology solutions"; UMLS/NCIm, SQL, Python, RDF/OWL/SPARQL (2026). — [Tempus posting](https://tempus.wd5.myworkdayjobs.com/en-US/Tempus_Careers/job/Clinical-Terminologist_JR202600833)
- Brown University Health Research Data Analyst: map "hospital-specific billing codes, custom lab panels, and flowsheet rows" to SNOMED CT, ICD-10-CM, LOINC, RxNorm and CPT; maintain "source-to-target mappings, mapping provenance, data lineage"; handle "terminology version updates" (Nov 2026). — [Brown Health posting](https://jobs.brownhealth.org/search/jobdetails/research-data-analyst/afe60f60-3302-4515-9d24-aae640b2672b)
- InterSystems Clinical Informatics Specialist: "define concept maps and value sets," "troubleshoot terminology binding issues that arise during data ingestion," and "conduct clinical safety assessments on proposed data structures." — [InterSystems posting](https://job-boards.greenhouse.io/intersystems/jobs/6326656003)
- Clinical Architecture (Symedical/Pivot) Clinical Informaticist: "independently perform complex terminology mapping, normalization, and governance activities," "develop content models." — [Clinical Architecture posting](https://job-boards.greenhouse.io/clinicalarchitecture/jobs/5210183007)

### Inferences
- The role breaks into roughly 12 recurring job functions: (1) request intake and clarification; (2) duplicate/synonym search; (3) research; (4) term authoring under editorial policy; (5) mapping to standards with an equivalence rating; (6) independent review/QA; (7) automated QA checks; (8) release packaging and versioning; (9) standards-release impact analysis and remediation; (10) value set/subset authoring and maintenance; (11) customer/stakeholder support and documentation; (12) metrics reporting. An Auto Terminologist would need one module per function.
- Cadences found in the evidence:
  - Daily: data change and audit reports (FDB), dictionary extract mapping (eCHN), orphan queue (HIE).
  - Weekly: REMS/shortage updates (Medi-Span).
  - Monthly: SNOMED International releases.
  - Quarterly: HCPCS updates, review committees, SAFe Program Increments, SNOMED/IMO-type release packages.
  - Semiannual: ICD-10-CM (April/October), LOINC (Feb/Aug) and UK SNOMED (April/October).
  - Annual: CPT (Jan) and the eCQM value set update.
- Epic as a vendor appears to rely mostly on third-party terminology (IMO's Problem IT terminology inside Epic, per the UT Southwestern study in §5). Epic-side terminology work is therefore largely done by customer health systems and by IMO/Health Language.

### Gaps
- I found no public Epic Systems posting for a "terminologist" (Epic careers pages rarely detail such roles). Epic's internal Foundation/terminology content team practices are not documented publicly.
- I found no current MEDITECH, Optum or Solventum (3M HDD) terminologist postings with detailed duties.
- Large payers (UnitedHealth/Optum, Elevance, Humana) "terminology analyst" postings with value set/HEDIS duties were not found. The payer evidence comes from coding and configuration analyst roles.

---

## 2. Governance workflows: change requests, triage, review boards, approval, versioning, deprecation, audit, SLAs

### Takeaway
Mature terminology governance follows one lifecycle everywhere: request, then a scope/inclusion check, then clarification (with a timeout), then authoring, then independent review, then automated validation, then approval or sign-off, then promotion to a release, then a versioned publication, then periodic re-review and deprecation/retirement. Every step carries a status, an owner and an audit trail. SNOMED International, VSAC, CDISC, HL7 UTG and NHS England all publish explicit state machines that could be copied directly.

### Cited Findings

**SNOMED CT Content Request Service (CRS)**
- CRS request states: Draft → New ("preliminary check… within the inclusion criteria and scope") → Accepted (assigned to a content team member) → Under Authoring → [In Inception if editorial policy is still pending, Clarification Needed, or Forwarded to an extension or National Release Center] → Ready For Release → Completed. Exit states are Rejected, Withdrawn, In Appeal and Appeal Rejected.
- SLA rule: "Where a request for clarification… is not answered within 60 days… the request will be marked as rejected."
- Priority rule: "All requests are treated as normal priority with the exception of data errors."
- Allowed request types: new concept, new synonym, add or modify parent, modify description or relationship, retire concept/description/relationship, refset changes, concept model and editorial policy changes.
- Source: [SNOMED CRS User Guide](https://docs.snomed.org/snomed-ct-user-guides/crs-guide/introduction/crs-user-guide)
- Submission windows are tied to releases. Submissions received between Oct 14, 2026 and Apr 15, 2027 are reviewed "for inclusion in a monthly release on or before the July 2027 International Edition release." Declined requests get "a reason and explanation," and the requester can appeal "to the Head of Terminology." — [SNOMED Change or add](https://www.snomed.org/change-or-add)

**SNOMED Authoring Platform task workflow**
- Task states: New → In progress ("editing, classification, validation, and rebasing") → In review → Review completed → Promoted (rebased with no conflicts, promoted to project) → Completed (merged to mainline).
- Reviewers claim tasks. Authors can nominate reviewers.
- Projects and tasks are Jira tickets, each tied to a branch on the Snowstorm terminology server.
- Sources: [SNOMED AP Create New Tasks](https://conf.spaces.snomed.org/wiki/spaces/SIAPUG/pages/131535110/Create+New+Tasks); [AP Create a project](https://docs.snomed.org/snomed-ct-user-guides/authoring-user-guide/how-to/dashboard/create-a-new-project); [AP Reviewing quick start](https://docs.snomed.org/snomed-ct-user-guides/authoring-user-guide/international-reviewing-quick-start)

**UK NHS England practice**
- Requests go through a portal and are assessed against national and international Editorial Principles. Content "must be nationally relevant."
- Governance is a UK Strategy Board with an Editorial/Edition Committee.
- Products move through a lifecycle from "Draft for Trial use" to supported to "deprecation (legacy product)."
- Request processing is closed in late December and late June ahead of the April and October releases, to allow QA.
- The service is ISO 9001 certified.
- This is an older spec (2016), but the structure is still current.
- Source: [NHS Digital SCCI0034 SNOMED CT spec](https://digital.nhs.uk/binaries/content/assets/website-assets/isce/scci0034/0034352016spec-v2.pdf)

**HL7 Unified Terminology Governance (UTG)**
- Lifecycle: proposal (with a single "Submitter") → endorsement/voting → triage → approve / reject / process-as-controversial → applied by a single "Terminology Curator" → published to the "Source of Truth." — [HL7 UTG Confluence](https://confluence.hl7.org/spaces/VOC/pages/49645782/UTG+Objectives+and+Architecture)

**CDISC Controlled Terminology (NCI EVS)**
- Requesters must check four things before submitting: existing published content, the draft package, the "Denied Requests file," and the scope of the relevant implementation guide.
- Teams decide by consensus with a quorum of "3 team members plus the team lead." Escalation goes to standards leadership and then the Global Governance Group. Requests are reviewed "in the order they are received" except for funded projects.
- A 30-day public review runs at the end of June and December. CT is published in March and September, versioned by publication date, with record-level change history.
- Source: [CDISC CT User Guide v2.0 (Nov 2026)](https://www.cdisc.org/sites/default/files/2026-11/CT%20User%20Guide%20v2.0_FINAL.pdf)

**Content vendor practice (IMO)**
1. A customer request is routed to the clinical team, which asks the client clarifying questions.
2. Duplicate/synonym check: point the customer to the existing term, or add it as a new description.
3. Author a term "conceptually distinct from everything else."
4. A second author validates the term in "new concept review."
5. A lexical ID is assigned.
6. Domain metadata is attached and maps added: clinical team does SNOMED CT and LOINC; a dedicated mapping team does billing codes.
7. Final review: "Conformance to editorial guidelines is checked again by the most senior clinical team members." Terms with errors are "sent back to the beginning."
8. Background automated QA queries check required codes and editorial non-compliance such as "unnecessary white spaces," and "must be resolved before every release."
9. The term is released in "upcoming clinical terminology release packages."
- Source: [IMO, How a new clinical term gets made (2022)](https://www.imohealth.com/resources/how-a-new-clinical-term-gets-made-qa-with-a-clinical-terminologist/)

**Health Language platform governance**
- Local code systems, value sets and maps carry "version control and full audit trails," and user access controls "restrict who can edit or approve."
- Standards releases are ingested, validated "against known rules," then go through a final QC "for completeness, correctness, and consistency with prior versions." Content is transformed to a common format and published to a portal with "effective dates" and retained history.
- Map suggestions are "AI-enabled"; "human experts then review and approve."
- Source: [WK Data Quality Workbench FAQ](https://www.wolterskluwer.com/en/solutions/health-language/data-quality/data-quality-faqs)

**Health system / multi-institution governance**
- A Korean multi-institution framework (2026) uses a four-step accuracy review:
  1. New concepts are checked for necessity, FSN compliance, semantic tag, logical modeling and grammar.
  2. OWL classifier checks.
  3. Two domain experts review independently, percent agreement is computed, and discrepancies are resolved by formal consensus.
  4. A quarterly multidisciplinary Terminology Review Committee (11 members, internal and external experts) adjudicates complex mappings and sets domain rules for post-coordination.
- Source: [BMC Med Inform Decis Mak 2026](https://link.springer.com/article/10.1186/s12911-026-03595-x)
- KP CMT ties terminology release management to SOX controls. — [KP posting](https://www.kaiserpermanentejobs.org/en/job/greenwood-village/it-consultant-iv-solutions-snomed-ct-clinical-coding-epic-ehr-informatics/641/95881732864)
- The Bakhshi-Raiez/Cornet/de Keizer framework (2008, older) for terminology maintenance covers change proposals and version management, including unique version identifiers and full versus incremental (delta) release distribution. — [JAMIA framework (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC2528044/)
- A UK trust reference-data strategy (consultancy template) assigns "a named owner and steward" per dataset, tracks "change requests closed within service target," and reports quarterly to a data governance group. — [Agile Health Informatics](https://agilehealthinformatics.com/resources/data-management/trust-reference-data-strategy/)
- Hong Kong Clinical Terminology Table term states include "For Approval," "Reject" and "For Promotion" (locked for promotion). — [HK eHR Office editorial guide](https://www.ehealth.gov.hk/filemanager/content/pdf/en/hkctt-overview.pdf)

**SDO turnaround (an external SLA reality)**
- In one FHIR profile project, "the mean turnaround time for LOINC codes posted on their submission site is 125 days." A SNOMED US request submitted in April 2017 was "finalized completely in March 2018." 24% of the needed concepts (57 of 236) required new SDO requests, and 11 were denied or withdrawn (older, 2019). — [Applied Clin Inform FHIR lessons (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6365290/)

### Inferences
- The Auto Terminologist needs a request object with these elements:
  - Typed request kinds: new concept, synonym, map change, retire, value set change, question/clarification, error report.
  - A status state machine modeled on SNOMED CRS (including clarification-timeout auto-rejection).
  - Priority rules, with error reports prioritized.
  - Assignment and reviewer roles kept separate (author ≠ reviewer).
  - Required decision rationale and denial reasons, plus an appeal path.
- Releases need versioned, dated packages with full and delta outputs, effective dates, change logs and audit logs (who/what/when/operation, as in the VSAC audit log). Release freeze windows are needed before each external standards release.
- Because SDO turnaround runs months, a local "placeholder/extension" concept and later reconciliation once the SDO code is published are standard practice. The tool should track outbound SDO requests (LOINC, SNOMED CRS/NRC, RxNorm) and remap when the code appears.

### Gaps
- I found no published numeric SLAs for internal health-system terminology requests (for example, "new problem term in X business days"). The only quantitative internal SLA found is the HIE "30-day median orphan time-to-disposition."
- IMO's and Health Language's internal SLAs and release cadence for interface terminology are not public.

---

## 3. Local-code normalization (lab, order, charge, med → LOINC, RxNorm, SNOMED CT, CPT/HCPCS) and mapping QA

### Takeaway
Normalization is done semi-automatically. Tools (RELMA's auto-mapper, Health Language Map Manager, Usagi, ML rankers) propose candidates with a confidence score, and humans accept, correct or reject them, often working a queue ordered by frequency. Quality is assured by independent dual mapping or dual review with adjudication by a third expert, inter-rater statistics (kappa, percent agreement), explicit equivalence/relationship ratings (ISO/TR 12300, FHIR ConceptMap), axis-level validation rules (LOINC property, specimen, method), sample-based audits and usage validation. Published production LOINC error rates are about 4.6% (PCORnet); other studies report 20–40%.

### Cited Findings

**Workflow and throughput**
- Orphan-queue workflow: unmapped local codes are worked "ordered by occurrence count." Each is mapped "or reject[ed] as intentionally unmapped." Machine proposals (lexical, hierarchy, Usagi) are accepted, corrected or replaced. Each partner onboarding gets a mapping sprint across lab, problem, medication and procedure dictionaries, with mappings reused across partners on the same EHR vendor. — [HK Tech posting](https://www.simplyhired.com/job/fXAaXaHoKInQX2xvxVTTunm4YLjtBUifleFdMzdVDDTa4lK-uEvz5A)
- Frequency skew makes prioritization pay off:
  - In about 95,543 distinct unmapped medication strings, the "top 1,000 terms by incidence count comprised ~51% of the rows."
  - About 35% of medication records had an NDC that "can be deterministically mapped to RxNorm."
  - Estimate: "a skilled terminologist might be able to map 150 of these terms per hour," so roughly 633 hours (~$200K) to map all by hand.
  - Mapping breaks when sources apply their own mappings or when RxNorm deprecates terms, which "may necessitate remapping."
  - Source: [Atropos Health white paper (2023)](https://www.atroposhealth.com/wp-content/uploads/2024/09/Generative-Terminology-Mapping-2023.pdf)
- Health Language Map Manager provides "bulk auto-mapping," "dashboards highlight which maps require manual review while also showing you relevant confidence scores," "single-step or multi step review workflows," and publishing of completed maps via "run-time API calls or convenient extracts." — [WK Map Manager brochure](https://assets.contenthub.wolterskluwer.com/api/public/content/d4c475e8575e420e8dff81265047a3f6)
- Semi-automated RELMA mapping at a German university hospital (2012, older):
  - Speed: "an average of 500 terms per day or 60 terms per hour."
  - Coverage: 82% and 75% of terms mapped in the two labs. Unmappable terms were mostly comments and observations.
  - Validation: 100-term stratified samples (50 most-used and 50 rarely-used terms) reviewed independently by two lab physicians. Kappa 0.96 and 1.0; precision 0.98; recall 0.90–0.91; F 0.95. Validating 100 terms took 1–2 hours.
  - Errors "never concerned more than one LOINC axis."
  - Source: [Zunner et al., JAMIA 2012](https://doi.org/10.1136/amiajnl-2012-001063)
- ML-assisted mapping in the NHS (ArcMAP, 2026): 64.6 ± 30 concepts mapped per 30-minute session, against 31.7 in Excel (more than twice as efficient).
  - Session metrics logged: mapped, skipped (>10 min work), not relevant (19.5% on average), needing data analysis (16.8%), "difficult" (5–10 min), top-1 and top-5 accuracy.
  - Source: [ArcMAP, Frontiers Digital Health 2026](https://www.frontiersin.org/journals/digital-health/articles/10.3389/fdgth.2026.1770903/full)
- An AI OMOP mapping platform (OHDSI Europe 2026 poster) used per-domain confidence thresholds:
  - Drugs: 79% threshold, giving 79.2% auto-accepted.
  - Measurements: 87.5% threshold, giving 81.0% auto-accepted.
  - Conditions: 90.5% threshold, giving 70.5% auto-accepted.
  - The false discovery rate among auto-accepted maps was about 13–15%. The rest went to expert validation.
  - Source: [OHDSI Europe 2026 abstract](https://ohdsi-europe.org/images/symposium-2026/posters/45_abstract.pdf)

**Coverage and error evidence**
- Voluntary institutional LOINC mapping coverage (older, 2010; type/token): ARUP 0.44/0.59, Intermountain 0.78/0.78, Regenstrief 0.79/0.88.
  - Expert re-mapping of a 10% sample used two reviewers (Fleiss kappa 0.92) with disagreements settled by a third expert as gold standard.
  - Reasons codes stayed unmapped: no analyte in LOINC, ambiguous meaning, internal use only, overly specific method, narrative result.
  - Excluding internal-use and narrative codes raised token coverage to 0.79–0.997.
  - Source: [Lin et al. 2010 (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3034110/)
- Correctness of voluntary LOINC mapping (older, 2010): in an 884-test sample, 4 tests were mapped to totally unrelated codes and 36 had at least one axis error. Error causes: human error, granularity mismatch, not knowing what the test means, not knowing LOINC naming rules. — [Lin et al. AMIA 2010](https://ncbi.nlm.nih.gov/pmc/articles/3041457)
- PCORnet (2022):
  - Across 179.5M mapped quantitative results, 3,029 tests, "4.6% mapping error rate." Chemistry error was 0.4% and hematology 7.5%.
  - "About 50% of mapping errors were due to errors in the property part."
  - Errors can be detected automatically through inconsistencies in analyte qualifiers, specimen, property and method. An algorithm cut errors to 0.1%.
  - Earlier published rates were 20–40%.
  - Source: [McDonald et al., JAMIA 2022](https://academic.oup.com/jamia/article-abstract/30/2/301/6809034)
- Name enhancement before mapping raised correct LOINC mapping from 21% to 37% for a trained mapper. Average RELMA candidates fell from 144 to 27 per test (older, 2011). — [JBI 2011](https://www.sciencedirect.com/science/article/pii/S1532046411002188)
- Italy (Friuli-Venezia Giulia, 2025): manual RELMA mapping by physicians with a "dual-review procedure." — [CNR IRIS](https://iris.cnr.it/handle/20.500.14243/541463)

**Equivalence and relationship scales**
- FHIR R4 ConceptMap equivalence codes: relatedto, equivalent, equal, wider, subsumes, narrower, specializes, inexact, unmatched, disjoint. "narrower" and "inexact" SHALL carry a comment. — [HL7 ConceptMap Equivalence VS](https://hl7.org/fhir/extensions/en/ValueSet-concept-map-equivalence.html)
- FHIR R5/R6 ConceptMap relationship codes: related-to | equivalent | source-is-narrower-than-target | source-is-broader-than-target | not-related-to. Invariant cmd-1: a comment SHOULD exist for broader-than or not-related-to unless the map status is draft. — [FHIR ConceptMap definitions](https://build.fhir.org/conceptmap-definitions.html)
- Australian NCTS SNOMED CT-AU Mapping Guidelines v3.0 (2022):
  - Match types: Equivalent, Broader (target broader), Narrower (target narrower), and Not to be mapped.
  - Narrower maps carry "higher clinical safety risk" because they add information the clinician did not specify.
  - "Only match types 1, 2 or 3 are considered suitable" for clinical use.
  - Source: [ADHA Mapping Guidelines](https://www.healthterminologies.gov.au/library/DH_3643_2022_SNOMEDCTAU_MappingGuidelines_v3.0.pdf)
- ISO/TR 12300:2014 defines mapping as "defining a relationship between concepts in one coding system to concepts in another coding system, following a documented rationale, for a given purpose."
  - The WHO-FIC guide recommends QA protocols set at project start (rules, tests, metrics such as cardinality, equivalence and conditionality) and independent "usage validation" by map users against source ground truth with statistically adequate samples. "Usage validation of automated maps should always include human (i.e. manual) validation."
  - Source: [WHO-FIC Terminology Mapping guide](https://cdn.who.int/media/docs/default-source/classification/who-fic-network/whofic_terminology_mapping_guide.pdf)
- ISO/FDIS 21564 (voting began March 2025) defines "quality determinants" for map development, maintenance and precision. Each determinant is measured separately and conformance levels depend on use case. — [ISO/FDIS 21564 sample](https://cdn.standards.iteh.ai/samples/86417/6eba1350dbd1483c90fa5bbe43baf8f5/ISO-FDIS-21564.pdf)

**Payer and HIE audit requirements on mapping**
- The NCQA HEDIS/AMP audit standard IS C2 requires that "nonstandard data models, coding systems and layouts are fully documented" and "data modification, normalization and mapping are appropriate." IS R3 requires "modifications, normalizations and mappings… are documented and valid." A "map" is "a document showing how the… health plan cross-references homegrown codes to codes specified by HEDIS. The map must be complete and accurate." — [IHA/NCQA AMP MY2023 Audit Manual](https://iha.org/wp-content/uploads/2023/10/AMP-MY23-Audit-Manual_Final.pdf)
- NCQA Data Aggregator Validation:
  - Process standards cover "coding integrity, quality assurance and change management, governance."
  - Primary Source Verification checks that the output CCD/FHIR matches source EHR data.
  - Validation takes 12–18 weeks.
  - Downstream processors must "document mapping."
  - Sources: [NCQA DAV page](https://www.ncqa.org/programs/data-and-information-technology/hit-and-data-certification/hedis-compliance-audit-certification/data-aggregator-validation/); [NCQA DAV Health Plan info (Oct 2026)](https://wpcdn.ncqa.org/www-prod/wp-content/uploads/Health-Plan-DAV-Information_Oct-2026_FINAL.pdf)

### Inferences
- Minimum mapping functions:
  - Ingest source dictionaries along with usage frequency and sample values/units.
  - Enrich names, for example by expanding abbreviations and adding specimen and units (this improves accuracy).
  - Generate candidates with confidence and auto-accept above a per-domain threshold. Domain-specific thresholds are needed because of the ~13–15% false discovery rate observed at practical thresholds.
  - Route the rest to a frequency-ordered human queue.
  - Run axis-consistency validators: LOINC property vs result data type and units (UCUM), specimen vs source, method; RxNorm TTY and dose-form consistency; OMOP standard concept and domain.
  - Assign an equivalence rating with a mandatory comment for broader/narrower/inexact.
  - Use explicit "do not map / not relevant" dispositions with reason codes, following the Lin et al. categories.
  - Sample dual review with kappa, and third-party adjudication.
  - Support reuse across sites sharing an EHR vendor.
  - Re-validate after each terminology release.
  - Keep per-decision rationale and provenance sufficient for NCQA DAV/HEDIS audit.

### Gaps
- I found no published inter-rater statistics specific to RxNorm or CPT/HCPCS local charge-code mapping.
- No source specifies how charge-description-master (CDM) items are normalized to CPT/HCPCS at health systems. This is typically revenue-integrity work and is not covered here.
- Regenstrief's own LOINC mapping guide and the SHIELD/LIVD (IVD-to-LOINC) guidance were not fetched in this pass.

---

## 4. Interface terminology (e.g., IMO) and its maintenance

### Takeaway
Interface terminology is a layer of clinician-friendly terms, synonyms and even common misspellings. Each term is attached to a concept and mapped to reference terminologies (SNOMED CT) and classifications (ICD-10-CM, and others). It is maintained by clinician terminologists under a detailed internal editorial policy, through request-driven and proactive term creation, two-author review, automated QA, and impact remediation whenever ICD-10-CM, SNOMED or other standards update.

### Cited Findings
- IMO structure:
  - Concepts and lexicals: "A concept represents a single unit of clinical meaning, while multiple IMO IDs can exist beneath that concept to reflect different ways clinicians may phrase the same idea."
  - Each concept has a "primary 'default' description that follows our strictest editorial requirements," "alternate descriptions," and "flexibility for common misspellings and terminology variations." Example: "acute febrile mucocutaneous lymph node syndrome" with the alternate "Kawasaki disease."
  - Source: [IMO editorial policies article (June 2026)](https://www.imohealth.com/resources/imo-healths-clinical-terminology-policies-and-the-perfectionists-who-maintain-them/)
- IMO editorial policy:
  - It is a "living" framework covering "diagnoses, procedures, medications, surgical terminology, and specialty-specific content areas."
  - It sets rules for "capitalization, punctuation, abbreviations, pluralization, and clinical terminology phrasing."
  - "IMO Health documents nearly every editorial decision."
  - Explicit rules govern "and" versus "or" for patient safety ("We will word something a little bit awkwardly just to make sure the 'and' or the 'or' is crystal clear").
  - Policies minimize "offensive or stigmatizing terminology" while staying compliant with ICD-10-CM.
  - Source: [same](https://www.imohealth.com/resources/imo-healths-clinical-terminology-policies-and-the-perfectionists-who-maintain-them/)
- Terms "must stand on their own." No context can be assumed, so "MS" is ambiguous (multiple sclerosis, mitral stenosis, mass spectroscopy). — [IMO Q&A](https://www.imohealth.com/resources/how-a-new-clinical-term-gets-made-qa-with-a-clinical-terminologist/)
- IMO calls its product "clinical interface terminology (CIT)" and says it "helps physicians 'speak physician'" while driving correct billing codes. — [IMO interview](https://www.imohealth.com/resources/in-my-opinion-talking-clinical-terminology-with-vidhya-sivakumaran/)
- UT Southwestern's Epic used "IMO's proprietary Problem (IT) Terminology, version 2018 R1, corresponding to the SNOMED CT International Edition July 2017 release and… U.S. Edition September 2017." This illustrates interface terminology versions pinned to reference terminology releases (older, 2018). — [Willett et al., ACI 2018 (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6115233/)
- Health Language's equivalent: "Synonym libraries consisting of over one million terms that clinicians prefer to use for documenting encounter diagnoses, problem lists, and history terms with maps to ICD-9, ICD-10, and SNOMED CT." WK consultants also maintain "terms (provider and consumer friendly)." — [WK Language Engine brochure](https://assets.contenthub.wolterskluwer.com/api/public/content/0cb2150aa45a45bcbc81cec3e946b856); [WK posting](https://myjobsny.usnlx.com/albany-ny/content-management-consultant-content-terminology-solutions/C7CC2E1F9EA24A739D5D90A33687BAF8/job/)
- Local interface terminology build (Hospital Italiano, older, ~2006–2007):
  - Local concepts link to SNOMED by "same as," or by "is-a" plus attribute relationships (post-coordination).
  - Of 24,800 concepts, "67%… needed post-coordination."
  - Users can propose new terms from free-text entry.
  - Coverage was measured by the new-term proposal rate: 12% of diagnosis interactions and 30% of procedure interactions.
  - Acceptance rates of proposals were under 40% for diagnoses and 80% for procedures; rejections were invalid or duplicate terms.
  - Source: [Hospital Italiano paper](https://www.hospitalitaliano.org.ar/multimedia/archivos/servicios_attachs/_SHTI129-0765.pdf)

### Inferences
- An automated interface terminology maintainer needs:
  - A concept/lexical data model: concept ID, default description, alternates, misspellings, status, effective dates.
  - An editorial-policy rule engine: style, capitalization, abbreviation lists, the and/or rule, stigmatizing-term lists, no context-dependent acronyms.
  - Duplicate and near-synonym detection.
  - Per-term map slots (SNOMED CT, ICD-10-CM, LOINC, CPT…) with equivalence ratings.
  - A request loop fed by free text and search misses, using proposal rate as a coverage signal.
  - Version pinning to SNOMED and ICD releases, with impact remediation when they change.

### Gaps
- IMO's exact editorial rules, release cadence (commonly understood to be frequent, but not confirmed here) and mapping QA statistics are proprietary and not public.

---

## 5. Value set authoring, stewardship and publication (VSAC, intensional vs extensional, expansion, CQM/CDS binding)

### Takeaway
In VSAC an author drafts a value set definition and a separate steward approves and publishes it. Definitions are extensional (enumerated, single code system), intensional (rule-based over the hierarchy), or grouping (several member value sets). Expansions are computed snapshots against code system versions or an expansion profile. Every definition carries a review status (Active, Experimental, Not Maintained, Deprecated, Retired), a yearly review clock and an audit log. Health systems build "groupers" from SNOMED hierarchies and get them vetted by clinicians.

### Cited Findings
- Roles and flow: "The value set author creates the value set definition… The value set steward reviews, approves, and then publishes." Each publish creates a new "value set definition version." The "Latest" expansion changes when the definition or the code system changes. — [eCQI Resource Center, Value Set Development](https://ecqi.healthit.gov/value-set-information/value-set-development)
- After steward approval, the definition goes to "Ready to Publish." VSAC publishes a "Latest" expansion at midnight ET using the most recent code system versions, and re-expands it automatically when code systems update. Authors can create a "Steward Expansion" pinned to specific code system versions, a date, or an expansion profile. Authoring tabs: Expansion/Publication, Definition, Metadata. — [VSAC Create Value Sets](https://www.nlm.nih.gov/vsac/support/authorguidelines/createvs.html)
- Definitions exist only in the Authoring Tool; expansions are "snapshots-in-time… computed by VSAC using author-specified expansion profiles." Metadata includes name, OID, note, purpose statements, author group and steward group. — [VSAC Definitions and Expansions](https://www.nlm.nih.gov/vsac/support/authorguidelines/definitions-and-expansions.html)
- Value set types:
  - Extensional: "contains codes from only one code system."
  - Intensional: a logical statement such as "include all concepts that are children of a parent concept."
  - Grouping: for CMS eCQMs, members must share the same Quality Data Model category but can come from different code systems, for example CMS71v10 "Wound Care" (ICD-9-CM, ICD-10-CM, SNOMED CT).
  - Best practice: "only currently active codes… unless inactive codes have been intentionally included… to facilitate a look back period."
  - Source: [VSAC Authoring Best Practices](https://www.nlm.nih.gov/vsac/support/authorguidelines/bestpractices.html)
- An expansion profile such as "eCQM Update 2022-05-05" fixes the allowable code system versions and whether inactive concepts are included. Downloads include code, display, code system, OID and version. — [eCQI Resource Center](https://ecqi.healthit.gov/value-set-information/value-set-development)
- Review/maintenance:
  - There are five statuses: Active, Not Maintained, Deprecated, Retired, Experimental.
  - The review clock is one year. After that, monthly reminders run for up to 5 months; if nothing happens, the value set is auto-marked "Not Maintained" about 18 months after the last review.
  - "Mark as Reviewed" resets the clock. A new definition version requires steward approval.
  - eCQM definitions must be reviewed annually, but their published expansions stay "Active."
  - Deprecating the latest version cascades to prior versions.
  - Source: [VSAC Value Set Status](https://www.nlm.nih.gov/vsac/support/authorguidelines/valuesetstatus.html)
- The audit log records Data Context (Definition/Expansion/Metadata), Operation (for example "Approved a proposed definition"), Updated Date, Updated By and Notes. — [VSAC Audit Log](https://www.nlm.nih.gov/vsac/support/authorguidelines/auditlog.html)
- Convert-to-Intensional keeps the OID, is irreversible, archives prior extensional definitions, and requires the author to write the clauses. — [VSAC Convert to Intensional](https://www.nlm.nih.gov/vsac/support/authorguidelines/convert-to-intensional.html)
- CMS updates eCQM value sets annually through program releases. — [VSAC Search](https://www.nlm.nih.gov/vsac/support/usingvsac/searchvsac.html)
- Health system grouper practice (UT Southwestern/Epic, 2018):
  - 125 "standard" SNOMED CT diagnosis value sets were built from hierarchies combined with Boolean logic. The median number of hierarchies needed was 2.
  - Each value set yielded a median of 22 ICD codes and 155 clinician-selectable terms.
  - Clinician vetting used targeted inclusion/exclusion questions, for example whether "gestational diabetes" belongs under diabetes mellitus.
  - Vetted groupers get the suffix "(Standard)" to encourage reuse across CDS, registries and reporting.
  - Source: [Willett et al., ACI 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC6115233/)
- Vendor value set content:
  - Health Language: "Code groups and value sets to support quality measures, population cohorts, and decision-support rules." Its content includes HEDIS value sets. — [WK Language Engine](https://assets.contenthub.wolterskluwer.com/api/public/content/0cb2150aa45a45bcbc81cec3e946b856); [WK FAQ](https://www.wolterskluwer.com/en/solutions/health-language/data-quality/data-quality-faqs)
  - WK maintains "Sensitivity content" value sets, i.e., codes for sensitive-data segmentation. — [WK posting](https://myjobsny.usnlx.com/albany-ny/content-management-consultant-content-terminology-solutions/C7CC2E1F9EA24A739D5D90A33687BAF8/job/)

### Inferences
- Required value set functions:
  - Author/steward separation.
  - Definition types (extensional, intensional with ECL or hierarchy rules, grouping).
  - An expansion engine with expansion profiles and version pinning.
  - An inactive-code policy for look-back periods.
  - Metadata: purpose statements (clinical focus, data element scope, inclusion and exclusion criteria), OID/URL, author and steward groups.
  - Review status lifecycle with an annual review clock and reminders.
  - Diffs between expansions across code system releases.
  - An audit log.
  - Binding registry: which eCQM, CDS rule, registry or report uses which value set and version.
  - Clinician vetting questionnaires generated from hierarchy branch points.

### Gaps
- I did not retrieve the VSAC purpose-statement field definitions or the full annual eCQM value set update timeline (dates and Federal Register alignment).
- I did not retrieve the NCQA HEDIS Value Set Directory publication process.

---

## 6. KPIs/metrics tracked by terminology teams

### Takeaway
The metrics that appear in practice are:
- Mapping coverage, by concept type and by data volume ("token").
- Unmapped/orphan count and age.
- Median time-to-disposition and change requests closed within the service target.
- Auto-map/auto-accept rate and the false discovery rate of auto-accepted maps.
- Error rate from sample audits.
- Inter-rater agreement.
- Throughput (terms per hour or session).
- Terminology currency (systems on the current release).
- Downstream rejection counts (for example, submissions rejected for unmapped values).

Formal published benchmarks are scarce. Most numbers come from studies and SOWs.

### Cited Findings
- Coverage type/token ratios before and after expert review (0.44–0.79 → 0.63–0.88 by type), and coverage after excluding codes that should not be mapped (token up to 0.997). — [Lin et al. 2010](https://pmc.ncbi.nlm.nih.gov/articles/PMC3034110/)
- "30-day median orphan time-to-disposition" as a contractual SOW metric. Concept-map releases need terminologist approval. "Mapping quality reports" are produced in SQL. — [HK Tech posting](https://www.simplyhired.com/job/fXAaXaHoKInQX2xvxVTTunm4YLjtBUifleFdMzdVDDTa4lK-uEvz5A)
- UK trust reference-data measures (consultancy template), reported quarterly to the data governance group:
  - "Ownership coverage."
  - "Terminology currency": systems within the target currency for dm+d and SNOMED CT.
  - "Mapping completeness."
  - "Submission rejections" (national submission records rejected for invalid or unmapped values).
  - "Change throughput" (change requests closed within service target).
  - "Definition coverage."
  - Source: [Agile Health Informatics](https://agilehealthinformatics.com/resources/data-management/trust-reference-data-strategy/)
- Error rate weighted and unweighted by volume and by LOINC class (4.6% overall; chemistry 0.4%, hematology 7.5%), with error attribution by LOINC axis. — [McDonald et al. 2022](https://academic.oup.com/jamia/article-abstract/30/2/301/6809034)
- Precision, recall, F-measure and Cohen's kappa on validation samples, plus mapping speed (60 terms/hour). — [Zunner et al. 2012](https://doi.org/10.1136/amiajnl-2012-001063)
- Per-session metrics: mapped, skipped, not relevant, needing data analysis, difficult, top-1/top-5 accuracy. — [ArcMAP 2026](https://www.frontiersin.org/journals/digital-health/articles/10.3389/fdgth.2026.1770903/full)
- Auto-accept percentage, manual-validation percentage, false discovery rate, Recall@k and MRR, per domain. — [OHDSI Europe 2026](https://ohdsi-europe.org/images/symposium-2026/posters/45_abstract.pdf)
- Map Manager dashboards show "breakdown of auto-mapping match specificity," process status and "when maps have been completed and published." — [WK Map Manager](https://assets.contenthub.wolterskluwer.com/api/public/content/d4c475e8575e420e8dff81265047a3f6)
- Productivity reporting: IMO managers handle "departmental reporting related to productivity and contribution." FDB staff must "meet applicable deadlines, accuracy and productivity standards." — [IMO Manager](https://builtin.com/job/manager-health-informatics-engineering/6628217); [FDB posting](https://job-boards.greenhouse.io/hearst/jobs/4396935009)
- Mapping time reduction of 33% after tooling (older 3M HDD). — [PMC1560556](https://pmc.ncbi.nlm.nih.gov/articles/PMC1560556/)
- Interface terminology coverage via new-term proposal rate (12%/30%) and proposal acceptance rate. — [Hospital Italiano](https://www.hospitalitaliano.org.ar/multimedia/archivos/servicios_attachs/_SHTI129-0765.pdf)
- VSAC operational signals: value sets "Due for Review," Last Reviewed date, Not Maintained status. — [VSAC status](https://www.nlm.nih.gov/vsac/support/authorguidelines/valuesetstatus.html)
- Percent agreement between two independent mappers, recorded as a reliability metric. — [BMC MIDM 2026](https://link.springer.com/article/10.1186/s12911-026-03595-x)

### Inferences
- A KPI layer for an Auto Terminologist should compute, per domain and per source system:
  - Type and token coverage.
  - Unmapped backlog count and age distribution.
  - Median and p90 time-to-disposition.
  - Auto-accept rate and audited false discovery rate.
  - Sample error rate by axis.
  - Kappa or percent agreement between AI and human, and between humans.
  - Rework rate (maps changed after release).
  - Release currency lag (days behind the latest SNOMED/LOINC/RxNorm/ICD release).
  - Value sets overdue for review.
  - Request SLA compliance.
  - Downstream failures (for example, CQM, HEDIS or FHIR validation errors due to unmapped or invalid codes).

### Gaps
- I found no industry benchmark survey (AHIMA, AMIA or HIMSS) giving standard target values for terminology team KPIs.
- Vendor-internal KPI targets (IMO, Health Language) are not public.

---

## 7. Tools used

### Takeaway
Practitioners combine:
- SDO browsers/editors: SNOMED browser and Authoring Platform on Snowstorm, RELMA/SearchLOINC, RxNav, UMLS, Athena.
- Terminology servers: Ontoserver, Snowstorm, Health Language Language Engine/Data Quality Workbench, Oracle ETS, Symedical.
- Mapping tools: Usagi, RELMA auto-mapper, Map Manager, internal Excel/SQL tools.
- Governance tooling: VSAC Authoring Tool, Jira/Confluence, Salesforce for customer tickets.
- Analytics: SQL, Python, Clarity/Caboodle.
- Semantic tooling: OWL classifiers, ECL.

### Cited Findings
- SNOMED Authoring Platform: author, review, classify, validate and promote content, with "task rebase" and "project rebase." Tasks map to Jira tickets and branches on Snowstorm (AP 6). — [SNOMED AP intro](https://docs.snomed.org/snomed-ct-user-guides/authoring-user-guide/introduction); [AP project](https://docs.snomed.org/snomed-ct-user-guides/authoring-user-guide/how-to/dashboard/create-a-new-project)
- Ontoserver and the Shrimp browser with ECL; SNOMED CT Implementation and Data Analyst courses; Python over NHS England SNOMED release files to generate ICD/OPCS maps for Epic import; SQL on Epic Clarity/Caboodle; CogStack/MiADE NLP. — [UCLH JD](https://www.healthjobsuk.com/documents?vdoc=10149943)
- OHDSI Usagi, Athena vocabulary downloads, UMLS Metathesaurus; OMOP vocabulary tables (concept, concept_relationship, concept_ancestor, source_to_concept_map); FHIR CodeSystem, ValueSet and ConceptMap. — [HK Tech posting](https://www.simplyhired.com/job/fXAaXaHoKInQX2xvxVTTunm4YLjtBUifleFdMzdVDDTa4lK-uEvz5A)
- RELMA with Lab Auto Mapper and configurable search limits (units, exclusion of MS terms, trial terms…). — [JBI 2011](https://www.sciencedirect.com/science/article/pii/S1532046411002188); [Zunner 2012](https://doi.org/10.1136/amiajnl-2012-001063)
- "SNOMED CT Browser, UMLS Metathesaurus, LOINC, RxNorm Navigator [RxNav], mapping tools, and terminology servers." — [Lead Terminologist](https://www.getclera.com/jobs/customer-value-partners/lead-terminologist-dezd506ujvvo)
- KP: "SNOMED CT Browser, SNOMED CT Authoring Platform, or terminology servers"; Epic Chronicles/EMFI knowledge (older CMT Modeler post). — [KP posting](https://www.kaiserpermanentejobs.org/en/job/greenwood-village/it-consultant-iv-solutions-snomed-ct-clinical-coding-epic-ehr-informatics/641/95881732864); [KP CMT Modeler (LinkedIn)](https://www.linkedin.com/jobs/view/189439723)
- Health Language:
  - Data Quality Workbench: a terminology server and reference data management platform with 100+ code systems, local authoring, version control, audit trails, role-based approval and AI map suggestions.
  - Language Engine: 150+ terminologies; Web Services; Business Reporting Module; Import/Export.
  - Map Manager.
  - Sources: [WK FAQ](https://www.wolterskluwer.com/en/solutions/health-language/data-quality/data-quality-faqs); [Language Engine](https://assets.contenthub.wolterskluwer.com/api/public/content/0cb2150aa45a45bcbc81cec3e946b856); [Map Manager](https://assets.contenthub.wolterskluwer.com/api/public/content/d4c475e8575e420e8dff81265047a3f6); [RDM Services](https://assets.contenthub.wolterskluwer.com/api/public/content/2528fa816b7c471ebbd04f4ecd5d642f)
- Oracle Enterprise Terminology Services (HDR): coding schemes and versions; "core" terminologies (SNOMED, LOINC, FDB, HL7) loaded via loaders with integrity checks; user-defined editable terminologies; concept lists; cross maps aggregated into map sets with broader-than, narrower-than and clinical-to-administrative relationships. — [Oracle ETS docs](https://docs.oracle.com/en/industries/health-sciences/healthcare-data-repository/8.1.3/implementation-guide/enterprise-terminology-services.html)
- FDB internal tools: Apollo (editorial system, with daily reports), OnBase (document processing), Salesforce (customer inquiries), Flyspeed/SQLyog (SQL analysis). — [FDB Clinical Pharmacist](https://job-boards.greenhouse.io/hearst/jobs/4396935009); [FDB Pharmacy Informatics Specialist](https://www.zing.com/jobdetails?jobIdHash=4e3a9a7c8ec3027b9733960296ee079b)
- IMO: "complex technical tools designed by IMO software teams," SQL, Jira and Confluence. — [IMO posting](https://builtin.com/job/clinical-terminologist/7348672); [IMO Manager](https://builtin.com/job/manager-health-informatics-engineering/6628217)
- VSAC Authoring Tool, with UMLS account sign-in. — [VSAC Create Value Sets](https://www.nlm.nih.gov/vsac/support/authorguidelines/createvs.html)
- OWL Toolkit classification to detect modeling errors in new SNOMED concepts. — [BMC MIDM 2026](https://link.springer.com/article/10.1186/s12911-026-03595-x)
- Clinical Architecture Symedical and Pivot. — [Clinical Architecture posting](https://job-boards.greenhouse.io/clinicalarchitecture/jobs/5210183007)
- HIE/DAV conformance "schematrons" to automate error reduction before NCQA validation. — [J2 Interactive (2025)](https://www.j2interactive.com/blog/2025/04/ncqa-dav-best-practices/)

### Inferences
- **Consolidated Auto Terminologist function inventory** (synthesized from §1–7):
  1. Release ingestion: monitor and download SNOMED (monthly International; US Mar/Sep), LOINC (semiannual), RxNorm (weekly/monthly), ICD-10-CM (Oct and Apr), CPT (Jan, plus quarterly PLA/Cat III), HCPCS (quarterly), CVX and UCUM. Validate the files, then compute deltas covering new, retired, moved and changed concepts.
  2. Impact analysis: for each delta, find affected local maps, interface terms, value sets/groupers, CDS rules, measures and payer policies. Open remediation tasks.
  3. Request intake: a typed request form with a duplicate/synonym check against existing content and a CRS-style state machine (clarification timeout, reject reasons, appeal).
  4. Term authoring: draft descriptions under an editorial rule engine, assign IDs, run lint checks (whitespace, capitalization, ambiguous acronyms, and/or, stigmatizing language).
  5. Source-dictionary ingestion and profiling: local codes plus names, units, specimens, result types, frequencies and sample values.
  6. Candidate generation and ranking: lexical, embedding/LLM, hierarchy, NDC→RxNorm deterministic links, LOINC axis parsing. Each candidate gets confidence, an equivalence rating and a rationale.
  7. Auto-accept, review or reject routing with per-domain thresholds; frequency-ordered work queues; skip and escalate.
  8. Validators: LOINC axis vs units/data type (UCUM); OMOP standard concept and domain; RxNorm TTY and dose form; active-code checks; cardinality; comments required for broader/narrower maps.
  9. Dual review: second-reviewer assignment, kappa and percent-agreement tracking, adjudication queue, committee agenda generation for hard cases.
  10. Value set lifecycle: extensional, intensional (ECL/hierarchy) and grouping definitions; expansion profiles; author/steward approval; review clock; status (Active, Experimental, Not Maintained, Deprecated, Retired); expansion diffs; binding registry.
  11. Release management: versioned packages (full and delta), effective dates, freeze windows, sign-off by the credentialed approver of record, publication as FHIR CodeSystem/ValueSet/ConceptMap and flat files.
  12. Audit and provenance: who/what/when/why per change; reproducible decision rationale; rollback. Must meet SOX, NCQA DAV and HEDIS audit expectations.
  13. Outbound SDO requests: draft LOINC, SNOMED CRS and RxNorm requests; track them through about 125-day and longer turnarounds; swap local placeholders for the official codes when published.
  14. Support and education: answer customer and clinician questions, write mapping conventions, SOPs and training material.
  15. KPI dashboard: the metrics in §6.

### Gaps
- No source gave market-share or usage frequency of these tools among US terminology teams.
- LOINC's newer web-based mapping tooling, Regenstrief's current RELMA status, and NLM's newer VSAC/RxNav API capabilities in 2025–2026 were not verified in this pass.
- The CPT annual cycle and PLA/Category III quarterly cadence stated in item 1 come from general domain knowledge, not from a source fetched here. Treat them as needing verification.
