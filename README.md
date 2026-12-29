# ASTRO-EST-1 — Public Optical Transient Feed & TNS Submission Samples

**Organization:** `axiomorph-research`  
**Feed ID:** `ASTRO-EST-1` (Automated Optical Transient Monitoring & Verification Feed)  
**Cadence:** Continuous automated UTC updates (accelerated during Palomar observing night)  
**Contact:** `feeds@axiomorph-research.org`

> **Disclosure & Verification Policy:** This repository publishes strictly black-box operational outputs, timestamped verification ledgers, and IAU TNS-formatted JSON payloads derived from public ZTF alert streams (no proprietary models, thresholds, or source code). Every sky coordinate, MJD, magnitude, and TNS cross-match is measured directly from public alert photometry.

## Live Feed Summary
- **Last Updated (UTC):** `2026-12-29T08:43:30+00:00` (`MJD 61403.364`)
- **Actionable Unreported Candidates (`TNS = NONE`):** **`0`**
- **Tracked Ledger Summary:** `spotted_before_tns=4` | `already_named_reference=28`
- **Shadow TNS Audit Summary:** `confirm=30` | `watch_early=3` | `flag_noise=40`

## Verified Pre-TNS Detections
> Candidates publicly logged by `ASTRO-EST-1` while `TNS = UNREPORTED`, verified by immutable public GitHub commit history and subsequent IAU TNS designation or independent ATLAS Forced Photometry confirmation.

| Candidate | TNS Designation | First Public Log (`TNS = UNREPORTED`) | Coordinates (RA, Dec) | Independent Confirmation |
|---|---|---|---|---|
| [**`ZTF26acmsido`**](https://alerce.online/object/ZTF26acmsido) | [**`AT 2026anyx`**](https://www.wis-tns.org/object/2026anyx) | `2026-12-17T18:09:14Z` ([`b8205b4`](https://github.com/axiomorph-research/astro-est-1-feeds/commit/b8205b4)) | `209.28387, +16.21759` | Assigned AT 2026anyx (ZTF) |
| [**`ZTF26acjltpq`**](https://alerce.online/object/ZTF26acjltpq) | [**`AT 2024vlj`**](https://www.wis-tns.org/object/2024vlj) | `2026-12-19T03:48:55Z` ([`d2e67f2`](https://github.com/axiomorph-research/astro-est-1-feeds/commit/d2e67f2)) | `1.67379, -7.55224` | Assigned AT 2024vlj (ZTF) |
| [**`ZTF26acnwjol`**](https://alerce.online/object/ZTF26acnwjol) | [**`AT 2026aoxp`**](https://www.wis-tns.org/object/2026aoxp) | `2026-12-20T21:23:17Z` ([`35d6d73`](https://github.com/axiomorph-research/astro-est-1-feeds/commit/35d6d73)) | `217.60205, +0.324` | Assigned AT 2026aoxp (ZTF) |
| [**`ZTF26acordlq`**](https://alerce.online/object/ZTF26acordlq) | [**`AT 2026asnd`**](https://www.wis-tns.org/object/2026asnd) | `2026-12-27T04:29:03Z` ([`173a140`](https://github.com/axiomorph-research/astro-est-1-feeds/commit/173a140)) | `36.85767, +11.42435` | Assigned AT 2026asnd (Independent); ATLAS 5.96σ stacked o-band, 0/430 1-yr baseline |

## Machine-Readable Feed Artifacts (`feeds/`)

| Artifact | Format | Description |
|---|---|---|
| [`feeds/pre_tns_detections.csv`](feeds/pre_tns_detections.csv) | CSV | Verified log of candidates publicly recorded before IAU TNS assignment, with public commit references and independent confirmations. |
| [`feeds/tns_at_reports_staged.json`](feeds/tns_at_reports_staged.json) | JSON (`at_report`) | Official IAU TNS bulk-report schema payload for currently unreported (`TNS = NONE`) candidates. |
| [`feeds/tns_sample_reports.json`](feeds/tns_sample_reports.json) | JSON (`at_report`) | Schema-verified shadow samples of recent confirmed transients (explicitly marked `SHADOW_SAMPLE_ALREADY_NAMED` for format QA only). |
| [`feeds/race_scorecard.csv`](feeds/race_scorecard.csv) | CSV | Timestamped discovery-timing ledger comparing `ASTRO-EST-1` detection timestamps against published IAU TNS discovery times. |
| [`feeds/community_guess_audit.csv`](feeds/community_guess_audit.csv) | CSV | Independent black-box quality audit (`CONFIRM`, `WATCH_EARLY`, `FLAG_NOISE`) on newly reported TNS transients. |

## Acknowledgments
Observational alert streams and cross-match references are sourced from public scientific services:
- **Zwicky Transient Facility (ZTF)** — Palomar 48-inch Oschin Schmidt public optical alert survey.
- **ATLAS Forced Photometry** — Asteroid Terrestrial-impact Last Alert System (University of Hawaii) independent multi-epoch flux cross-vetting.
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
