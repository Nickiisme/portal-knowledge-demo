# Portal Knowledge Demo

Interactive prototype v1.1 for Portal document management and Smart help. Switch between Partner view, Internal view and Admin view with the top controls.

Live demo: https://nickiisme.github.io/portal-knowledge-demo/

## v1.1 flows

- File scope is a multi-select field: Internal, External or both, with at least one selected. Uploads default to Internal and Unpublished. Admins can filter by multiple scopes (OR) and edit the labels. Adding External requires publication again; removing a label revokes the corresponding entry.
- Partner view and the External Portal test scope search only published External files. Internal view and internal tests search published files tagged Internal. A dual-tagged file is available in both entries; a file tagged External only is not available in the internal entry. Switching entries clears the live conversation.
- Internal view has Operations, Sales and a No internal access preview persona. Operations/Sales can upload and download; publication and classification controls remain in Admin view.
- Batch upload supports PDF, JPG, JPEG, PNG, TXT, MD and DOCX, per-file names, required batch language and common file-scope selections. Original upload bytes remain in local IndexedDB.
- Included fictional datasheet, chart and launch-checklist files demonstrate answers with units, conditions, file scope, version and page/image source. Their original PDF/PNG files can be previewed and downloaded.
- Question records show and filter the originating entry. Admin test questions are excluded.

Try the same question, "What is the internal launch checklist?", with the two Test entry options. Only Internal assistant returns the checklist. In Internal view try the suggested datasheet and temperature-curve questions; open their source references.

## Run locally

```sh
python3 -m http.server 4182 --bind 127.0.0.1
```

Open http://127.0.0.1:4182/ from this folder. A web server is required; opening index.html directly will not load the mock directories. No build or package installation is required.

## Included flows

- Document upload (multiple files), required language, language/status filters, processing, publication, version replacement and original-file download.
- Assistant settings with account/country union availability and searchable multi-selects.
- Admin question testing and question records.
- Draggable Smart help entry on the partner dashboard.
- Relevant-file language priority: question language, Portal account language, then English.

## Prototype boundaries

All accounts, documents and answers are sample data. No production services, WeKnora, live AI or Portal APIs are connected. Browser storage keeps local edits and uploaded files; uploads are not sent to a server. Uploaded PDFs/images are stored and previewed, but their content is not extracted or understood by a model. Their simulated processing status does not certify successful production parsing. Multimodal answers are canned examples for the included samples, not live visual analysis.

This is a public, client-only prototype: personas, entry switches and file-scope filters demonstrate intended behavior, not real authentication or a server security boundary. All bundled "Internal" samples are fictional and publicly downloadable. Do not use it as a confidential document service.

Legacy v1.0 seeded documents have no original binary; the three v1.1 sample files do. Question-record CSV export remains a product requirement and is not implemented. Language detection is a limited local heuristic, and language options are illustrative. Existing local v1.0 uploads migrate to Internal; known original seed documents use both labels. Old v1.1 External documents migrate to both labels to preserve their previous internal-and-external availability. This local demo migration is not a production migration plan.

This repository contains the runnable static demo only. It excludes credentials, source-audit snapshots, node_modules and other workspace projects.

## Validation (2026-12-08)

- JavaScript syntax check and 15 scope/history/status/language helper checks passed.
- Browser checks: batch PDF + PNG selection/upload, default Internal + Unpublished, adding External requires re-review, external no-match vs internal checklist answer, datasheet/graph source previews, no-access persona, internal upload/download controls without admin publishing controls.
- The embedded Partner dashboard assets and its existing styles are unchanged.
