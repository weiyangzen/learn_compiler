# Research: sources/perfetto/tools/download_changed_screenshots.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/download_changed_screenshots.py`
Purpose: download changed Playwright screenshot artifacts from Perfetto CI. Important functions are `get_artifact_url`, `sanitize_attachment`, `sanitize_test_name`, and `handle_report`, which extracts a base64-embedded zipped Playwright report, decodes attachment paths, and downloads `*-actual.png` files into `test/data/ui-screenshots/...`. Dependencies are `urllib.request`, `zipfile`, `base64`, and the specific HTML/report structure used by Playwright CI artifacts. Integration role: developer convenience tool for syncing screenshot goldens from CI failures. Risks: tightly coupled to report HTML embedding and Playwright naming conventions; if report schema changes, extraction breaks.
