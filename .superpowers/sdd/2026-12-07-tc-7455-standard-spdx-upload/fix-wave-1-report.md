# Fix wave 1 report

Status: PASS

## Change

SPDX package normalization now accepts only exact `vers:<type>/<version>` expressions. Wildcards, exclusions, comparators, unions, bracket ranges, and empty or malformed VERS values are rejected. Normal non-VERS versions and OCI image parsing remain unchanged.

## TDD evidence

- RED: `rtk proxy /home/linuxbrew/.linuxbrew/bin/mvn -B -Dtest=SpdxParsingServiceTest test` exited 1 after the regression tests were added. The suite ran 17 tests with 2 failures: `parse_rejectsWildcardPurlVersion` and `parse_rejectsExclusionPurlVersion`, both because no exception was thrown.
- GREEN: The same focused command exited 0 with 17 tests, 0 failures, 0 errors, and 0 skipped.
- Diff hygiene: `rtk git diff --check` exited 0.

## Files changed

- `src/main/java/com/redhat/ecosystemappeng/exploitiq/service/SpdxParsingService.java`
- `src/test/java/com/redhat/ecosystemappeng/exploitiq/service/SpdxParsingServiceTest.java`

The Maven wrapper was unavailable in this worktree, so the equivalent installed Maven executable was used for the RED/GREEN runs.
