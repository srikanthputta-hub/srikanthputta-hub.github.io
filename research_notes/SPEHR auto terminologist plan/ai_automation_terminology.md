# AI / NLP / LLM Automation of Clinical Terminology Work (state of the art, as of late 2026)

> Research method note: run 2026-12-03. Direct page fetches to pmc.ncbi.nlm.nih.gov, ncbi.nlm.nih.gov, nature.com and medrxiv.org were blocked by this session's network allowlist, so several findings below come from search-engine abstracts and snippets rather than full-text reads. Where a figure comes from a snippet, the exact wording should be checked against the paper before it is quoted in a final deliverable. Blogs, personal GitHub repos and vendor marketing are marked as such.

## Q1. What accuracy have LLMs and specialized models achieved on mapping free text or local codes to SNOMED CT, LOINC, RxNorm and ICD-10-CM?

### Takeaway
LLMs used alone, generating codes from memory, are unreliable. The NEJM AI 2024 Mount Sinai study found GPT-4 exactly matched only 33.9% of ICD-10-CM codes. When the LLM instead picks from candidates retrieved from the terminology, accuracy rises sharply: about 72–93% for SNOMED CT data-lake mapping, 81–90% for agentic LOINC mapping, and about 86% for symptom-to-ICD-10-CM mapping with a local LLM. Free-text entity linking benchmarks (the SNOMED CT challenge, MedMentions) remain hard, with top scores well below "auto-accept" quality.

### Cited Findings

**ICD-10-CM / ICD coding**
- NEJM AI 2024 (Soroush, Glicksberg et al., Mount Sinai), "Large Language Models Are Poor Medical Coders". Models were given official code descriptions and asked to produce the code. GPT-4 had the highest exact-match rate: ICD-9-CM 45.9%, ICD-10-CM 33.9%, CPT 49.8%. Among its wrong answers, GPT-4 produced the most "equivalent" codes (ICD-9-CM 7.0%, ICD-10-CM 10.9%). All models tested were below 50%. — [Mahidol journal-club copy of paper](https://www.rama.mahidol.ac.th/ceb/sites/default/files/public/pdf/journal_club/2025/LLMs%20Are%20Poor%20Medical%20Coders.pdf); [Mount Sinai press release](https://mountsinai.org/about/newsroom/2024/despite-ai-advancements-human-oversight-remains-essential)
- An earlier preprint from the same group (2023, a different design) reported that only 13% (GPT-4) and 10% (GPT-3.5) of generated ICD-10-CM codes were exact matches. **Older result (2023).** — [medRxiv 2023.07.07.23292391](https://medrxiv.org/content/10.1101/2023.07.07.23292391v2.full.pdf+html)
- Mount Sinai, retrieval-augmented ED coding (Klang et al., medRxiv Oct 2024, indexed in PubMed): 500 emergency department visits. RAG raised exact match with provider-assigned codes for small open models, from 0.8% to 17.6% for Qwen-2-7B and from 7.2% to 26.4% for Gemma-2-9b-it. Physician reviewers judged RAG-LLM codes more accurate and more specific than provider-assigned codes. Low exact match does not mean the codes were wrong: provider codes were often less specific. — [medRxiv 2024.10.15.24315526](https://www.medrxiv.org/content/10.1101/2024.10.15.24315526v1); [PubMed 39484238](https://pubmed.ncbi.nlm.nih.gov/39484238/)
- "Retrieve-rank" study (single-term conditions): the retrieve-rank system identified ICD-10-CM codes for 100 of 100 sampled conditions, versus 6% for vanilla GPT-3.5-turbo. This was a narrow benchmark of single-term conditions, not full notes. — [ResearchGate: Enhancing the Accuracy of LLMs in Medical Coding through Retrieval-Based Approaches](https://www.researchgate.net/publication/403545067_Enhancing_the_Accuracy_of_Large_Language_Models_in_Medical_Coding_through_Retrieval-Based_Approaches)
- Scientific Reports 2026: a retrieval-augmented *local* LLM (built on GPT-OSS-120B) mapped clinical signs and symptoms to ICD-10-CM with 85.87% accuracy (95% CI 82.58–89.02). — [Nature Sci Rep s41598-026-74513-4](https://www.nature.com/articles/s41598-026-74513-4)
- Embedding-model comparison for ICD-10-CM code mapping (medRxiv July 2024). This is a source on which embedding retriever to use. I could not read the full text. — [medRxiv 2024.07.02.24309849](https://www.medrxiv.org/content/10.1101/2024.07.02.24309849.full.pdf)
- Generalist embedding models beat specialized clinical embedding models on short-context clinical semantic search, which is relevant to choosing a retriever for short local terms. — [arXiv 2401.01943](https://arxiv.org/pdf/2401.01943)
- A 2026 arXiv paper cautions that retrieval gains are task-dependent and do not carry over evenly across coding scenarios. — [arXiv 2603.23515](https://arxiv.org/pdf/2603.23515)

**LOINC (local lab codes)**
- LabBridge (PMC, methodological study, around 2026): an agentic LLM framework reached 81–90% LOINC mapping accuracy across 5 LLMs on Chinese and English datasets. It beat both vector-only and plain RAG baselines. The metric was the share of local test names linked to the correct LOINC code. — [PMC13494520](https://pmc.ncbi.nlm.nih.gov/articles/PMC13494520/)
- Japanese in-house codes (PubMed 40502252, around 2025): a machine-learning model that maps using test *result values*, not test names, reached at least 70% accuracy for 80.4% of the targeted analytes. This is useful when local names are uninformative. — [PubMed 40502252](https://pubmed.ncbi.nlm.nih.gov/40502252/)
- Agentic mapping of 151 German lab tests: reported Top-1 85.4% and Top-5 98.0% on local hardware. **This is only reported second-hand in a blog post; I did not verify the original paper.** — [Clint Johnson blog](https://www.clint-johnson.com/articles/llm-loinc-mapping-local-lab-codes)
- Single-author local-LLM benchmark against a published expert LOINC mapping (72 SHIP study variables). Plain text matching found the expert's code in its top 5 for 75% of variables. Rewriting the label with the LLM first made this worse (58%), and adding LLM candidates to text matching raised it only to 77%. **Personal GitHub project, not peer reviewed.** — [GitHub epi-nut/loincmapr](https://github.com/epi-nut/loincmapr)
- FHIRFlow (development set of 40 codes): an LLM layer that picks from LOINC search candidates or abstains got 65% exact-correct, versus 17.5% for a rule baseline and 7.5% for plain search. **Personal GitHub project.** — [GitHub FHIRFlow](https://github.com/Naramkeshav59/FHIRFlow)
- Older non-LLM baseline: automated LOINC mapping with noisy labels in a national (VA) EHR database. **Pre-2023.** — [Semantic Scholar: Parr et al.](https://www.semanticscholar.org/paper/Automated-mapping-of-laboratory-tests-to-LOINC-in-a-Parr-Shotwell/4d46798280d9d29e56af67ddbbb1268dbf4ba9e8)

**SNOMED CT**
- Hospital clinical data lake mapped to SNOMED CT (PubMed 42174962): embedding retrieval followed by LLM disambiguation consistently beat retrieval-only baselines. Strict accuracy was 92.8% for organism concepts and 72.1% for clinical assessments. — [PubMed 42174962](https://pubmed.ncbi.nlm.nih.gov/42174962/)
- German clinical expressions normalized to SNOMED CT (PubMed 42752477): adding LLM reranking to embedding retrieval raised Recall@1 from 0.681 to 0.771. The hybrid beat a standalone LLM. — [PubMed 42752477](https://pubmed.ncbi.nlm.nih.gov/42752477/)
- SNOMED CT Entity Linking Challenge (DrivenData / SNOMED International, roughly Dec 2023 to Mar 2024; sources differ on dates; JAMIA 2025 paper): 272 MIMIC-IV-Note discharge notes, scored by class-macro character IoU. The winning solutions were a dictionary-based method, an encoder-based method and a decoder (LLM)-based method. The authors concluded that "the data itself is more important to successful entity linking than the approach used". The winners' blog said the dictionary approach looked more promising given the small amount of annotated data. — [JAMIA 32(9):1397](https://academic.oup.com/jamia/article/32/9/1397/8199759); [DrivenData winners blog](https://blog.drivendata.org/blog/snomed-ct-entity-linking-challenge-winners); [SNOMED International news](https://www.snomed.org/news/new-paper-published-in-jamia-explores-results-of-snomed-ct-entity-linking-challenge-)
- SNO-PI (arXiv preprint, 2026): reports macro character IoU of 0.5387, versus 0.4582 for the organisers' reference system based on the 2024 winner, an 18% relative gain. **Self-reported preprint.** Even the best systems are around 0.5 IoU on free-text discharge notes. — [arXiv 2610.26425](https://arxiv.org/pdf/2610.26425)
- A masked-concept SNOMED CT recommendation benchmark (built on challenge v1.2.1) found its retrieval-augmented hybrid ranked *worse* than a strong sparse TF-IDF baseline. It did not test a generative LLM. — [arXiv 2609.17855](https://arxiv.org/html/2609.17855)
- Hierarchical retrieval for out-of-vocabulary queries over SNOMED CT (arXiv 2511.16698) and hybrid lexical-semantic retrieval over SNOMED CT for data entry (medRxiv 2026). These are relevant to the "no exact concept exists, map to a parent" case. — [arXiv 2511.16698](https://arxiv.org/pdf/2511.16698); [medRxiv 2026.09.10.26362796](https://www.medrxiv.org/content/10.64898/2026.09.10.26362796v1.full)

**General biomedical entity linking (MedMentions, UMLS)**
- SapBERT's originally reported MedMentions scores reflect an "oracle" metric. Under the original metric it scores 37.6 on full MedMentions and 44.2 on st21pv (per the KRISSBERT results table). **2022 result.** — [KRISSBERT, ACL Findings EMNLP 2022](https://aclanthology.org/2022.findings-emnlp.61.pdf)
- A fine-tuning-free LLM linker (2026, Stud Health Technol Inform) reached 56% accuracy on MedMentions. It beat string matching but trailed supervised methods. Its comparison table cites SapBERT at 0.700 and a rule-plus-GPT-4 system (BioLinkerAI-GPT4) at 0.813, but those figures are taken from other papers and are not head-to-head. — [SHTI251402](https://journals.sagepub.com/doi/10.3233/SHTI251402)
- BioASQ 2025: SapBERT-XLMR-large trained with MedMentions data reached 0.6370 Acc@1 on the English track. — [arXiv 2509.09725](https://arxiv.org/pdf/2509.09725)
- BioELX (2026): alias-based retrieval plus LLM ranking improved retrieval from 50.3 to 53.3 over a SapBERT multi retriever without MedMentions training data. Fully supervised systems remain stronger. — [arXiv 2605.27380](https://arxiv.org/html/2605.27380v1)

**Ontology / data-element mapping**
- MapperGPT (2023): GPT-4 gave the best mapping results, but the authors advised against it where simpler lexical methods suffice because of cost. Naive lexical recall was about 88%. **Older (2023).** — [arXiv 2310.03666](https://arxiv.org/pdf/2310.03666)
- CDE-Mapper (2025): retrieval-augmented LMs link clinical data elements to controlled vocabularies, compared against PromptLink and BioBERT baselines. — [arXiv 2505.04365](https://arxiv.org/pdf/2505.04365)

**RxNorm**
- I found no 2024–2026 peer-reviewed LLM accuracy benchmark specific to RxNorm mapping. See Gaps.

### Inferences
- The consistent pattern across ICD, LOINC and SNOMED is: **retrieve candidates from the real terminology, then let the LLM choose, never let it generate codes freely.** Free generation gives roughly 6–34% exact match. Retrieval plus LLM selection gives roughly 65–93%, depending on domain and dataset.
- Exact match against human "gold" codes understates quality when the human codes are under-specific (Klang 2024). Evaluations for production should use adjudicated reference sets, not raw historical mappings.
- Structured-to-structured mapping (local lab code to LOINC, local term to SNOMED) reaches higher accuracy than free-text entity linking (about 0.5 IoU on the SNOMED challenge). The SPEHR use case, mapping local codes and value sets, sits on the easier side.
- Top-5 recall (about 98% in one LOINC report) is much higher than Top-1 (about 85%). That argues for presenting a short ranked list to a terminologist rather than forcing a single auto-answer.

### Gaps
- No full-text access to LabBridge, the Sci Rep 2026 paper, the Klang RAG paper or the JAMIA challenge paper in this session. Per-model breakdowns, top team scores and error taxonomies were not retrieved.
- No RxNorm-specific LLM benchmark found. No head-to-head of GPT-4o / Claude / Gemini / Med-PaLM on the same terminology-mapping task found. I found no Claude- or Med-PaLM-specific terminology-mapping study in this session.
- n2c2 / MIMIC ICD-coding leaderboard numbers (e.g., PLM-ICD micro-F1 on MIMIC-IV) were not retrieved.

## Q2. Which architectures work best?

### Takeaway
The best-performing 2025–2026 systems are hybrids. A lexical plus dense (SapBERT or generalist embedding) retriever over the current terminology release produces candidates. An LLM reranks or selects them, ideally with an explicit "none / abstain" option. Constrained decoding (prefix tries over valid codes) or post-hoc validation guarantees outputs are real codes. Agentic or multi-agent designs (coder, reviewer, adjuster) and knowledge-graph navigation of the code hierarchy are the newest direction. Dictionary-based tools remain competitive when labeled data is scarce.

### Cited Findings
- Retrieval plus LLM reranking beats retrieval alone and LLM alone for SNOMED CT normalization (Recall@1 0.681 to 0.771). — [PubMed 42752477](https://pubmed.ncbi.nlm.nih.gov/42752477/)
- Embedding retrieval plus LLM disambiguation beats retrieval-only for data-lake to SNOMED mapping. — [PubMed 42174962](https://pubmed.ncbi.nlm.nih.gov/42174962/)
- Agentic LLM (LabBridge) beats both vector-only and plain RAG for LOINC. — [PMC13494520](https://pmc.ncbi.nlm.nih.gov/articles/PMC13494520/)
- "Make the model pick, not remember": LLM-generated names that replaced source labels made search *worse* (59% vs 77% top-5 in one benchmark). The LLM should select among retrieved candidates rather than rewrite inputs. **Blog / personal repo.** — [Clint Johnson blog](https://www.clint-johnson.com/articles/llm-loinc-mapping-local-lab-codes); [GitHub loincmapr](https://github.com/epi-nut/loincmapr)
- Constrained decoding: "Explainable ICD Coding via Entity Linking" decodes over a prefix tree of valid code titles, so every output is a valid ICD-10 code. — [arXiv 2503.20508](https://arxiv.org/html/2503.20508v1)
- SemICD generates "Semantic IDs" under prefix-constrained decoding and maps them back to ICD codes. The authors note constrained decoding guarantees validity but cannot recover from a wrong early branch, which motivates search or backtracking. — [arXiv 2610.19301](https://arxiv.org/pdf/2610.19301)
- RAG-Coding (2026): a training-free agentic method that encodes the ICD-10-CM Tabular List as a knowledge graph and searches roughly 70K codes. Compared with PLM-ICD, which is limited to about 16K codes. — [arXiv 2605.27377](https://arxiv.org/html/2605.27377v2)
- Multi-agent ICD coding (coder, reviewer and adjuster roles) addresses LLM hallucination and the high-recall / low-precision tendency. — [ACM CIKM 2025, 10.1145/3746252.3760894](https://dl.acm.org/doi/abs/10.1145/3746252.3760894); [Exploring LLM Multi-Agents for ICD Coding](https://www.researchgate.net/publication/381666768_Exploring_LLM_Multi-Agents_for_ICD_Coding)
- Post-training (SFT / RL) of generative ICD coders is studied in "Can Post-Training Turn LLMs into Good Medical Coders?" (2026). It finds schema non-compliance drives invalid and hallucinated outputs. — [arXiv 2606.13940](https://arxiv.org/pdf/2606.13940)
- Agentic MCP framework for OMOP concept standardization: retrieves candidate concepts from Athena and produces auditable OMOP mappings under user guidance. A tool-calling (MCP) architecture lets the LLM query the vocabulary instead of recalling it. — [arXiv 2509.03828](https://arxiv.org/pdf/2509.03828)
- The SNOMED CT challenge winners were dictionary-, encoder- and decoder-based, and the "data matters more than approach". Dictionary approaches were favoured with limited annotations. — [JAMIA](https://academic.oup.com/jamia/article/32/9/1397/8199759); [DrivenData](https://blog.drivendata.org/blog/snomed-ct-entity-linking-challenge-winners)
- SapBERT remains a strong dense retriever, especially for chemicals and drugs (Hybrid X-Linker 2024). LLM rerankers on top of it help (BioELX). — [arXiv 2407.06292](https://arxiv.org/pdf/2407.06292); [arXiv 2605.27380](https://arxiv.org/html/2605.27380v1)
- Generalist embedding models beat specialized clinical ones for short-context clinical semantic search, which suits short local term strings. — [arXiv 2401.01943](https://arxiv.org/pdf/2401.01943)
- Using result values or units as features (not just names) helps LOINC mapping when names are poor. — [PubMed 40502252](https://pubmed.ncbi.nlm.nih.gov/40502252/)

### Inferences
- Recommended reference pipeline for an "auto terminologist":
  1. Normalize the input (abbreviation expansion, units, specimen).
  2. Hybrid retrieval: BM25 or lexical plus dense embeddings over the *current* release, top-k about 20–50.
  3. Rule pre-filters, e.g. LOINC axis constraints (component, property, system, scale) or SNOMED semantic tag / hierarchy.
  4. LLM selection with structured output, constrained to candidate IDs, plus a NONE/abstain option and a rationale.
  5. Hard validation that the code exists, is active and is in the target value set or hierarchy.
  6. Confidence and agreement scoring, then routing to auto-accept or review.
- Classic tools fit as cheap first-pass candidate generators or dictionary baselines: MetaMap, cTAKES, QuickUMLS, scispaCy, MedCAT. No 2024–2026 comparative numbers were retrieved for them in this session.

### Gaps
- No retrieved 2024–2026 benchmark comparing MedCAT, cTAKES, QuickUMLS, MetaMap and scispaCy against LLM pipelines on the same data.
- Optimal top-k, reranker model size and ensemble weighting were not quantified in the sources retrieved.

## Q3. What do vendors offer?

### Takeaway
Cloud NLP APIs (AWS Comprehend Medical, Azure Text Analytics for Health, Google Healthcare NL) give out-of-the-box entity linking to ICD-10-CM, RxNorm, SNOMED CT and UMLS, with confidence scores. But they pin older terminology versions (AWS documents ICD-10-CM 2021 and SNOMED CT 2021-03) and disclaim clinical / medical-device use. Terminology vendors (IMO Health, Wolters Kluwer Health Language) sell curated content plus normalization APIs and are adding LLM and MCP access. None publish independent accuracy benchmarks. Autonomous-coding vendors report 82–95% automation rates at about 96–98% accuracy, but these are self-reported.

### Cited Findings
- **AWS Comprehend Medical**: InferICD10CM links conditions to ICD-10-CM (the developer guide cites the **2021** version). InferRxNorm links medications to RxNorm concept IDs. InferSNOMEDCT links to the **2021-03** SNOMED CT version. English only. — [AWS developer guide PDF](https://docs.aws.amazon.com/pdfs/comprehend-medical/latest/dev/compmed-dev.pdf); [AWS welcome page](https://docs.aws.amazon.com/comprehend-medical/latest/dev/comprehendmedical-welcome.html); [AWS features](https://aws.amazon.com/comprehend/medical/features/)
- AWS pricing is per unit of text with no minimums. One third-party proxy lists per-100-character unit prices: InferICD10CM $0.0005, InferRxNorm $0.00025, InferSNOMEDCT $0.0075. **Secondhand; verify on the AWS pricing page.** — [LiteLLM docs](https://docs.litellm.ai/docs/pass_through/comprehend_medical); [AWS Comprehend pricing](https://aws.amazon.com/comprehend/pricing/)
- **Azure AI Language, Text Analytics for Health**: generally available. One API call does NER, relation extraction, entity linking (to UMLS, which covers SNOMED CT, ICD-9/10 and others) and assertion detection (negation, conditionality). Customers must separately license UMLS source vocabularies. Microsoft states it is *not* intended as a medical device or clinical support tool. — [Azure overview](https://learn.microsoft.com/en-us/azure/ai-services/language-service/text-analytics-for-health/overview?tabs=ner); [Transparency note](https://learn.microsoft.com/en-us/legal/cognitive-services/language-service/transparency-note-health); [AI Foundry catalog](https://ai.azure.com/catalog/models/Azure-Language-Text-Analytics-for-Health); [2021 GA announcement](https://techcommunity.microsoft.com/t5/azure-ai/text-analytics-for-health-now-generally-available-unlocks/ba-p/2531955)
- **IMO Health – IMO Precision Normalize**: NLP-based normalization of free text and structured data to standard codes. The NLP came from the 2023 acquisition of Melax Technologies. A companion product manages value sets. Content release notes in late 2026 cite expanded SNOMED CT coverage and 184 mapping updates "to improve Normalize match accuracy", but no measured accuracy. A report on IMO's AI expansion says direct knowledge-graph access via GraphQL and an **MCP server** arrived in April 2026, and that 50+ clinical informaticists and coding experts curate the graph. — [IMO Precision Normalize](https://imohealth.com/imo-precision-normalize); [IMO NLP article](https://www.imohealth.com/ideas/article/imo-precision-normalize-with-nlp-standardize-both-structured-and-unstructured-data/); [New IMO products (value sets)](https://www.imohealth.com/ideas/article/new-imo-products-standardize-free-text-manage-value-sets-and-deliver-problem-list-insights/); [Normalize release notes](https://developer.imohealth.com/api-catalog/imor-precision-normalize-api/normalize-content-updates-release-notes); [Enrichment guide](https://developer.imohealth.com/api-catalog/imor-precision-normalize-api/enrichment-guide)
- **Wolters Kluwer Health Language**: has published on LLMs in lab data and terminology. I did not retrieve its contents. — [WK: Labs and LLMs transforming healthcare informatics](https://www.wolterskluwer.com/en/expert-insights/labs-and-large-language-models-transforming-healthcare-informatics)
- **Autonomous coding vendors** (claims, mostly vendor-authored):
  - Leading platforms: 92–97% accuracy on structured high-volume encounters (ED, outpatient radiology) and 82–90% on complex inpatient. Another site gives 85–96% routine outpatient, 60–78% complex surgical / inpatient. — [CombineHealth guide](https://www.combinehealth.ai/blog/autonomous-medical-coding-guide); [MedicalBillersAndCoders 2026 benchmark](https://www.medicalbillersandcoders.com/blog/can-ai-accurately-perform-medical-billing-coding/)
  - Your Health (deployer) reports 95.5% encounter-level automation after deploying Fathom, with accuracy rising from 96.3% to 98.3%. — [CombineHealth roundup](https://www.combinehealth.ai/blog/autonomous-medical-coding-services-usa)
  - Medmio CodeSight (July 2026): 98.1% E/M exact match and 87.9% verified automation rate at 95% accuracy on 376 held-out charts. — [Medmio case study](https://www.medmio.com/case-studies/codesight-accuracy-benchmark/)
  - Vendors named as handling production volume: Fathom, CodaMetrix, Nym Health, AKASA, Maverick Medical AI. — [CombineHealth roundup](https://www.combinehealth.ai/blog/autonomous-medical-coding-services-usa)
  - Accuracy and automation rate are different metrics. One system reported 98.29% auto-accept precision with an 82.19% autonomous coding rate. — [CombineHealth AI medical coding guide](https://www.combinehealth.ai/blog/ai-medical-coding)

### Inferences
- Cloud NLP APIs are useful as candidate generators, but their pinned 2021-era code sets mean every output must be revalidated against the current release. Their non-medical-device positioning implies the deploying organization owns validation.
- Vendors report "precision of auto-accepted items" and "automation rate" separately. SPEHR should track both: what fraction is auto-accepted, and how accurate that fraction is.
- MCP access to terminology knowledge graphs (IMO 2026; academic OMOP MCP framework) is becoming the integration pattern for LLM agents.

### Gaps
- No product-specific details or accuracy numbers retrieved for Epic (AI-assisted coding or terminology features), Solventum/3M (360 Encompass / CodeAssist), Optum (Enterprise CAC / autonomous coding), Google Cloud Healthcare Natural Language API, or Wolters Kluwer Health Language's AI-assisted mapping. Searches returned none of these. Check their product pages directly.
- No independent validation found for IMO Precision Normalize accuracy.
- Official AWS Comprehend Medical pricing and current supported code-set versions were not confirmed beyond the developer guide (2021 versions may since have been updated).

## Q4. What are the known failure modes and mitigations?

### Takeaway
The main failure modes are:
- Hallucinated or invalid codes
- Wrong specificity (too general, or the wrong child code)
- High recall with low precision (over-coding)
- Outdated terminology versions
- Overconfident self-reported scores
- Missed context such as negation and laterality

The proven mitigations are:
- Candidate-constrained selection or constrained decoding
- Validating each code against the current release
- Explicit abstention
- Calibrated confidence thresholds, not raw LLM self-confidence
- Assertion detection
- Routing uncertain items to human review

### Cited Findings
- Hallucination: ChatGPT invented nonexistent ICD-10 codes in some studies (systematic review of LLM ICD coding, 2025). — [medRxiv 2025.07.30.25330916](https://www.medrxiv.org/content/10.1101/2025.07.30.25330916v1.full.pdf)
- Generative coders often pick the wrong exact code and can output invalid or hallucinated ones, partly because they do not follow the output schema. — [arXiv 2606.13940](https://arxiv.org/pdf/2606.13940)
- LLMs hallucinate key details and produce high-recall, low-precision outputs, which multi-agent reviewer and adjuster roles aim to fix. — [ACM 10.1145/3746252.3760894](https://dl.acm.org/doi/abs/10.1145/3746252.3760894)
- Specificity: GPT-4 often produced "equivalent" but non-identical codes (10.9% of ICD-10-CM misses), a sign of right concept but wrong code granularity. — [NEJM AI paper copy](https://www.rama.mahidol.ac.th/ceb/sites/default/files/public/pdf/journal_club/2025/LLMs%20Are%20Poor%20Medical%20Coders.pdf)
- Conversely, RAG-LLM codes were rated *more* specific than provider codes in ED coding. — [PubMed 39484238](https://pubmed.ncbi.nlm.nih.gov/39484238/)
- Constrained decoding guarantees valid codes but cannot fix a wrong early branch in the hierarchy. — [arXiv 2610.19301](https://arxiv.org/pdf/2610.19301)
- Outdated versions: AWS Comprehend Medical documents ICD-10-CM 2021 and SNOMED CT 2021-03. Any pipeline built on a fixed snapshot will emit retired or missing codes unless revalidated. — [AWS developer guide](https://docs.aws.amazon.com/pdfs/comprehend-medical/latest/dev/compmed-dev.pdf)
- Input rewriting by an LLM degraded retrieval (58–59% vs 75–77% top-5). LLM "normalization" of source labels can lose information. **Personal benchmark.** — [GitHub loincmapr](https://github.com/epi-nut/loincmapr)
- Negation and assertion: Azure Text Analytics for Health includes assertion detection (negation, conditionality, etc.) as a built-in step. — [Azure overview](https://learn.microsoft.com/en-us/azure/ai-services/language-service/text-analytics-for-health/overview?tabs=ner)
- Overconfidence: one practitioner found 42% of all agent errors occurred when the agent reported confidence above 0.90, and advised against relying on a single LLM confidence score. **Practitioner blog, not peer reviewed.** — [daily.dev: HITL confidence thresholds](https://daily.dev/posts/human-in-the-loop-ai-confidence-thresholds-and-risk-matrices-zh6cv3tkk)
- Thresholds must be calibrated on real labeled data, not set arbitrarily. — [myengineeringpath HITL patterns](https://myengineeringpath.dev/genai-engineer/human-in-the-loop/)
- Abstention: an LLM layer allowed to abstain when no candidate fits outperformed rule and search baselines (65% vs 17.5% / 7.5%). **Personal project.** — [GitHub FHIRFlow](https://github.com/Naramkeshav59/FHIRFlow)
- Retrieval gains are task-dependent, so validate per domain (labs vs diagnoses vs meds). — [arXiv 2603.23515](https://arxiv.org/pdf/2603.23515)

### Inferences
- Mandatory guardrail stack:
  - The output code must exist in the current loaded release and be active.
  - Semantic-type, hierarchy and value-set membership checks, e.g. a LOINC result vs an order code, or a SNOMED finding vs a disorder.
  - Laterality and specificity checks against the source string (e.g., "left" must map to a left-sided ICD-10-CM code).
  - Disagreement between the retriever top-1 and the LLM choice, or between two models, should trigger review.
  - Version-drift reprocessing whenever a new release (SNOMED, LOINC, RxNorm, ICD-10-CM fiscal year) is loaded.
- Confidence should come from signals such as retrieval score margin, cross-model / self-consistency agreement and rule checks, calibrated against an adjudicated set. Raw LLM self-reported confidence should not be used.

### Gaps
- No peer-reviewed quantification of laterality-specific or negation-specific error rates for LLM terminology mapping was retrieved.
- No study retrieved that measures error rates caused specifically by terminology version drift.

## Q5. What human-in-the-loop governance patterns are recommended, and what are the FDA/ONC considerations?

### Takeaway
The dominant pattern is a confidence-gated workflow:
- High-confidence, rule-validated mappings are auto-accepted with an audit trail.
- Everything else goes to a review queue sized to reviewer capacity.
- Disagreements feed back into the reference set.

The confidence threshold is itself a governed risk-acceptance decision. On the regulatory side, terminology mapping and coding back-office tools are generally outside FDA device oversight. FDA's January 2026 CDS guidance update is about HCP-facing CDS and is silent on AI. ONC's HTI-1 predictive-DSI transparency requirements ("model cards") were removed by HTI-5 (final rule, October 2026), so governance is now largely self-imposed.

### Cited Findings
- The operating confidence threshold works as a risk-acceptance or delegation boundary and should be set and governed deliberately. Cases below it go to human review; cases above it are executed by the AI with an audit trail. — [Research Square rs-11227072](https://www.researchsquare.com/article/rs-11227072/v1?redirect=%2Farticle%2Frs-11227072)
- Review capacity limits the routing rate. If reviewers can handle 100 items/day and the system produces 1,000, at most 10% can be routed. — [myengineeringpath HITL patterns](https://myengineeringpath.dev/genai-engineer/human-in-the-loop/)
- Ontology-building with LLMs: high-confidence predictions were accepted automatically and ambiguous cases flagged for expert review. In disagreement analysis, the LLM was right in the cases examined. The process was iterative, improving both the model and the training data. — [arXiv 2506.08422](https://arxiv.org/pdf/2506.08422)
- OMOP agentic MCP framework: aims for auditable mappings produced under user guidance. It frames LLM opacity and the high stakes of wrong clinical-term mapping as the core risks. — [arXiv 2509.03828](https://arxiv.org/pdf/2509.03828)
- Mount Sinai's NEJM AI authors concluded that human oversight remains essential. — [Mount Sinai press release](https://mountsinai.org/about/newsroom/2024/despite-ai-advancements-human-oversight-remains-essential)
- Autonomous-coding production metric pairing: auto-accept precision (e.g., 98.29%) is reported alongside autonomous coding rate (e.g., 82.19%). — [CombineHealth guide](https://www.combinehealth.ai/blog/ai-medical-coding)
- **FDA**: revised CDS software guidance issued Jan 6, 2026 and reissued Jan 29, 2026, superseding the Jan 6 version. It covers HCP-facing CDS. Commentators note it is silent on AI despite FDA's framing, and it removed the reading that non-time-critical software is automatically excluded from criterion 3. Law-firm commentary (Cooley) highlights automation bias. — [FDA guidance page](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software); [Covington](https://www.cov.com/en/news-and-insights/insights/2026/01/5-key-takeaways-from-fdas-revised-clinical-decision-support-cds-software-guidance); [Arnold & Porter](https://www.arnoldporter.com/en/perspectives/advisories/2026/01/fda-cuts-red-tape-on-clinical-decision-support-software); [Cooley](https://www.cooley.com/news/insight/2026/2026-01-20-automation-bias-and-clinical-practice-fda-makes-incremental-updates-to-clinical-decision-support-software-guidance)
- Cloud vendors disclaim device use. Azure states Text Analytics for Health is not intended as a medical device or clinical support tool. — [Azure transparency note](https://learn.microsoft.com/en-us/legal/cognitive-services/language-service/transparency-note-health)
- **ONC HTI-1** (final Dec 2023) added DSI source attributes: 13 for evidence-based DSIs and 31 for predictive DSIs, plus risk-management and maintenance expectations. — [HTI-1 DSI fact sheet](https://www.healthit.gov/sites/default/files/page/2023-12/HTI-1_DSI_fact%20sheet_508.pdf); [ONC DSI criterion](https://www.healthit.gov/condition-ccg/decision-support-interventions)
- **ONC HTI-5** (final rule, around Oct 26–28, 2026; proposed Dec 29, 2025) removes the § 170.315(b)(11)(iv)–(v) source-attribute and related transparency and risk-management requirements, the "model cards". **Law-firm and trade-press summaries; verify against the Federal Register text.** — [Akin Gump](https://www.akingump.com/en/insights/ai-law-and-regulation-tracker/onc-issues-hti-5-final-rule-removing-model-card-and-risk-management-requirements-for-predictive-decision-support-interventions); [HIT Consultant](https://hitconsultant.net/2026/10/26/hhs-onc-finalizes-hti-5-deregulatory-rule-unleash-prosperity-health-it-certification/)

### Inferences
- Recommended governance pattern for SPEHR's Auto Terminologist:
  1. Tiered routing: (a) auto-accept when a deterministic or exact match exists, or when calibrated confidence ≥ threshold and all validators pass; (b) single-reviewer queue for mid-confidence; (c) dual review or steward sign-off for low-confidence items and for high-risk domains (allergies, meds, lab result codes that drive CDS alerts).
  2. Immutable audit log: input, candidates, model and version, prompt version, terminology release, chosen code, confidence, reviewer and decision.
  3. Ongoing random sampling audits of *auto-accepted* items, e.g. a fixed percentage per release, to estimate real precision.
  4. Drift monitoring: acceptance-rate and override-rate trends; reprocess when a terminology release or model changes.
  5. Thresholds owned by the terminology governance committee as a documented risk decision.
- Mappings that feed CDS (e.g., value sets driving safety alerts) deserve stricter gates. FDA's guidance mentions automation bias, and HTI-5 removed external transparency mandates, so internal documentation is the main control.

### Gaps
- No AMIA/HIMSS-specific governance framework for AI-assisted terminology mapping was retrieved.
- No published recommended sampling-audit rates (e.g., x% of auto-accepts) from a peer-reviewed source.
- I did not retrieve the HTI-5 final rule text itself. It is unclear whether any DSI risk-management elements survive.
- No Usagi- or OHDSI-specific LLM-assisted workflow documentation retrieved.

## Q6. What cost and latency considerations apply to running LLM-based mapping at scale?

### Takeaway
Per-item LLM mapping costs are fractions of a cent with cloud APIs, and seconds per item. Local open-weight models (e.g., a 120B model in Sci Rep 2026) can reach about 86% accuracy without sending data off-site, but need GPU hardware and can be slow on weak hardware. The economical design runs cheap deterministic and lexical matching first, and calls the LLM only for unresolved items.

### Cited Findings
- Ontology alignment with LLMs as oracles: Mistral Small typically answered in under 10 s and Llama-3-70B in 7–20 s. Cost per 1,000 requests was under $0.23 (Mistral Small-2402) and $0.62 (Llama-3-70B). The authors' local setup averaged over 125 s per request, which is hardware-limited. — [arXiv 2508.08500](https://arxiv.org/pdf/2508.08500)
- Clinical record extraction (veterinary EHR): median 1.6 s and 0.07¢ per record for GPT-3.5, and 2.5 s and 0.7¢ for GPT-4o. The authors note open-source LLMs appeal at large volume. **Older-generation pricing.** — [arXiv 2409.13727](https://arxiv.org/pdf/2409.13727)
- MapperGPT: GPT-4 gave the best mapping results but was expensive. The authors recommend lexical methods where they suffice, given naive lexical recall of about 88%. **2023.** — [arXiv 2310.03666](https://arxiv.org/pdf/2310.03666)
- A local (on-prem) LLM with RAG reached 85.87% on symptom-to-ICD-10-CM using GPT-OSS-120B. This supports privacy-preserving local deployment. — [Sci Rep 2026](https://www.nature.com/articles/s41598-026-74513-4)
- The German LOINC agentic mapping reported Top-1 85.4% "all on local hardware". **Blog-reported.** — [Clint Johnson blog](https://www.clint-johnson.com/articles/llm-loinc-mapping-local-lab-codes)
- Small open models (7–9B) benefit greatly from RAG but remain low in absolute exact match (17.6–26.4%) on ED coding. — [PubMed 39484238](https://pubmed.ncbi.nlm.nih.gov/39484238/)
- AWS Comprehend Medical secondhand unit prices (per 100 characters): InferICD10CM $0.0005, InferRxNorm $0.00025, InferSNOMEDCT $0.0075. — [LiteLLM docs](https://docs.litellm.ai/docs/pass_through/comprehend_medical)
- Human review capacity, not compute, is often the binding constraint on throughput. — [myengineeringpath HITL patterns](https://myengineeringpath.dev/genai-engineer/human-in-the-loop/)

### Inferences
- For a hospital-scale local-code backlog (thousands to tens of thousands of terms), LLM inference cost is negligible next to terminologist review time. Optimize for review-queue size, meaning auto-accept precision, rather than token cost.
- Batch or asynchronous processing fits value-set authoring and backlog mapping. Interactive mapping at order entry or interface time needs sub-second lexical or embedding lookups with an LLM fallback.
- Cache decisions by normalized source string, and reuse approved mappings across sites and versions, to avoid repeated LLM calls.

### Gaps
- No 2025–2026 peer-reviewed study retrieved that reports cost per mapped term for a terminology-mapping pipeline using current-generation models (GPT-4.1/5, Claude 4.x, Gemini 2.5+). Current API pricing would need to be checked directly.
- No throughput figures (terms/hour) for production deployments at IMO, Wolters Kluwer or health systems found.
