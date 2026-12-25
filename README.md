# land sandbox (throwaway prototype)
<!-- This sandbox contains fixtures for testing the land workflow. -->
<!-- Workflow test files are organized under content/, design/, notes/, and src/. -->

## CI drill fixtures

- `src/OK` contains `ok` and is the fixture for the passing scenario. The CI `test` job passes when `src/FAIL` is absent.
- `src/FAIL.fixture` contains `broken`. To exercise the merge gate in a disposable checkout, copy it to `src/FAIL` and run `test ! -f src/FAIL`.

Changed from a second worktree on 2026-12-25.
