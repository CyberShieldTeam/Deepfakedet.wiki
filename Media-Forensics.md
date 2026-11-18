# Engine 1 — Media Forensics

**Question:** What observable properties does the submitted media have?

The media workflow supports image measurements, metadata/provenance inspection, video-frame observations and audio measurements. Depending on local configuration, optional experimental models may provide additional signals.

## Evidence the engine can produce

- Submitted-file identity and processing receipt.
- Image error-level/frequency observations and metadata or C2PA state when available.
- Video frame and temporal observations.
- Audio measurements and optional adapter results.

## Interpreting results

A suspicious pattern is **not proof** that an image is AI-generated, manipulated or attached to a false claim. A missing provenance record is not proof of fabrication. Experimental classifier output must be read alongside its documented evaluation and failure modes.

**User-facing principle:** when evidence is insufficient, say **Inconclusive** rather than inventing a Real/Fake verdict.

Read [model and validation documentation](https://github.com/CyberShieldTeam/Deepfakedet/tree/main/docs).

