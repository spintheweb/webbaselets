# Webbaselets repository instructions

This repository contains reusable, independently versioned domain modules.
Keep each module's related WBOL content and assets together. See
[README.md](README.md); built-in Common and Studio modules belong to
Webspinner, not this repository.

- Treat the `schemas` repository's XSD as the WBOL structural authority and
  consult the book for language syntax. Confirm WBLL usage against supported
  Webspinner runtime capabilities; do not assume roadmap features exist.
- Follow the repository's WBOL metadata conventions. For data-backed areas,
  declare the documented logical PostgreSQL connector contract per area;
  credentials stay in host connector configuration. Keep optional sample data
  separate from connector setup.
- When creating, editing, or building `.wbol` files, do not modify Webspinner
  runtime logic, client scripts, or stylesheets (`stwSpinner.js`,
  `stwComponents/`, `stwContents/`, `stwElements/`, `stwScripts/`,
  `stwStyles/`); rely on documented Webspinner runtime capabilities. If a
  required runtime or API capability is missing, stop and report the gap
  instead of patching Webspinner unprompted.
- Follow declarative WBOL/WBLL authoring conventions: keep `<query>` commands
  data-only (no `@@stwlanguage` branching or HTML markup), place all localized
  labels and controls in `<layout><text xml:lang="...">`, keep JS minimal (no
  DOM/HTML injection or JS localization), preserve native STW CSS styling and
  portal UI/UX, omit redundant `header`/`caption` inside `tabs` panels, assign
  distinct integer `sequence` parts to sibling contents that should render
  together (same integer part forms an RBV-only exclusive group), always use
  canonical 23-character UUIDs (`[wapc]` + 22 base62 chars matching
  `schemas/wbol.xsd`), and prefer `stwMessage()` / `await stwConfirm()` over
  raw `window.alert()` / `window.confirm()`.
- Validate WBOL structure against
  [`schemas/wbol.xsd`](https://github.com/spintheweb/schemas/blob/main/wbol.xsd)
  with an XSD 1.0 validator (e.g., `xmllint --noout --schema wbol.xsd <file.wbol>`)
  and compile WBLL with the Webspinner parser where applicable. XSD validation
  alone does not validate opaque WBLL layouts.
- The README documents no repository-wide build or test command. State which
  validation was actually performed and coordinate host-runtime checks for
  integration-sensitive changes.

For cross-repository principles and decision approval, explicitly consult the
central [AGENTS.md](https://github.com/spintheweb/project/blob/main/AGENTS.md)
and its linked decision workflow; those instructions are not automatically
inherited by this repository. Do not implement architectural changes without
an accepted central ADR, or commit/push without separate requester approval.
