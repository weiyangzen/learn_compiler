# Research: sources/perfetto/.github/actions/cache-on-google-cloud-storage/cache_on_google_storage_action.sh

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/actions/cache-on-google-cloud-storage/cache_on_google_storage_action.sh`
- Purpose: shared implementation for GitHub composite actions that save/restore tarball caches to GCS.
- Key symbols/deps: `do_restore_cache`, `do_save_cache`, `set_github_output`, `main`; depends on `gcloud storage cp`, `tar`, GitHub Actions env vars, and a regex gate on `INPUT_CACHE_KEY`.
- Integration/risk/study: cache archives are intentionally uncompressed and can exclude paths via `--exclude-from`; restore is conservative (`--keep-old-files`) to avoid overwriting repo-managed files, but cache correctness depends on callers supplying stable keys and valid ignore lists.
