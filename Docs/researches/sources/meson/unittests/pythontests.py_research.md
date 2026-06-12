# Research: sources/meson/unittests/pythontests.py

## Purpose
This file defines `PythonTests`, a Meson unittest suite for Python module integration. It validates Python interpreter discovery failures, source distribution behavior for projects using the Python module, byte-compilation during install, and Windows limited-API extension linking.

## Important APIs/Data Structures
- `PythonTests(BasePlatformTests)` uses the test harness to configure, build, install, and run Meson commands.
- `_test_bytecompile(py2=False)` is the main shared helper for byte-compilation assertions.
- Meson APIs under test include `mesonbuild.modules.python.PythonModule`, `detect_c_compiler()`, `MachineChoice`, and `TemporaryDirectoryWinProof`.
- External inspection uses Python cache file layout (`__pycache__`, `sys.pycache_prefix`, `.pyc` naming), import extension suffixes, and Windows binary dependency tools.

## Control Flow
`test_bad_versions()` runs a Python fixture under Ninja and expects Meson to raise `SkipTest` when the configured Python command is invalid or not actually Python. `test_dist()` creates a temporary minimal Meson project importing the Python module, initializes it as a git repository, configures it, and runs `meson dist`.

`_test_bytecompile()` configures the Python extension-module fixture with byte-compilation enabled, builds and installs it, walks the install directory, and checks that each `.py` file has the expected compiled cache outputs. `test_bytecompile_multi()` and `test_bytecompile_single()` choose the expected mode based on whether Python 2 is available. `test_limited_api_linked_correct_lib()` runs only on Windows, builds a limited-API extension, then uses `dumpbin` or `objdump` to verify linkage against `python3.dll`.

## Dependencies
The file depends on `glob`, `os`, `pathlib`, `shutil`, `subprocess`, `sys`, and `unittest`. It imports `Backend`, `git_init`, `BasePlatformTests`, helper decorators, compiler detection, Meson machine choice, Windows-proof temporary directories, platform checks, and the Python module implementation.

External dependencies include a working C compiler, Python installations, optional Python 2 discovery, git for `dist`, Ninja for `test_bad_versions`, and Windows binary inspection tools for the limited-API test.

## Integration Points
The suite integrates Meson's Python module with interpreter discovery, extension module builds, install byte-compilation, distribution packaging, and platform-specific Python ABI linkage. It also checks that compiler identity affects expected installed-cache counts in MSVC Python 2/3 shared-directory cases.

## Risks
- Python 2 availability changes which byte-compilation branch runs, so coverage varies by host.
- Python cache path behavior differs with `sys.pycache_prefix`, Python version, and Windows path semantics.
- The limited-API linkage test depends on the ordering of `importlib.machinery.EXTENSION_SUFFIXES` and the presence of `dumpbin` or `objdump`.
- Dist tests require temporary git initialization and a functional Meson dist workflow.

## Test/Build Signals
Passing tests signal that invalid Python interpreters are handled as skips, Python-module projects can be packaged, installed Python files are byte-compiled correctly for available interpreters, and Windows limited-API extensions link against the stable `python3.dll` dependency. Failures usually indicate regressions in Python module discovery, install scripts, ABI/linkage handling, or host Python layout assumptions.
