# Research: sources/rust/src/ci/github-actions/jobs.yml

## Purpose
This YAML file defines Rust CI job metadata loaded dynamically from `ci.yml`, including runner classes, shared environment sets, PR jobs, try jobs, optional jobs, and auto-merge-required jobs.

## Important APIs/Data Structures
Top-level structures are `runners`, `envs`, `jobs`, `pr`, `try`, `optional`, and `auto`. YAML anchors define reusable runner templates such as Linux, macOS, Windows, AArch64, and CodeBuild variants. Job entries define `name`, inherited runner settings, `env`, `doc_url`, `continue_on_error`, `free_disk`, `only_on_channel`, and CodeBuild flags.

## Control Flow
There is no executable control flow, but the CI generator consumes these definitions to instantiate GitHub Actions jobs. PR jobs inherit PR environment, try jobs inherit production-like try environment, and auto jobs inherit production deployment settings.

## Dependencies
It depends on the surrounding GitHub Actions workflow and citool logic that interprets anchors, inherited environments, runner labels, and job sections.

## Integration Points
Many scripts in this work item are referenced through `IMAGE`, `DOCKER_SCRIPT`, `SCRIPT`, deployment variables, toolstate upload variables, and runner disk settings. `setup-environment.sh` and `run-build-from-ci.sh` interpret these job variables.

## Risks
YAML anchor misuse or divergent PR/auto job definitions can silently change CI coverage. Environment strings are command-like and can break if quoting or line folding changes.

## Test/Build Signals
Signals are generated CI jobs matching expected names/runners, PR and auto equivalence checks passing, and jobs invoking the intended Docker or host scripts.
