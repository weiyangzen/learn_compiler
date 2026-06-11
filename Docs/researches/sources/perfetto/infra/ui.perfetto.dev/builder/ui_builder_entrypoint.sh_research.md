# Research: sources/perfetto/infra/ui.perfetto.dev/builder/ui_builder_entrypoint.sh

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/ui.perfetto.dev/builder/ui_builder_entrypoint.sh`
- Purpose: Cloud Build/Docker entrypoint for building and uploading Perfetto UI channels.
- Important logic: fetches full history from shallow clone, maps `autopush|canary|stable` branches directly to channels and everything else to `release`, then runs `python3 -u ui/release/build_channel.py --channel="$CHANNEL" --upload`.
- Integration role: common builder behavior for mainline, release-branch, and channel deployments.
- Risks: assumes `build_channel.py` handles upload side effects; `git fetch --unshallow` requires network/full-history availability.
- Study notes: release mode intentionally avoids mutating shared root assets per comment.
