# Portal Knowledge Demo

Interactive prototype v1.1 for Portal document management and Smart help. Switch between Partner view and Admin view with the top controls. Internal users ask questions in Admin view → Ask a question.

Live demo: https://nickiisme.github.io/portal-knowledge-demo/

## v1.1 flows

- File scope is a multi-select field: Internal, External or both, with at least one selected. Uploads default to Internal and Unpublished. Admins can filter by multiple scopes (OR) and edit the labels. Adding External requires publication again; removing a label revokes the corresponding entry.
- Partner view searches only published External files. Admin view → Ask a question searches published files tagged Internal. A dual-tagged file is available in both entries; External-only files are unavailable in Ask a question. Switching views clears the live conversation.
- The independent Internal view and Test entry selector have been removed. Ask a question has a free-text composer, answers and references; it does not show suggested questions. Uploads stay under Knowledge base.
- Batch upload supports PDF, JPG, JPEG, PNG, TXT, MD and DOCX, per-file names, required batch language and common file-scope selections. Original upload bytes remain in local IndexedDB.
- Included fictional datasheet, chart and launch-checklist files demonstrate answers with units, conditions, file scope, version and page/image source. Their original PDF/PNG files can be previewed and downloaded.
- Question records show and filter the originating entry. Ask a question is now a formal internal entry, so its questions are recorded as Internal assistant. This supersedes the v1.0 admin-test exclusion rule for this menu.

In Admin view → Ask a question, enter "What is the internal launch checklist?" or "What is the power rating of Demo D-450?" and open the source reference. In Partner view, the internal-only checklist must not be returned.

## Run locally

```sh
python3 -m http.server 4182 --bind 127.0.0.1
```

Open http://127.0.0.1:4182/ from this folder. A web server is required; opening index.html directly will not load the mock directories. No build or package installation is required.

## Included flows

- Document upload (multiple files), required language, language/status filters, processing, publication, version replacement and original-file download.
- Smart help setting with account/country union availability and searchable multi-selects.
- Admin internal questions and question records.
- Draggable Smart help entry on the partner dashboard.
- Relevant-file language priority: question language, Portal account language, then English.

## Prototype boundaries

All accounts, documents and answers are sample data. No production services, WeKnora, live AI or Portal APIs are connected. Browser storage keeps local edits and uploaded files; uploads are not sent to a server. Uploaded PDFs/images are stored and previewed, but their content is not extracted or understood by a model. Their simulated processing status does not certify successful production parsing. Multimodal answers are canned examples for the included samples, not live visual analysis.

This is a public, client-only prototype: personas, entry switches and file-scope filters demonstrate intended behavior, not real authentication or a server security boundary. All bundled "Internal" samples are fictional and publicly downloadable. Do not use it as a confidential document service.

Legacy v1.0 seeded documents have no original binary; the three v1.1 sample files do. Question-record CSV export remains a product requirement and is not implemented. Language detection is a limited local heuristic, and language options are illustrative. Existing local v1.0 uploads migrate to Internal; known original seed documents use both labels. Old v1.1 External documents migrate to both labels to preserve their previous internal-and-external availability. This local demo migration is not a production migration plan.

This repository contains the runnable static demo only. It excludes credentials, source-audit snapshots, node_modules and other workspace projects.

## Validation

- 2026-12-08: JavaScript syntax check and scope/history/status/language helper checks passed.
- Browser checks: batch PDF + PNG selection/upload, default Internal + Unpublished, adding External requires re-review, external no-match vs internal checklist answer, datasheet/graph source previews. These earlier checks preceded the admin-entry consolidation.
- The embedded Partner dashboard assets and its existing styles are unchanged.

### Entry consolidation (2026-12-09)

- Removed the standalone Internal view and its preview personas.
- Renamed Test a question to Ask a question throughout Admin view.
- Removed all suggested-question cards and the test-entry selector from this page. The Partner Smart help suggestions remain unchanged.
- Ask a question uses Internal-tagged published files and creates internal question records.
- Partner Smart help retains its New chat control; file-scope selection, upload and management behavior is retained.

Verified on 2026-12-09: JavaScript syntax, 12 entry/publication/record/isolation checks, browser empty-state without suggestions, internal answer with source, internal record creation, and unchanged Partner suggestions.

### Responsive Ask a question layout (2026-12-09)

The Ask page fills the admin workspace instead of inheriting the old 810px left-aligned dialog. Its header and composer stay visible; only the message history scrolls. The reading column and composer are centered with a maximum reading width, while the page background fills the available area. Below 900px the Knowledge center menu becomes a horizontally scrollable row, keeping the active item in view. All layout overrides are limited to the Ask page.

Browser checks covered 1920×992, 1440×900, 1280×720, 768×1024, 390×844 and 844×390. At each size: no outer horizontal or vertical overflow, workspace filled, content centered, composer and Send visible. A three-answer history in the short landscape viewport scrolls inside the history area.

### Simplified Ask page (2026-12-09)

Removed the entire top scope strip, including "Published files tagged Internal" and the admin New chat button. Internal-file filtering is still enforced by the prototype logic. The chat layout now has three rows: history, composer and prototype footer. Availability remains the existing union in this prototype; its change to intersection is documented in the PRD only.

### Per-answer Partner feedback (2026-12-09)
Each completed Partner Smart help answer includes “Was this helpful?” with mutually exclusive Yes / No buttons below its references. Select the other option to change feedback, or click the selected option to cancel. Feedback updates only its answer and preserves the current question draft, focus and scroll position. No dialog or reason form is shown.

Each answer links to its own question record; feedback and its timestamp are saved in the browser and shown in Admin → Question records and record details. Existing unrated external records display Not rated; internal records display — and Admin Ask a question has no feedback controls. This remains a client-side English prototype, with no production feedback API.
