# Shealth AI Assist — Chest X-Ray Retrieval POC

Research artifacts for evaluating whether similar-case retrieval and automated image hints improve AI-assisted chest X-ray report drafting.

> **Research proof of concept only — not for clinical use. No production integration is included.**

## Deliverables

| File | Contents |
| --- | --- |
| [`WORK_REPORT.md`](WORK_REPORT.md) | Work completed, experimental design, results, limitations, and recommended next steps |
| [`AI-Assist-retrieval-study-full-project-report.pdf`](AI-Assist-retrieval-study-full-project-report.pdf) | Original seven-page project report dated 29 December 2026 |
| [`medgemma-cxr-retrieval-poc.ipynb`](medgemma-cxr-retrieval-poc.ipynb) | Initial MedGemma 1.5 POC, including similar-report and random-report controls, followed by the v2 experiment |
| [`medgemma-cxr-retrieval-v2-dicompute.ipynb`](medgemma-cxr-retrieval-v2-dicompute.ipynb) | Improved MedGemma 1.5 four-arm study and DiCompute-hosted MedGemma 2 E4B evaluation |

The notebooks preserve the supplied code, narrative, outputs, and exploratory chronology. Later cells can supersede earlier definitions. The second notebook also contains exploratory DenseNet/CNN hint experiments that are **not** part of the three primary runs summarized in the project report.

## Scope

- **Question:** Does retrieval of similar historical cases improve draft report accuracy, and does a YOLO hint add value?
- **Data:** Public Indiana University chest X-ray collection (IU X-Ray, Open-i), with one frontal image per study.
- **Retrieval:** MedSigLIP image embeddings, exact cosine similarity, and a FAISS index.
- **Generation:** Local MedGemma 1.5 4B for Runs 1–2; hosted `medgemma-2-e4b-it` through DiCompute's OpenAI-compatible API for Run 3.
- **Evaluation:** A transparent keyword-based scorer for 13 findings, with negation and uncertainty handling.
- **Excluded:** Shealth patient data, Shealth model weights, production prompts and safety checks, CT/MRI workflows, and clinical validation.

## Reproduction overview

1. Open the first notebook in Google Colab and select a GPU runtime.
2. Accept the Hugging Face terms for `google/medgemma-1.5-4b-it` and `google/medsiglip-448`.
3. Add `HF_TOKEN` in Colab Secrets and enable notebook access. Do not hard-code or print the token.
4. Run the initial POC to populate the v1 Google Drive data, splits, and retrieval cache.
5. Run the v2 sections in order. They read the v1 artifacts and write to a separate v2 directory.
6. For the DiCompute run only, add `DICO_API_KEY` in Colab Secrets. Send public POC data only.
7. Keep the documented seeds, split boundaries, frozen thresholds, and cached artifacts unchanged when reproducing the reported comparison.

The notebooks install their dependencies in Colab. Exact package versions visible in the saved outputs should be recorded with any new run because several dependencies are installed with open version ranges.

## Data handling

- Only public IU X-Ray images and reports were used in the reported experiments.
- No dataset images, reports, model weights, generated drafts, or Google Drive checkpoints are vendored here.
- Do not send Shealth or patient data to the hosted configuration without an approved privacy, security, residency, and contractual review.
- Any future product use of historical patient reports requires approval, de-identification, and review of applicable obligations, including India's Digital Personal Data Protection Act.

## Artifact verification

Both notebooks pass `nbformat` schema validation. The second notebook required removal of 19 non-standard `metadata` fields from stream outputs; no code or experimental output content was changed.

The published notebooks were statically inspected for credential material. They reference `HF_TOKEN` and `DICO_API_KEY` through Colab Secrets, but contain no embedded credential values. The experiments were not rerun during publication because they require GPU runtimes, gated model access, Google Drive checkpoints, and API credentials.

See [`WORK_REPORT.md`](WORK_REPORT.md) for the results and their limitations. In particular, missed findings remain substantial, automatic scores have not been reviewed by a qualified reader, and retrieval should not yet be added to the product.
