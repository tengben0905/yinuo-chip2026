# Prompts for CHIP 2026 Task 1

These are the prompts used with Qwen3.5-9B in the paper *Patient-Level Phenotype Extraction from Biomedical Literature via Multi-Model Fusion and LLM-Assisted Decision Making*. Each file is one page. The English translation is on the left and the original Chinese prompt is on the right. All calls use temperature 0.

## Phenotype refinement

Applied after dictionary-based HPO correction and span recovery.

| File | Step | What the model decides |
| --- | --- | --- |
| [refine-overlap.pdf](refine-overlap.pdf) | Overlapping-span resolution | Choose exactly one phenotype span when several spans overlap. |
| [refine-negation.pdf](refine-negation.pdf) | Negation detection | Decide whether the marked phenotype mention is negated. |
| [refine-verify.pdf](refine-verify.pdf) | Contextual verification | Decide whether the marked span is a valid phenotype mention. |

## Patient–phenotype association extraction

| File | Approach | What the model returns |
| --- | --- | --- |
| [assoc-direct.pdf](assoc-direct.pdf) | Direct association generation | A JSON array of HPO identifiers for the current patient. Tags such as [Current patient], [Patient], and [Phenotype] translate the Chinese tags. |
| [assoc-binary.pdf](assoc-binary.pdf) | Binary classification | `1` or `0` for one patient–HPO pair. |
| [assoc-paragraph.pdf](assoc-paragraph.pdf) | Paragraph-level prompt-based inference | Links between patients and phenotypes inside one paragraph. Tags such as [Patient] and [e-number] translate the Chinese tags. |

The two LoRA approaches (direct generation and binary classification) use the same Chinese prompt at training time and at inference time. Paragraph-level inference is not fine-tuned.
