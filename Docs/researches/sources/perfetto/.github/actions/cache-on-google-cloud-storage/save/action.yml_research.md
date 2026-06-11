# Research: sources/perfetto/.github/actions/cache-on-google-cloud-storage/save/action.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/actions/cache-on-google-cloud-storage/save/action.yml`
- Purpose: composite GitHub action wrapper for save mode of the shared GCS cache script.
- Key symbols/deps: inputs `directory`, `cache_key`, optional `exclude_files`; invokes the same shell script with `INPUT_ACTION=save`.
- Integration/risk/study: overwrites existing entries for the same key, so workflow-side key design determines cache isolation and churn.
