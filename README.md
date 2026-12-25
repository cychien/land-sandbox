# land sandbox (throwaway prototype)
<!-- This sandbox contains fixtures for testing the land workflow. -->
<!-- Workflow test files are organized under content/, design/, notes/, and src/. -->

## CI drill fixtures

- `src/PASS` contains `ok` and serves as the fixture for the passing scenario. The CI `test` job passes when `src/FAIL` is absent.
- `src/FAIL` contains `broken`. Its presence makes the CI `test` job fail, which exercises the merge gate.
