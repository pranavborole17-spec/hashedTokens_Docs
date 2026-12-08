# Checkpoint: WebView format validation tests (PID076)

- Date (ISO): <date>
- Tests commit: <link to the commit on tmp in your GitLab repo>
- Test file: <link to webview_format_tests.rs at that commit>
- EDMS base commit: <hash> (branch latest)
- Notes: <link to the notes under docs/>

## How to run
1. Check out the EDMS base commit above.
2. Copy webview_format_tests.rs into backend/compute/tests/
3. From backend/compute run: cargo test --test webview_format_tests
4. Expected: 2 passed, 3 ignored (known gaps)
5. Add -- --ignored to see the three known gaps fail

## What is covered
Five tests of validate_webview_format. validate.rs is not changed.