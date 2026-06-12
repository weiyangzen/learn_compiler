# Research: sources/meson/ci/ciimage/build.py

## Purpose
Docker image builder/tester/publisher helper for Meson's CI images. It reads per-image metadata, generates Docker build context files, builds tagged images, and runs image tests.

## Important APIs/Data Structures
Important classes are `ImageDef`, `BuilderBase`, and `Builder`. `ImageDef` validates `image.json` keys (`base_image`, `env`, optional `args`). `BuilderBase` validates image directories and locates `docker` and `git`. `Builder` generates `env_vars.sh` and `Dockerfile`, copies image files, tags builds as `mesonbuild/<image>:latest` and with the current git hash, and dispatches build/test targets from command-line arguments.

## Control Flow
CLI parsing selects a target such as build or test and an image directory. Build flow creates a temporary directory, copies the image install script and common helpers, writes environment exports including `CI_ARGS`, generates a Dockerfile, reads the current commit hash with git, and runs `docker build`. Test flow runs the built image with the generated or provided test command.

## Dependencies
Depends on Python `json`, `argparse`, `stat`, `textwrap`, `shutil`, `subprocess`, `TemporaryDirectory`, `Path`, Docker CLI, Git CLI, image `image.json`, image `install.sh`, and shared `common.sh`.

## Integration Points
Used by `.github/workflows/images.yml` to build and test all CI images, and by developers maintaining Docker images under `ci/ciimage`.

## Risks
Risks include relying on Docker/Git being on PATH, mutating `image_def.env` while generating shell exports, quoting environment values directly into shell, unpinned base images, and build/test failures surfacing only as generic subprocess errors.

## Test/Build Signals
Signals are successful `./ci/ciimage/build.py -t build <id>` and `-t test <id>` runs, Docker tags present locally, and image workflow matrix jobs passing.
