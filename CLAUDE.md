# CLAUDE.md

## About this project

This is a project containing pre-configured Dockerfiles for building and hosting DevContainer Docker images on GitHub.

- All Dev Container images should have the necessary tools for development
- Different configurations should be possible using build-time arguments
- Repository and the hosted Docker images are private

## Project structure

- ROOT
  - base
    - Dockerfile (shared base image — debian:trixie with all common tools)
    - devcontainer-claude.md (user-level CLAUDE.md, copied into all images)
  - [DOCKER_IMAGE_NAME]
    - Dockerfile (extends devcontainer-base with language-specific tools)
  - scripts
    - setup-claude.sh
    - ntfy-hook.sh
    - init-claude-mcp.sh
  - .github
    - workflows
      - build.yml
      - check.yml (PR build check — blocks merge on failure)
      - scheduled-refresh.yml (weekly cron — calls build.yml to rebuild with fresh dependencies)

## Dockerfile conventions

- Base image ends with `USER dev` and `ENV HOME=/home/dev` — child images that switch to `USER root` must also set `ENV HOME=/root`, and reset it back when switching to `USER dev`
- Use POSIX-compatible redirects in RUN (`>/dev/null 2>&1`, not `&>`) — Docker uses `/bin/sh` (dash)
- Base image is Debian Trixie — package names follow Trixie repos (e.g. `php8.4`, not `php8.3`)

## devcontainer-claude.md maintenance

- `base/devcontainer-claude.md` is the user-level CLAUDE.md installed at `~/.claude/CLAUDE.md` in all images
- Each variant Dockerfile appends its own tools section via `printf >> $HOME/.claude/CLAUDE.md`
- Keep this file in sync when adding/removing tools from the base Dockerfile

## CI/CD notes

- Both workflows use a two-job structure: `base` builds the base image with GHA cache, then `variants` runs the variant matrix jobs. Every image is built twice (Docker + no-docker) via the `INSTALL_DOCKER` build-arg: `base` runs 2 matrix jobs and `variants` runs 10 (5 × {docker, no-docker}); no-docker builds get a `-nodocker` tag suffix
- Variant jobs use a `registry:2` service container + `build-contexts` (via `matrix.build_contexts`) to remap FROM images to the local registry — no Dockerfile changes needed
- The flutter variant has a three-tier chain (base -> VNC -> flutter) with a conditional VNC rebuild step (`if: matrix.needs_vnc`)
- `build.yml` writes GHA cache (`cache-to`); `check.yml` only reads it (`cache-from`). Variant `cache-to` uses `ignore-error=true` and variants have a 60m timeout: on full rebuilds the GHA cache upload (after the image push) is throttled and took >14m for flutter
- `scheduled-refresh.yml` calls `build.yml` via `workflow_call` with `refresh: true`, which passes `APT_REFRESH=<run_id>` to the base builds (busting every layer so unpinned deps like apt, Claude Code, uv, Bun update); it only overwrites the existing `latest` tags (no new tags). A follow-up `cleanup` job (dataaxiom/ghcr-cleanup-action, SHA-pinned) deletes untagged image versions older than 4 weeks — don't swap it for actions/delete-package-versions, which deletes provenance/attestation child manifests and breaks tagged images. Pinned versions (`NODE_VERSION`, nvm, delta, Go, kubectl minor) still need manual bumps
- GHA cache scopes: `base`, `bun`, `php`, `rust`, `vnc`, `flutter` (plus `base-nodocker`, `bun-nodocker`, `php-nodocker`, `rust-nodocker`, `vnc-nodocker`, `flutter-nodocker` for the no-docker builds)

## Testing and validation

- Use `gh` CLI, and the `act` extension to test and validate the CI/CD: `gh act push`
- Use `docker` CLI to test and validate the Dockerfiles

## NEVER

- Push to main PR review
- Push to main testing CI/CD
- Push to main testing Dockerfiles
- Push to main updating documentation if necessary
- Add co-author to commits
