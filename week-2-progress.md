# Week 2 Progress – Docker & Bash

**Period:** 02/12 – 08/12<br>
**Status:** ✅ Completed

## Completed
- [x] Added `.env.example`, excluded `.env` from Git and documented the settings in `INSTALL.md` ([#13](https://github.com/bartuguzelce/system-project/issues/13), [PR #19](https://github.com/bartuguzelce/system-project/pull/19)).
- [x] Made `start.sh` create the private bridge network and named volume only when missing ([#14](https://github.com/bartuguzelce/system-project/issues/14), [PR #20](https://github.com/bartuguzelce/system-project/pull/20)).
- [x] Started `postgres:latest` with persistent storage and added a 30-second readiness check using `pg_isready` over TCP ([#15](https://github.com/bartuguzelce/system-project/issues/15), [PR #21](https://github.com/bartuguzelce/system-project/pull/21)).
- [x] Built the application image in `start.sh` and verified that `sis-app` could reach `sis-db:5432` over the private network ([#16](https://github.com/bartuguzelce/system-project/issues/16), [PR #22](https://github.com/bartuguzelce/system-project/pull/22)).
- [x] Implemented `stop.sh` to remove the containers and network while keeping the data volume. Added `status.sh` to report the state of each resource and database readiness ([#17](https://github.com/bartuguzelce/system-project/issues/17), [PR #23](https://github.com/bartuguzelce/system-project/pull/23)).
- [x] Added `push.sh` and published the first [Docker Hub image](https://hub.docker.com/r/bartugzlc/sis-project-app/tags) as `v0.1` and `latest` for both amd64 and arm64 ([#18](https://github.com/bartuguzelce/system-project/issues/18), [PR #24](https://github.com/bartuguzelce/system-project/pull/24)).

## Numbers
- [10 commits](https://github.com/bartuguzelce/system-project/compare/d8acaf3...de7e25b) excluding merges, 6 issues closed, 6 pull requests merged, 6 self-reviews.

## Problems & Lessons Learned
- During the first database startup, PostgreSQL briefly accepts local socket connections before it accepts TCP connections. I used `pg_isready -h 127.0.0.1` so the script waits for the connection the application actually needs.
- When a container was missing, `docker container inspect` printed a blank line before it failed. This broke the layout of `status.sh`. I fixed it by using the output only when the command succeeds.
- I built the image on Apple Silicon. Docker Buildx let me publish both architectures under one tag and verify the amd64 build with `uname -m`.

## Plan for Week 3
- Build the C++ CLI with CMake and connect it to PostgreSQL with libpqxx.
- Implement student CRUD operations, transactions, input validation and logging.
- Add `reset.sh`, unit tests, integration tests and GitHub Actions.
- Finish the documentation, publish the final image and prepare the live demo.
