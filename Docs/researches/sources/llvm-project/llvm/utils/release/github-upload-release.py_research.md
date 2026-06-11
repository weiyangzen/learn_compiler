# Research: sources/llvm-project/llvm/utils/release/github-upload-release.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/release/github-upload-release.py`
- Purpose: manages GitHub releases for `llvm/llvm-project`: creating release pages, uploading assets, checking release-manager permissions, and revealing download links once matching assets exist.
- Key symbols/config: `release_links` is the core manifest of expected downloadable artifacts; `generate_download_links()` emits them hidden inside HTML comments; `create_release()`, `upload_files()`, and `uncomment_download_links()` implement the subcommands.
- Dependencies / risks / study notes: depends on PyGithub and GitHub tokens; message generation embeds policy/explanation text directly in the release body; correctness of link un-hiding depends on asset filenames exactly matching `release_links`; API property assumptions like `release.assets`, `release.body`, and `release.title` are a maintenance risk if PyGithub changes.
