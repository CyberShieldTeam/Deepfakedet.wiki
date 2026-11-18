# System Architecture

VERITAS is a React/TypeScript workspace backed by an Express/Node.js API. Bounded worker processes support specialized OCR, analysis and research tasks. Investigations are stored in a single-process JSON repository with atomic-write safeguards.

```mermaid
flowchart TD
    UI[React + TypeScript interface] --> API[Express API: validation, auth, limits]
    API --> M[Media analysis]
    API --> OCR[English OCR worker]
    OCR --> REVIEW[Human text review]
    REVIEW --> CLAIM[Claim research]
    API --> NET[Network analysis]
    M --> CORR[Deterministic correlation]
    CLAIM --> CORR
    NET --> CORR
    CORR --> STORE[Atomic JSON case store]
    STORE --> OUT[Case workspace, JSON and HTML report]
```

## Evidence boundaries

The four engines do **not** all answer the same question. Media measurements are not fact-checks; retrieved passages need contextual assessment; network links show observed similarities rather than confirmed coordination. Correlation preserves these distinctions instead of generating a universal truth score.

## Implementation notes

- Frontend: React 19, TypeScript, Vite and Tailwind CSS.
- API: Express, request validation and case access controls.
- Optional services: OCR preparation and experimental local media/model components.
- Persistence: JSON case store; **not** a distributed database or graph database.
- Optional external integrations are dependent on configuration and availability.

See the [repository architecture reference](https://github.com/CyberShieldTeam/Deepfakedet/blob/main/docs/ARCHITECTURE.md).

