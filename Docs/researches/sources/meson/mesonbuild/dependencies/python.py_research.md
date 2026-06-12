# Research: sources/meson/mesonbuild/dependencies/python.py

## Purpose

`python.py` implements Python-related dependency detection: Python C API dependencies, pybind11, and NumPy. It supports interpreter introspection, PEP 739 `build-details.json`, pkg-config, system/sysconfig-style discovery, and Apple framework fallback.

## Important APIs/Data Structures

- `Pybind11ConfigToolDependency` and `NumPyConfigToolDependency` wrap `pybind11-config` and `numpy-config`.
- `PythonBuildConfig` reads and validates PEP 739 build config data and expands relative paths against `base_prefix`.
- `BasicPythonExternalProgram` extends `ExternalProgram` and runs `mesonbuild.scripts.python_info.py` to collect interpreter metadata.
- `_PythonDependencyBase` stores Python version/platform/ABI state and implements `find_libpy()`, Windows architecture mapping, Windows link argument construction, and libpython lookup.
- `PythonPkgConfigDependency`, `PythonFrameworkDependency`, and `PythonSystemDependency` expose three concrete Python dependency mechanisms.
- `python_factory()` builds dependency candidates, optionally using a supplied interpreter from Meson's Python module.

## Control Flow

`BasicPythonExternalProgram.sanity()` either validates a supplied build config or executes `python_info.py` with distutils forced to stdlib, parses JSON, and checks that `python2` or `python3` names match the discovered version. `PythonBuildConfig` rejects unsupported schema versions and converts known path fields, such as headers and libpython paths, to absolute paths.

`_PythonDependencyBase` derives version, platform, freethreaded ABI, and whether extension modules should link libpython. For Python before the modern `-embed` split, it mirrors distutils behavior by using the `embed` kwarg only when needed. It also adds `Py_GIL_DISABLED` for freethreaded Windows installs where headers do not define it.

Pkg-config detection constructs a module name like `python-3.12` or `python-3.12-embed`, searches only the interpreter's `LIBPC` or build-config `c_api.pkgconfig_path`, applies sysroot prefixing when needed, and avoids falling back to unrelated system `.pc` files. For Python < 3.8 non-embed extension use, it clears link args. Darwin framework prefixes from Xcode may add rpath flags.

System detection handles iOS framework linking, general libpython lookup, Windows import/static/dll library naming including limited API and freethreaded suffixes, architecture mismatch rejection, header include paths from build config or introspection, and a final `Python.h` header check. The factory returns pkg-config, system, and, when requested, extra-framework candidates.

## Dependencies

The module depends on Meson's dependency base classes, config-tool/pkg-config/framework backends, machine and compiler detection, Python introspection script output, `ExternalProgram`, option state, sysroot path helpers, `destdir_join`, version comparison, and filesystem checks.

## Integration Points

`packages['python3']`, `packages['pybind11']`, and `packages['numpy']` register these dependencies. The Python module can pass a specific `BasicPythonExternalProgram` into `python_factory()`, ensuring dependency lookup matches the interpreter chosen by the user. The resulting dependency provides include paths, libpython link args when required, and version/platform metadata for extension targets.

## Risks

Python installations vary widely: virtualenvs, PyPy, MinGW, Windows debug builds, freethreaded builds, framework builds, iOS, and relocated installs all have special cases. Pkg-config lookup intentionally refuses unrelated fallback paths, which can produce not-found results for relocated Pythons. Darwin build config support is explicitly rejected. Windows limited API and static library key selection depends on build config completeness. Header verification may fail if sysroot or include path rewriting is incomplete.

## Test/Build Signals

Signals include interpreter introspection success/failure, PEP 739 build config path expansion, pkg-config lookup from `LIBPC`, system fallback without libpython, embed and non-embed behavior before and after Python 3.8, Windows architecture mismatch messages, freethreaded Windows compile defines, iOS framework link args, `Python.h` checks, and pybind11/NumPy config-tool include output.
