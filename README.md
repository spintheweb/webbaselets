# Spin the Web Webbaselets

This repository contains reusable, business-domain webbaselets for **systems orchestration through portals**, licensed under [Apache-2.0](./LICENSE). Each webbaselet is an independently versioned WBOL module intended to be linked into one or more host portals.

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
- [Calibration.wbol](./Calibration.wbol) — Bilingual (`en`/`it`), PostgreSQL-backed Calibration & Metrology Tool Management suite. Its connector requirement and DDL are embedded in area metadata; optional sample data is in the root `database.seed`.

Webbaselets should keep their related WBOL content and assets together so they
can be developed, versioned, and reused as a unit.

## Metadata

Every webbaselet should include localized WBOL metadata that explains its
purpose, classifies its business domain and functional area, and records its
`communityValue.stars`, the community-assigned star count for that specific
webbaselet. Start at `0`; do not use the GitHub repository's star count. Keep
the value in the WBOL `<metadata>` JSON text.

Data-backed areas declare one logical PostgreSQL connector in
`requires.connector`, with its required tables, optional views, and DDL. Each
area is bound independently in the portal, including nested areas. Credentials
remain in the server's connector configuration. Optional sample data is kept
separately in `database.seed` and is not run by connector setup.

## Out of scope

Spin the Web Common (`stwCommon.wbol`) and Spin the Web Studio
(`stwStudio.wbol`) are project-managed built-in webbaselets maintained in the
Webspinner repository. They do not belong in this collection.
