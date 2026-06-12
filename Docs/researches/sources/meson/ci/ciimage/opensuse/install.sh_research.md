# Research: sources/meson/ci/ciimage/opensuse/install.sh

## Purpose
Provisioning script for the Meson `opensuse` Docker CI image.

## Important APIs/Data Structures
Important shell interfaces are `set -e`, sourcing `/ci/common.sh` when present, package arrays, package-manager invocations through zypper, calls to `install_minimal_python_packages` or `install_python_packages`, and edits/appends to `/ci/env_vars.sh`. Representative packages include: python3-pip, python3, python3-devel, python3-setuptools, ninja, make, git, autoconf, automake, patch, libjpeg-devel, elfutils, gcc, gcc-c++, gcc-fortran, gcc-objc, gcc-obj-c++, vala.

## Control Flow
Docker runs this script during image build after copying it to `/ci/install.sh`. The script updates the base system, installs compilers/interpreters/libraries, installs Python test dependencies, performs any language-specific prefetch/build steps, adjusts environment variables, and cleans package caches to reduce image size.

## Dependencies
Depends on the selected base image, its package manager and repositories, network access for package downloads and language registries, `/ci/common.sh`, Python/pip, and any external installers explicitly invoked by the script.

## Integration Points
Integrates with `image.json` metadata and `build.py`-generated Dockerfiles. Downstream GitHub workflows source `/ci/env_vars.sh` and run Meson's test scripts inside the resulting image.

## Risks
Risks include repository churn, unpinned package versions, external download availability, large image sizes, distribution policy changes such as Python externally-managed markers, and cleanup removing tools needed by downstream tests.

## Test/Build Signals
Signals are successful Docker image build, successful `build.py -t test opensuse` execution if a test command exists, and downstream CI jobs passing when using the image.
