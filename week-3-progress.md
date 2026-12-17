# Week 3 Progress – C++ Application, Testing & Documentation

**Period:** 09/12 – 18/12<br>
**Status:** ✅ Completed – [v1.0 released](https://github.com/bartuguzelce/system-project/releases/tag/v1.0). Presentation preparation is in progress.

## Completed
- [x] Built the C++17 CLI with CMake inside Docker. Added the `./sis` wrapper to run commands in the application container ([#25](https://github.com/bartuguzelce/system-project/issues/25), [PR #38](https://github.com/bartuguzelce/system-project/pull/38)).
- [x] Connected to PostgreSQL with libpqxx, created the `students` table and implemented `add`, `list`, `update` and `delete` with parameterized queries and transactions ([#26](https://github.com/bartuguzelce/system-project/issues/26), [#27](https://github.com/bartuguzelce/system-project/issues/27), [#28](https://github.com/bartuguzelce/system-project/issues/28), [PR #39](https://github.com/bartuguzelce/system-project/pull/39)).
- [x] Added input validation, error messages and timestamped logs in `logs/sis.log`. Implemented `reset.sh` with a confirmation prompt before deleting the data volume ([#29](https://github.com/bartuguzelce/system-project/issues/29), [#30](https://github.com/bartuguzelce/system-project/issues/30), [#34](https://github.com/bartuguzelce/system-project/issues/34), [PR #40](https://github.com/bartuguzelce/system-project/pull/40)).
- [x] Added GoogleTest unit tests and PostgreSQL integration tests using a separate `sis_test` database. Both suites run with `./scripts/test.sh all` ([#31](https://github.com/bartuguzelce/system-project/issues/31), [#32](https://github.com/bartuguzelce/system-project/issues/32), [PR #41](https://github.com/bartuguzelce/system-project/pull/41)).
- [x] Set up GitHub Actions to run ShellCheck, build the image, run `start.sh` twice, run the tests, exercise all four CLI operations and check stop/reset ([#33](https://github.com/bartuguzelce/system-project/issues/33), [PR #41](https://github.com/bartuguzelce/system-project/pull/41)).
- [x] Wrote `MANUAL.md` and updated `README.md` and `INSTALL.md` with setup instructions, CLI examples and test commands ([#35](https://github.com/bartuguzelce/system-project/issues/35), [PR #41](https://github.com/bartuguzelce/system-project/pull/41)).
- [x] Fixed two bugs found during final testing: the CLI now rejects missing option values such as `--name --surname`, and a failed `start.sh` removes only the resources it created and keeps existing data ([#42](https://github.com/bartuguzelce/system-project/issues/42), [#43](https://github.com/bartuguzelce/system-project/issues/43), [PR #44](https://github.com/bartuguzelce/system-project/pull/44)).
- [x] Published the image on [Docker Hub](https://hub.docker.com/r/bartugzlc/sis-project-app/tags) with the `v1.0` and `latest` tags for amd64 and arm64.
- [x] Merged `develop` into `main`, tagged `v1.0` and published the [GitHub release](https://github.com/bartuguzelce/system-project/releases/tag/v1.0) ([#36](https://github.com/bartuguzelce/system-project/issues/36), [PR #45](https://github.com/bartuguzelce/system-project/pull/45)).

## Numbers
- 16 commits excluding merges, 13 issues closed, 6 pull requests merged, 6 self-reviews.
- 29 tests pass (21 unit tests and 8 integration tests), plus a Docker regression test for failed starts.
- CI is green on both `develop` and `main`.

## Problems & Lessons Learned
- Turkish names such as `Ömer` caused the columns in `./sis list` to shift. I was measuring the length in bytes. I [fixed the padding](https://github.com/bartuguzelce/system-project/commit/3ddd255) by counting UTF-8 characters and reused the same function for input validation.
- To test rollback, I changed a student's name and email in one update. The email belonged to another student, so PostgreSQL rejected it. The [integration test](https://github.com/bartuguzelce/system-project/blob/7189db6/tests/integration/test_database.cpp#L102-L115) checks that the original name and email both remain unchanged.
- Rebuilding the application replaces its container. I mounted `./logs` from the host so the log survives each restart.
- The first CI run on PR #41 failed because the test files had not been committed to the branch. CI caught it before the merge. Lesson: check `git status` before opening a PR.

## Remaining Tasks
- [ ] Package the project as a ZIP file and submit it through Blackboard (18/12).
- [ ] Prepare the slides, rehearse the live CRUD demo and review likely questions about the network, volume and transactions ([#37](https://github.com/bartuguzelce/system-project/issues/37)).