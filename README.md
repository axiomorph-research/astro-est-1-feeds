# ASTRO-EST-1 — Public Optical Transient Feed & TNS Submission Samples

**Organization:** `axiomorph-research`  
**Feed ID:** `ASTRO-EST-1` (Automated Optical Transient Monitoring & Verification Feed)  
**Cadence:** Continuous automated UTC updates (accelerated during Palomar observing night)  
**Contact:** `feeds@axiomorph-research.org`

> **Disclosure & Verification Policy:** This repository publishes strictly black-box operational outputs, timestamped verification ledgers, and IAU TNS-formatted JSON payloads derived from public ZTF alert streams (no proprietary models, thresholds, or source code). Every sky coordinate, MJD, magnitude, and TNS cross-match is measured directly from public alert photometry.

## Live Feed Summary
- **Last Updated (UTC):** `2026-12-21T07:09:24+00:00` (`MJD 61395.298`)
- **Actionable Unreported Candidates (`TNS = NONE`):** **`1`**
- **Tracked Ledger Summary:** `spotted_before_tns=1` | `already_named_reference=22`
- **Shadow TNS Audit Summary:** `confirm=21` | `watch_early=2` | `flag_noise=30`

## Machine-Readable Feed Artifacts (`feeds/`)

| Artifact | Format | Description |
|---|---|---|
| [`feeds/tns_at_reports_staged.json`](feeds/tns_at_reports_staged.json) | JSON (`at_report`) | Official IAU TNS bulk-report schema payload for currently unreported (`TNS = NONE`) candidates. |
| [`feeds/tns_sample_reports.json`](feeds/tns_sample_reports.json) | JSON (`at_report`) | Schema-verified shadow samples of recent confirmed transients (explicitly marked `SHADOW_SAMPLE_ALREADY_NAMED` for format QA only). |
| [`feeds/race_scorecard.csv`](feeds/race_scorecard.csv) | CSV | Timestamped discovery-timing ledger comparing `ASTRO-EST-1` detection timestamps against published IAU TNS discovery times. |
| [`feeds/community_guess_audit.csv`](feeds/community_guess_audit.csv) | CSV | Independent black-box quality audit (`CONFIRM`, `WATCH_EARLY`, `FLAG_NOISE`) on newly reported TNS transients. |

## Acknowledgments
Observational alert streams and cross-match references are sourced from public scientific services:
- **Zwicky Transient Facility (ZTF)** — Palomar 48-inch Oschin Schmidt public optical alert survey.
- **ALeRCE Broker** — Automatic Learning for the Rapid Classification of Events ZTF alert API.
- **Lasair Broker** — UK/LSST ZTF transient alert cross-matching service.
- **IAU Transient Name Server (TNS)** — Official International Astronomical Union transient reporting registry.

## Citation
```bibtex
@dataset{axiomorph_astro_est_1_2026,
  author    = {Melcher, Dan and {Axiomorph Research}},
  title     = {{ASTRO-EST-1: Automated Optical Transient Telemetry and TNS-Formatted Public Feed}},
  year      = {2026},
  publisher = {GitHub},
  url       = {https://github.com/axiomorph-research/astro-est-1-feeds},
  license   = {CC0-1.0}
}
```

## License
These public telemetry feeds and sample schemas are dedicated to the public domain under [CC0 1.0 Universal](LICENSE).
