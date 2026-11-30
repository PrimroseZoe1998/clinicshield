# ClinicShield

Cyber Safety Checkup for Small Health Providers

ClinicShield is a free, open-source prototype that helps small
healthcare providers review their cybersecurity practices.

It uses device/software inventories and a security checklist to produce an
explained provisional Cyber Safety Score and evidence-based findings.
A ranked Fix First plan groups confirmed actions and separates verification items.
See [ranking scope and limits](docs/fix-first-plan.md).

## Quick start

1. Open the [hosted fictional-data demo](https://clinicshield-uggyfds2f9etx6qo2qelpx.streamlit.app/).
2. Choose **Fictional example** and **Lakeview Family Dental**. Enable
   **Include documented fictional scenario evidence** and keep the prefilled
   checklist answers.
3. Generate the assessment. Review **Results**, including provisional status and
   coverage gaps, then open **Fix First** and download the tagged PDF.

The [v1.0-rc tag](https://github.com/PrimroseZoe1998/clinicshield/tree/v1.0-rc)
marks the Gate 3 candidate. See the [Week 7 launch checklist](docs/status/week-7.md)
and [ChiEAC handoff kit](docs/service-kit/README.md).

## Architecture

```mermaid
flowchart LR
    A["Streamlit guided checkup"] --> B["Fictional scenarios or validated inventory and checklist"]
    B --> C["Rule evaluation and coverage"]
    D["Optional local snapshots of public feeds"] --> C
    C --> E["Provisional scores and findings"]
    E --> F["Fix First plan"]
    E --> G["PDF, CSV, checklist JSON and text downloads"]
    F --> G
```

The app evaluates inputs in session memory on the paths tested. Public feed
refreshes run separately. Downloading a report creates a copy on the user's device.

## Sample report

The fictional Lakeview PDF starts with an owner summary. The appendix preserves
the detailed evidence, scoring explanation and source references.

| Owner summary | Detailed appendix |
| --- | --- |
| [![First page of the fictional Lakeview report showing the provisional score and Fix First actions](docs/screenshots/lakeview-owner-summary.png)](docs/screenshots/lakeview-owner-summary.png) | [![First appendix page showing scope guidance and a word guide](docs/screenshots/lakeview-appendix.png)](docs/screenshots/lakeview-appendix.png) |

## Run locally

From the repository root, use Python 3.13 in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py
```

For Docker build, run and health commands, see the [Docker guide](docs/docker.md).
The reviewed candidate passed GitHub container CI and a local no-cache build
and fictional walkthrough on Docker Desktop. Follow the same fictional flow
for local verification. See the [upload guide](docs/inventory-upload-assessments.md)
for supported fictional inventory formats and limits.

## Evidence and refreshes

Refresh public data separately from assessment generation. The weekly/manual
GitHub Actions workflow produces a ZIP with snapshots, a log and per-feed status.
Extract it into a local folder to load in the app. Assessment generation does not
download workflow artifacts or infer CVE applicability from KEV/EPSS alone.

The bounded NVD refresh uses a reviewed repository allowlist and preserves full
source records. Assessments require reviewed software mappings and support only
a narrow exact-configuration subset; complex logic remains for review. See the
[NVD implementation guide](docs/nvd-cache-implementation.md).

See [evidence inputs](docs/reviewed-assessment-evidence.md),
[mapping scope](docs/rule-framework-review.md) and
[refresh reporting](docs/refresh-failure-reporting.md).

## Demo scope and limitations

- Use fictional data only. Keep real inventories, patient data and credentials
  out of the app.
- Results are provisional. Missing evidence leaves coverage unassessed, and
  Fix First prioritizes actions without predicting score or risk improvement.
- The prototype does not provide security or compliance certification or
  initiate network scans. Framework mappings remain draft.
- Hosted retention, logs, temporary files and complete session isolation are
  unverified. Screen-reader findings apply to the sampled Narrator/Edge path.

## Credits

Developed for Chicago Education Advocacy Cooperative (ChiEAC).

Lead developer: Primrose Mangwendeza.

See [LICENSE](LICENSE), [SECURITY.md](SECURITY.md) and the
[rule reference scope](docs/rule-framework-review.md).
