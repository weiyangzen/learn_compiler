# Research: sources/meson/ci/ciimage/cuda-cross/image.json

## Purpose
Defines metadata for the Meson `cuda-cross` Docker CI image consumed by the CI image builder.

## Important APIs/Data Structures
Important keys are `base_image` (`ubuntu:22.04`), optional `args` (['--only', 'cuda', '--cross', 'cuda-cross.json']), and `env` (CI, MESON_CI_JOBNAME). The JSON object is loaded by `ImageDef` in `ci/ciimage/build.py`.

## Control Flow
The image builder reads this file, validates required keys, injects `env` values into `/ci/env_vars.sh`, converts `args` into `CI_ARGS`, then builds and tests a Docker image using the sibling `install.sh`.

## Dependencies
Depends on valid JSON, Docker base image availability, the adjacent `install.sh`, and `ci/ciimage/build.py` validation rules.

## Integration Points
Integrates a specific Linux/container environment into `.github/workflows/images.yml` and workflows that source `/ci/env_vars.sh` and run `run_tests.py`.

## Risks
Risks include mutable base images, stale package assumptions in the sibling install script, and env or args values that no longer match CI workflow expectations.

## Test/Build Signals
Signals are successful `./ci/ciimage/build.py -t build cuda-cross` and `-t test cuda-cross` runs plus downstream CI jobs that source `/ci/env_vars.sh`.
