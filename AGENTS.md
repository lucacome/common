# Repository guide

This repository holds shared configuration for `lucacome` projects. There is no application code here; changes affect consuming repositories.

## Layout

- `default.json` — Renovate preset consumed by repos with `"extends": ["github>lucacome/common"]`.
- `hk.pkl` — shared hk config amended by repos via `hk:/git/github.com/lucacome/common@<ref>/hk.pkl`.
- `labeler.yml` — shared `actions/labeler` rules; consuming repos check it out in their labeler workflow.
- `README.md` — public usage docs; keep it in sync with changes to shared files.
- `.agents/skills` and `.claude/skills` — local mise-managed skill links ignored via `.git/info/exclude`; don't commit or edit them by hand.

## How changes are consumed

- Renovate reads `default.json` from the default branch. Merging a change affects every repo extending `github>lucacome/common`. Keep rules generic; repo-specific overrides belong in the consuming repo's `renovate.json`.
- hk consumers amend `hk.pkl` by tag, commit SHA, or `@~main`. Branch followers refetch after the cache TTL (one hour by default). A breaking change to step names or shared settings can affect every adopting repo, including after merge.
- `labeler.yml` is checked out by consuming repos' labeler workflows, so merging a change affects them on their next workflow run. Keep rules generic; repo-specific rules belong in the consuming repo.

## labeler.yml conventions

- Labels referenced by `labeler.yml` must already exist in each consuming repo. Labeler workflows grant only `pull-requests: write`, so a matched missing label fails the run; create the label in the repo or grant `issues: write`.
- Bare `head-branch` and `changed-files` entries under a label merge into one implicit `any`; explicit `any:` and `all:` blocks are AND-ed.

## hk.pkl conventions

- Put shared linters at top-level `steps` so hk's implicit `check`, `fix`, and `pre-commit` hooks all use them.
- Put pre-commit-only checks under `hooks["pre-commit"]` with `fix = true` and `stash = "git"`.
- Don't add explicit `check`/`fix` hooks for shared linters, and don't rely on locals being inherited by consumers; repo-specific steps belong in the consuming repo's top-level `steps`.
- Only add a builtin if its executable can be available in every consuming repo (usually via mise). Keep repo-specific linters out of this file.
- Don't override a shared step name in a consuming repo (for example `["typos"] = Builtins.typos`): it replaces the shared step instead of amending it. Repo-specific typos words belong in the repo's `.typos.toml`.
- Top-level `exclude` is inherited; a consumer setting its own `exclude` replaces the inherited list, not appends to it.
- Keep the `hk:/Config.pkl` and `hk:/Builtins.pkl` imports on the `hk:` scheme.

## Checks

- `hk validate --deny-warnings` — validates `hk.pkl`.
- `hk check --all` — runs the shared checks over this repo.
- `hk check --plan --all` and `hk run pre-commit --plan --all` — inspect which steps each hook runs after editing `hk.pkl`.
- `jq empty default.json` — checks the Renovate preset JSON.
