# Spin the Web Webbaselets

This public repository contains reusable, business-domain webbaselets for Spin
the Web. Each webbaselet is an independently versioned WBOL module intended to
be linked into one or more portal webbases.

Planned domains include:

- CRM
- ERP
- MRP
- BPMS
- MES
- HR
- QC

## Available webbaselets

- [BPMS.wbol](./BPMS.wbol) — Business Process Management webbaselet stub.
- [Calibration.wbol](./Calibration.wbol) — Bilingual (`en`/`it`), SQL-backed Calibration & Metrology Tool Management suite (`connector="calibration"`), with its SQL `database.schema` and `database.seed` embedded directly in the root `<metadata>` JSON.

Webbaselets should keep their related WBOL content and assets together so they
can be developed, versioned, and reused as a unit.

## Metadata

Every webbaselet should include localized WBOL metadata that explains its
purpose, classifies its business domain and functional area, and records its
`communityValue.stars`, the community-assigned star count for that specific
webbaselet. Start at `0`; do not use the GitHub repository's star count. Keep
the value in the WBOL `<metadata>` JSON text.

Data-backed webbaselets embed their `database.schema` and `database.seed` inside
the root `<metadata>` JSON so each webbaselet remains a single self-contained
artifact.

## Out of scope

Spin the Web Common (`stwCommon.wbol`) and Spin the Web Studio
(`stwStudio.wbol`) are private, project-managed parts of the Webspinner
repository. They do not belong in this public collection.
