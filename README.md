# DossierScope — Public Sample: GLP-1R Agonists (`US10208019B2`) & openFDA Intelligence

> **Public FDA and chemical patent data, turned into SHA-256 verified, decision-ready dossiers in 48 hours.**  
> Live portal & openFDA product-code pre-check: **https://dossierscope.com**  
> Interactive 244-compound 2D Chemical Explorer (no login): **https://dossierscope.com/explorer/glp1-us10208019b2.html**

---

## What Is in This Public Showcase Repository

This repository publishes a **10-compound verified excerpt** (`US10208019B2_sample_10_compounds.csv`) and complete schema documentation from our full **244-compound curated GLP-1 receptor agonist dataset** linked to Pfizer patent **`US10208019B2`** (*"GLP-1 receptor agonists and uses thereof"*, priority 2016-12-16, published 2019-02-19) and ChEMBL document **`CHEMBL5726519`**.

### Full Curated Dataset Summary (`US10208019B2` — 244 Compounds)

| Metric | Verified Value |
|---|---|
| Total unique curated compounds | **244** (0 duplicate InChIKeys) |
| RDKit recalculated InChIKey parity (`inchikey == calculated_inchikey`) | **244 / 244 (100%)** |
| Structural alert screening (RDKit FilterCatalog) | **244/244** PAINS-clean · **244/244** NIH-clean · **242/244** Brenk-clean |
| Sub-nanomolar agonists (`pChEMBL >= 9.0`) | **27 compounds** |
| Reference SAR anchor — Danuglipron (`CHEMBL4518483`) | **EC50 = 0.95 nM** in Clone H6 (`pChEMBL = 9.02`, InChIKey `HYBAKUMPISVZQP-DEOSSOPVSA-N`; Pfizer discontinued clinical development Apr 14, 2025 — retained as an oral GLP-1R SAR benchmark) |
| Chemical series clustering | `Piperidine_Benzimidazole` (158), `Piperazine_Analogs` (44), `Oxetane_N1` (26), `Piperidine_Imidazopyridine` (16) |
| Full commercial formats | 62-column CSV + 60-field parity-verified 2D SDF (joined alert & rule-of-5 tags) + offline 244-card 2D HTML explorer |
| Sample CSV SHA-256 (`US10208019B2_sample_10_compounds.csv`) | `2bd0765310106f72eb3fea52b709dbe488b393f7c3c49800d85c8cf1f8923e05` |

### Key Columns Included in the Sample (`22` of `62` full columns)

- **Identifiers & Structure:** `compound_id`, `chembl_id`, `series`, `canonical_smiles`, `inchikey`, `calculated_inchikey`
- **Canonical Normalized Bioactivity:** `activity_type` (`EC50`), `activity_value` (`nM`), `activity_units`, `pchembl_value` — all 244/244 verified values trace homogeneously to ChEMBL Assay 1 (CHO GLP-1R Clone H6, `CHEMBL5732842`, high density `Bmax = 1,900 fmol/mg`); the full commercial CSV also retains secondary low-density Clone C6 (`CHEMBL5732843`) values in `EC50_Glucagon-like_peptide_1_receptor`, documented in the shipped `COLUMN_DICTIONARY.md`.
- **Physicochemical Descriptors (RDKit):** `MW`, `cLogP`, `TPSA`, `QED`, `SA_Score`, `CNS_MPO`
- **Medicinal Chemistry & Structural Alerts:** `PAINS_Status`, `Brenk_Status`, `NIH_Status`, `Ro5_Violations`, `Ro3_Pass`, `Veber_Pass`

---

## Commercial Packages (USD · Fixed Scope · 23-Point QA Gate)

### Engine B2 — Patent-to-Dataset Chemical Intelligence
- **Full `US10208019B2` One-Off Sample (`$490`):** Complete 244-compound 62-column CSV + 60-field parity-verified SDF + offline 2D HTML explorer. **100% credited to Month 1** if you subscribe within 30 days.
- **Watch (`$299/mo`):** Monthly CSV of newly published GLP-1/obesity patent families + ChEMBL availability flags (cancel anytime).
- **Analyst (`$750/mo`, 3-mo min):** Watch + up to 3 patents curated per month in the same 62-column CSV + parity SDF schema.
- **Team (`$1,500/mo`, 3-mo min):** Analyst + up to 8 patents/month, custom target list, quarterly landscape brief, dedicated channel.

### Engine A1 — openFDA Regulatory Intelligence Dossiers (48-Hour SLA, 100% Prepaid)
- **510(k) Predicate Snapshot (`$500`):** 1 FDA product code (24-month clearances, review times, Class I recalls, PDF + CSV).
- **Competitive 510(k) & Recall Dossier — Flagship (`$950`):** Up to 3 product codes + 5 competitors + up to 15 CDRH 510(k) Summary predicate links + written executive walkthrough & 7-day async Q&A.
- **Supplier Risk Dossier (`$1,500`):** Up to 25 molecules/suppliers cross-matched across FDA Drug Shortages and Class I drug/device recalls using a published 5-tier ranking rule.

Configure a dossier or test any 3-letter FDA product code live at **https://dossierscope.com**.

---

## Honest Limitations, Licenses & Mandatory Disclaimer

- **Disclaimer:** Public-data curation and competitive intelligence only. **Not legal advice, not freedom-to-operate (FTO) opinions, not FDA regulatory counsel, and not medical advice.**
- **Honest Limits:** Commercial vendor pricing for danuglipron is not included (PubChem lookup returned HTTP 404). openFDA MAUDE adverse events (`device/event`) are excluded from current A1 packages until pulled and verified. Patents not yet indexed in ChEMBL are flagged transparently rather than silently hand-extracted.
- **Data Attribution & Licensing:**
  - **ChEMBL (EMBL-EBI):** Bioactivity data from document `CHEMBL5726519` is licensed under **CC BY-SA 3.0** (`https://creativecommons.org/licenses/by-sa/3.0/`). This derived sample CSV retains attribution and is shared under CC BY-SA 3.0.
  - **Google Patents:** Patent `US10208019B2` is a public patent specification; DossierScope claims no ownership of patent text.
  - **RDKit:** Descriptors and structural alerts computed with RDKit (**BSD-3-Clause**).
  - **openFDA:** Data from openFDA (`https://open.fda.gov`), U.S. Food and Drug Administration, public domain (**CC0**). FDA does not endorse DossierScope.
