# VERITAS AI — Suraksha Suchan

### Digital Trust & Forensic Intelligence

**Investigate the media. Check the claim. Understand the spread. Preserve the evidence.**

VERITAS AI is an investigation workspace for misinformation analysis. It brings media forensics, claim research, network intelligence and evidence correlation into a single case, while preserving source attribution, uncertainty and analyst review.

> **Important:** VERITAS is an investigation aid, not an automatic truth oracle. Suspicious media does not prove a false claim; similar posts do not establish malicious intent.

![VERITAS case workspace](https://raw.githubusercontent.com/CyberShieldTeam/Deepfakedet/main/docs/images/submission-workflow.png)

## Start here

| Explore | What you'll learn |
| --- | --- |
| [[Architecture]] | How the React workspace, Express API, workers and case store fit together |
| [[Media-Forensics]] | What Engine 1 measures and what its results cannot prove |
| [[Claim-Intelligence]] | OCR review, passage retrieval and source assessment |
| [[Network-Intelligence]] | Explainable links between observed posts and accounts |
| [[Evidence-Correlation]] | How Engine 4 connects accepted case evidence |
| [[Quickstart]] | Local installation and reproducible demo |
| [[Judges-Tour]] | Six-step walkthrough of the actual application |
| [[Evaluation-and-Limitations]] | Testing, uncertainty and known boundaries |

## One investigation, four perspectives

```mermaid
flowchart LR
    A[Submitted media and claims] --> B[Engine 1: Media Forensics]
    A --> C[OCR + analyst review]
    C --> D[Engine 2: Claim Intelligence]
    A --> E[Engine 3: Network Intelligence]
    B --> F[Engine 4: Evidence Correlation]
    D --> F
    E --> F
    F --> G[Case graph + report]
```

## What makes VERITAS useful?

- **Evidence traceability:** original inputs, references, review decisions and case relationships stay inspectable.
- **Separation of questions:** authenticity, factual accuracy and dissemination are evaluated as different problems.
- **Review-gated OCR:** extracted English text is proposed to an analyst, not silently treated as a verified claim.
- **Explainable networks:** relationships are linked to observable similarities and timing, not assumed intent.
- **Reproducible demo:** fictional fixtures exercise real application workflows without masquerading as real-world proof.

**Repository:** [CyberShieldTeam/Deepfakedet](https://github.com/CyberShieldTeam/Deepfakedet) · **Detailed documentation:** [docs/](https://github.com/CyberShieldTeam/Deepfakedet/tree/main/docs)



