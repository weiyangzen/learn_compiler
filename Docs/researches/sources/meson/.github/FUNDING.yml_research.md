# Research: sources/meson/.github/FUNDING.yml

## Purpose
GitHub Sponsors funding metadata for the Meson repository.

## Important APIs/Data Structures
Important keys are `github` with the sponsor handle list and `custom` with Meson's donation page URL.

## Control Flow
GitHub reads this YAML metadata and displays funding links in repository UI. There is no executable control flow in the repository build.

## Dependencies
Depends on GitHub's FUNDING.yml schema and the availability of referenced sponsor/donation URLs.

## Integration Points
Integrates with GitHub repository presentation rather than Meson's build or test code.

## Risks
Risks are stale sponsor handles or donation links; malformed YAML would prevent GitHub from showing funding metadata.

## Test/Build Signals
Signal is GitHub rendering the Sponsor/Funding links; it has no local build signal.
