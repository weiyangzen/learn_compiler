# Research: sources/mold/third-party/tbb/cmake/android/test_launcher.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/android/test_launcher.cmake`
Pushes test binaries and shared libraries to the Android device, chmods the staging directory, and executes the test with `LD_LIBRARY_PATH` set to that directory. It depends on `BINARIES_PATH` and `TEST_NAME` being set by the caller and uses the macros from `environment.cmake`. Risk is limited observability and brittle glob-based deployment of all `.so*` files.
