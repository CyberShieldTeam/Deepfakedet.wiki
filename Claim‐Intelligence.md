# Engine 2 — Claim Intelligence

**Question:** What claim is being made, and what do available sources actually say?

## Review-first workflow

1. Extract English text from a submitted image using a bounded OCR worker.
2. Preserve raw OCR text, geometry, image identity and worker information.
3. Ask an analyst to accept or correct the proposed text.
4. Research the reviewed claim against approved local passages or optional external retrieval.
5. Inspect exact quotations, context and citations before recording a source assessment.

## Critical distinction

OCR recognizes **text**, not truth. A retrieved article can be relevant without supporting the claim. An analyst must consider whether a passage supports, contradicts or fails to address the specific statement.

The repository supports local approved corpora and optional Wikipedia retrieval; provider availability and research features vary with configuration. Do not describe retrieval or experimental NLI as guaranteed automatic fact verification.

See [verification reference](https://github.com/CyberShieldTeam/Deepfakedet/blob/main/docs/FINAL_VERIFICATION.md).

