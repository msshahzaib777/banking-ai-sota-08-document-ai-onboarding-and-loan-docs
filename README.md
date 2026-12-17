# 08 Document AI: Onboarding, KYC, Loan Documentation vs Sanction, eCIB

Use cases: customer onboarding (account opening), loan documentation vs sanction advice, eCIB extraction (document part), financial-statement reading for credit underwriting.

## 1. Problem framing

- **Extract:** CNIC front/back, account-opening forms (often handwritten, Urdu + English), salary slips, financial statements, sanction advice, security documents.
- **Verify:** fields vs NADRA (via the bank's existing Verisys/biometric channel), form vs CNIC, loan documents vs sanction terms (amount, tenor, rate, collateral, covenants, signatures).
- **Agent:** builds a discrepancy list with page and field references; RPA posts clean cases to core banking; humans review exceptions.

## 2. SOTA summary

Document parsing has moved from OCR + layout models (LayoutLMv3, Donut) to **small specialised vision-language models** that output Markdown/JSON directly: MinerU2.5 (about 90.7 on OmniDocBench v1.5, above Gemini-2.5-Pro at 88.0), olmOCR 2 (7B, 82.4 on olmOCR-Bench, about 37x cheaper than GPT-4.1 calls), dots.ocr, MonkeyOCR. These run on one GPU on-prem. Benchmarks are mostly English and Chinese; Urdu script (Nastaliq) and handwriting need in-domain testing. For document-vs-document checks, LLM natural-language-inference over clause pairs is the current approach; contract discrepancy benchmarks (CLAUSE) show LLMs still miss subtle inconsistencies.

## 3. Recommended approach

1. Classical OCR / small doc-VLM (MinerU2.5 or olmOCR 2) as first pass; a large vision LLM (e.g. Llama 3.2 90B Vision) only for hard pages.
2. Field-level confidence; below threshold goes to human queue.
3. Loan doc vs sanction: extract both into the same JSON schema, compare deterministically, use the LLM only to align free-text clauses and explain differences.
4. Build an in-house test set: 200 real forms (masked), 50 loan files, with Urdu fields.

## 4. Papers

| Year | Paper | Key point | Tag |
|---|---|---|---|
| 2026 | Logics-Parsing-Omni technical report, [arXiv 2603.09677](https://arxiv.org/abs/2603.09677) | Latest document-parsing VLM | [V] |
| 2026 | Document AI demo paper, [ACL 2026 demo 62](https://aclanthology.org/2026.acl-demo.62.pdf) | Not read in full | [V] |
| 2025 | olmOCR 2, [arXiv 2510.19817](https://arxiv.org/abs/2510.19817) | 7B VLM; 82.4 olmOCR-Bench | [V] |
| 2025 | olmOCR, [arXiv 2502.18443](https://arxiv.org/abs/2502.18443) | Open PDF-to-text VLM pipeline | [V] |
| 2025 | "Better Call CLAUSE": discrepancy benchmark for LLM legal reasoning, [arXiv 2511.00340](https://arxiv.org/abs/2511.00340) | 10 perturbation types incl. inconsistent defined terms; relevant to loan-doc checks | [V] |
| 2025 | ContractNerd, [Electronics 14(21) 4212](https://www.mdpi.com/2079-9292/14/21/4212) | LLM clause comparison + enforceability checks | [V] |
| 2024 | OmniDocBench, [arXiv 2412.07626](https://arxiv.org/abs/2412.07626); [repo](https://raw.githubusercontent.com/opendatalab/OmniDocBench/HEAD/README.md) | Main document-parsing benchmark (v1.5 table incl. MinerU2.5) | [V] |
| 2024 | Narendra et al., LLM-based legal document comparison, [NLLP 2024](https://aclanthology.org/2024.nllp-1.11) | NLI: template concepts vs contract | [V] |
| 2022 | LayoutLMv3, [arXiv 2204.08387](https://arxiv.org/abs/2204.08387) | Layout-aware pretraining | [F] |
| 2021 | Donut (OCR-free document understanding), [arXiv 2111.15664](https://arxiv.org/abs/2111.15664) | OCR-free baseline | [F] |

## 5. Case studies

- EY: AI-powered commercial loan document review for FR Y-14Q, 11,000 documents, 145 facilities, per-value audit trail, [EY](https://www.ey.com/en_us/insights/banking-capital-markets/case-study-ai-powered-commercial-loan-document-review) [V].
- Towards Data Science: comparing two credit agreements with vector recall + LLM ranking, [article](https://towardsdatascience.com/contract-comparison/) [V].
- Pakistan: "Banks need AI for faster onboarding", [Express Tribune, June 2026](https://tribune.com.pk/story/2610091/banks-need-ai-for-faster-onboarding) [V].

## 6. POC metrics

Field-level exact-match accuracy (English and Urdu separately), straight-through-processing rate, discrepancy recall on seeded errors, human review minutes per file, pages per GPU-hour.

## 7. Risks and open questions

- Urdu Nastaliq and handwriting accuracy is unknown for these models.
- CNIC images are sensitive PII: on-prem only, masked test data.
- NADRA verification path is via the bank's existing integration, not the model.

---
Part of [banking-ai-sota](https://github.com/msshahzaib777/banking-ai-sota): state-of-the-art notes for AI use cases in banking.
