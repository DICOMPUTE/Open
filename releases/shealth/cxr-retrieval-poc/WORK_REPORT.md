# Shealth AI Assist Retrieval Study — Work Report

**Author:** Nayan Dodia  
**Date:** 29 December 2026  
**Status:** Proof of concept on public data  
**Clinical status:** Research only; not for clinical use or production deployment

## 1. Objective

Evaluate whether giving an AI report-drafting model information from similar past chest X-ray cases improves accuracy, and whether an automated YOLO hint provides additional benefit.

The study compared image-only drafting with retrieval-augmented drafting, included a random-retrieval control in the initial experiment, and repeated the improved design with both a local MedGemma 1.5 model and DiCompute-hosted MedGemma 2 E4B.

## 2. Work completed

- Reviewed the Shealth AI Assist workflow and documented gaps around independent validation, low usage, slice sampling, modality coverage, and YOLO licensing.
- Designed a retrieval-augmented generation POC using MedSigLIP image embeddings and FAISS similarity search.
- Built resumable Google Colab notebooks with Google Drive checkpoints, deterministic study splits, cached inference, and recorded configuration deviations.
- Prepared the public IU X-Ray/Open-i dataset: 3,955 reports and 7,470 images, selecting one frontal image per study.
- Implemented local MedGemma 1.5 inference and DiCompute OpenAI-compatible inference for `medgemma-2-e4b-it`.
- Implemented finding extraction for 13 findings with negation and uncertainty handling, unit checks, aggregate metrics, paired bootstrap intervals, and human-review exports.
- Identified and corrected scorer defects involving normal sentences and long negated finding lists; saved drafts were rescored after the corrections.
- Trained and evaluated a small YOLO11n classifier on eligible public-data classes.
- Verified that the DiCompute-hosted model processed image input through a synthetic visual check and text-versus-image token/request comparisons.
- Consolidated findings, limitations, privacy considerations, and recommendations in the attached full project report.

## 3. Experimental design

### Common approach

- One frontal chest X-ray per study.
- Test studies excluded from each run's retrieval index.
- MedSigLIP embeddings compared using cosine similarity; FAISS used for retrieval.
- Keyword-based reference and draft labels across 13 findings; uncertain mentions were not counted as positive.
- Primary measures: findings caught (micro sensitivity), false findings, specificity, F1, response time, and findings copied from retrieval or hints.

| Run | Model and environment | Index / tuning / test | Compared arms |
| --- | --- | --- | --- |
| 1 | MedGemma 1.5 4B, 4-bit, Colab T4 | 500 / 30 / 100 | Image only; similar full reports; random full reports |
| 2 | MedGemma 1.5 4B, 4-bit, Colab T4 | 500 / 100 / 100, plus 655 for YOLO | Image only; YOLO; retrieval finding counts; both |
| 3 | `medgemma-2-e4b-it`, DiCompute hosted API | Reused Run 2 splits and caches | Same four arms as Run 2 |

Run 2 changed retrieval context from full reports to finding counts, for example, “cardiomegaly in 2 of 3.” YOLO confidence (`0.4`) and similarity (`0.0`) thresholds were tuned on the tuning set and frozen before testing. Run 3 reused those thresholds.

## 4. Results

### Run 1 — Initial MedGemma 1.5 POC

One hundred test X-rays contained 89 reference findings.

| Measure | Image only | Similar full reports | Random full reports |
| --- | ---: | ---: | ---: |
| Findings caught | 19 | 19 | 19 |
| False findings | 17 | 21 | 29 |
| Findings copied from retrieved reports | 0 | 4 | 18 |
| Average seconds per report | 7.6 | 8.3 | 9.7 |

**Outcome:** Full reports supplied for terminology and style did not increase findings caught. Random reports increased false and copied findings. This motivated the finding-count design used in Run 2.

### Run 2 — Improved MedGemma 1.5 design

One hundred new test X-rays contained 86 reference findings.

| Measure | A: Image only | B: + YOLO | C: + Retrieval | D: Both |
| --- | ---: | ---: | ---: | ---: |
| Findings caught | 13 (15%) | 13 (15%) | 22 (26%) | 22 (26%) |
| False findings | 15 | 15 | 20 | 20 |
| Specificity | 98.8% | 98.8% | 98.4% | 98.4% |
| F1 | 0.23 | 0.23 | 0.34 | 0.34 |
| Average seconds per report | 7.5 | 7.5 | 7.7 | 7.7 |

Retrieval versus image only:

- Findings caught increased by **10.5 percentage points**; paired bootstrap 95% interval: **3.5 to 18.2 points**.
- **12 studies improved, 8 worsened, and 80 were unchanged** on net correct-minus-false findings.
- **12 false findings** matched findings present in retrieved cases.
- Cardiomegaly true positives increased from 7/15 to 11/15; lung lesion from 1/18 to 3/18; lung opacity from 0/19 to 2/19; edema from 0/5 to 1/5.
- Atelectasis and consolidation remained at zero true positives. No pneumothorax cases were present in this test set.

YOLO validation:

- Only Normal and Lung Lesion had enough eligible single-finding examples.
- Overall validation accuracy was 80.8% on 78 images, but this was misleading: 62/63 Normal cases were classified correctly while only 1/15 Lung Lesion cases was found.
- The classifier produced a hint on only 4/100 test studies and did not change the aggregate outcomes.

**Outcome:** Retrieval finding counts showed a promising sensitivity and F1 improvement, with a smaller specificity trade-off. The YOLO classifier failed to learn a useful lesion classifier and added no measurable value.

### Run 3 — DiCompute-hosted MedGemma 2 E4B

The same 100 test X-rays and 86 reference findings were evaluated.

| Measure | A: Image only | B: + YOLO | C: + Retrieval | D: Both |
| --- | ---: | ---: | ---: | ---: |
| Findings caught | 13 (15%) | 13 (15%) | 14 (16%) | 14 (16%) |
| False findings | 9 | 9 | 9 | 9 |
| Average seconds per report | 34.8 | 35.5 | 31.7 | 31.8 |

- Retrieval changed findings caught by **1.2 percentage points**; paired bootstrap 95% interval: **−3.8 to 6.5 points**, so the result could be chance.
- **5 studies improved and 3 worsened**; **7 false findings** matched retrieved cases.
- Two drafts were truncated at the output-length limit.
- Recorded test API cost was **$0.0335**.
- The hosted configuration used temperature `0.05`, top-p `0.9`, up to 1,500 output tokens, images resized to at most 896 pixels on the longer side, and three parallel requests.

**Outcome:** No clear retrieval benefit was observed for MedGemma 2 E4B. It produced fewer false findings than MedGemma 1.5 but did not catch more findings on its own. This was not a controlled model comparison because the runtime and inference systems differed.

## 5. Conclusions

1. Passing finding counts from similar cases may help MedGemma 1.5 and justifies a controlled follow-up.
2. The same approach showed no clear benefit with the hosted MedGemma 2 E4B configuration.
3. The POC YOLO result reflects insufficient and imbalanced training data; it does not assess Shealth's YOLO models.
4. Missed findings are the dominant problem: every primary configuration missed at least about three quarters of reference findings.
5. Automatic scoring requires independent validation; scorer bugs materially changed the interpretation during the study.
6. **Recommendation:** continue research, but do not add retrieval to the product yet.

## 6. Limitations

- No radiologist or other qualified reader has validated the automatic scores.
- Run 2 and Run 3 lack a random finding-count control, so the Run 2 gain may come from listing findings rather than case similarity.
- MedGemma 1.5 used 4-bit quantization rather than the bf16 format used by Shealth.
- Shealth's YOLO weights, prompts, safety checks, and image preparation were not used; these runs do not test the live Shealth system.
- Public data may overlap with model training data, and repeat-patient overlap cannot be fully excluded.
- Test sets are small and several findings are rare; some have insufficient support for standalone conclusions.
- Only single frontal chest X-rays were evaluated, not CT or MRI.
- Run 2 latency is not directly comparable with hosted, parallel Run 3 latency.

## 7. Privacy and security

Only public data was used in the reported runs. Notebook secrets are read from Colab Secrets rather than embedded in source.

The hosted DiCompute configuration should not receive Shealth or patient data in its current form. The project report notes that prompts and replies may be visible in plain text to the infrastructure operator and that no India-hosting commitment was established during the POC.

Using historical patient reports in a product would constitute a new use of patient data and requires approval, de-identification, and review of applicable privacy obligations, including India's Digital Personal Data Protection Act.

## 8. Recommended next steps

| Priority | Action | Question answered |
| ---: | --- | --- |
| 1 | Add random finding counts as a fifth MedGemma 1.5 arm | Does case similarity matter beyond merely listing findings? |
| 2 | Have a qualified reader perform a blinded review of exported cases | Are the automatic scores trustworthy? |
| 3 | Run MedGemma 1.5 without 4-bit quantization | Does precision account for missed findings? |
| 4 | Test Shealth's chest model, prompts, safety check, and preprocessing | Does retrieval improve the actual workflow? |
| 5 | Repeat on approved local data with more cases | Does the result generalize to Shealth's patients? |

Also record a versioned dependency manifest and preserve frozen splits, prompts, model revisions, raw outputs, and evaluation code for each future run.

## 9. Publication verification

- Both notebooks pass Jupyter `nbformat` schema validation.
- The second notebook was normalized only by removing 19 invalid stream-output `metadata` fields; code and experimental outputs were not changed.
- No embedded API credential values were found during static inspection.
- The experiments were not rerun for publication; reported metrics come from the supplied notebooks and project report.
- The notebooks require GPU access, gated Hugging Face models, Google Drive artifacts, and—only for the hosted run—a DiCompute API key.
