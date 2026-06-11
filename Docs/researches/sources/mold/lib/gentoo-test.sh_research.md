# Research: sources/mold/lib/gentoo-test.sh

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/gentoo-test.sh`
- Purpose: empirical integration test harness that builds a chosen Gentoo package inside Podman once with mold and once with system `ld`, then stores logs under `gentoo/$git_hash/{success,failure}`.
- Important symbols/config: builds/uses `mold-gentoo` image, extracts git hash from `./dist/mold --version`, skips known broken `dev-libs/concurrencykit`.
- Dependencies/integration: operational script for broader ecosystem validation, not core build.
- Risks/study notes: depends on a prebuilt `./dist/mold`; command strings are large and shell-quoted inline; compares behavior informally through success/failure logs, not structured diffs.
