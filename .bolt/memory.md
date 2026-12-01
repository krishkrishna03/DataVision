# Project memory

## Product intent & audience

- In-browser data analysis tool: users upload CSV/Excel/JSON files and get auto-generated dashboards, KPIs, charts, insights, and recommendations.
- Audience: non-technical users and analysts who want instant, no-setup data exploration without server processing.

## Brand personality & voice

- Practical and clarity-first; documentation emphasizes end-to-end flow and privacy.
- README tone: feature-complete but approachable, explaining both “what” and “how” together.

## Visual design & UX direction

- App likely follows a dashboard UX pattern: upload → analysis → generated dashboard → editor/export.
- Supports drag-and-drop dashboard editing and filters.
- Export targets PNG and PDF from generated dashboards.
- Everything runs client-side; UI must communicate local-only data privacy.

## Decisions, constraints & rationale

- Framework: Vite + React.
- All processing and storage happen in the browser — no backend; data is never sent to a server.
- Project includes an `analysis` engine folder covering: data profiling, statistics, correlations, time series, and data quality.
- Additional folders include report generation and gallery areas (dashboards, datasets, templates).
- File upload supports streaming and merging multiple files.
- README is the canonical project overview and should be updated whenever features/structure change.

## Open questions & assumptions

- Assumption: data persistence uses browser storage (e.g., IndexedDB/localStorage) — exact mechanism not confirmed.
- Assumption: charts/KPIs are auto-derived from column types and statistical profiling; specific rules not yet inspected.
- Unknown: whether templates are user-created or prebuilt only.
- Unknown: authentication or multi-user features not mentioned; assumed absent.