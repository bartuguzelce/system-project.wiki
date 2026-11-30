# Week 1 Progress – Planning & Setup

**Period:** 25/11 – 01/12
**Status:** ✅ Completed

## Completed
- [x] GitHub repository created with school email (main + develop branches)
- [x] Branch protection ruleset: direct push to main/develop blocked, PRs required
- [x] Milestones created for Week 1, 2 and 3
- [x] GitHub Projects board (SIS Project) with Todo / In Progress / In Review / Done
- [x] PR template with self-review checklist (#3, PR #7)
- [x] Initial directory structure: src/, include/, tests/, scripts/ (#2, PR #8)
- [x] Development environment set up and documented in INSTALL.md (#1, PR #9)
- [x] README with overview, architecture diagram and tech stack (#4, PR #10)
- [x] start.sh / stop.sh skeletons, shellcheck clean (#5, PR #11)
- [x] Dockerfile skeleton + .dockerignore, image builds successfully (#6, PR #12)
- [x] Docker Hub account with school email

## Numbers
- 6 issues closed, 6 pull requests merged, 6 self-reviews

## Problems & Lessons Learned
- A commit was accidentally made on `develop` instead of a feature branch. The ruleset blocked the push; the commit was moved to the feature branch with `git branch -f` and pushed with `--force-with-lease`. Lesson: always check `git status` before committing.
- `docker build` failed because the Docker daemon was not running. Lesson: make sure Docker Desktop is running before using Docker commands (and before the demo).
- Development machine is Apple Silicon (arm64). The final Docker image will be built for both amd64 and arm64.

## Plan for Week 2
- PostgreSQL container with a named volume
- Implement start.sh, stop.sh and status.sh with real Docker commands
- Database readiness check with `pg_isready`
- `.env.example` for environment variables
- First image push to Docker Hub