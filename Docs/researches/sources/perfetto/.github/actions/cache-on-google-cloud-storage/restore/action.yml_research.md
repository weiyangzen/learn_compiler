# Research: sources/perfetto/.github/actions/cache-on-google-cloud-storage/restore/action.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/actions/cache-on-google-cloud-storage/restore/action.yml`
- Purpose: composite GitHub action wrapper for restore mode of the shared GCS cache script.
- Key symbols/deps: inputs `directory`, `cache_key`, optional `exclude_files`; output `cache_hit`; runs `cache_on_google_storage_action.sh` with `INPUT_ACTION=restore`.
- Integration/risk/study: thin adapter only; behavior and failure modes mostly live in the shell script.
