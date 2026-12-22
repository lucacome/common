# common

Shared configuration for my repositories.

## Contents

| File | Purpose | Used by |
| --- | --- | --- |
| `default.json` | Shared Renovate preset: automerge, labels, package rules, regex managers | Repos extending `github>lucacome/common` in `renovate.json` |
| `hk.pkl` | Shared hk linters and pre-commit checks | Repos amending `hk:/git/github.com/lucacome/common@<ref>/hk.pkl` |
| `labeler.yml` | Shared `actions/labeler` rules based on branch prefixes and changed files | Repos checking it out in their labeler workflow |

## Usage

### Renovate

Extend the shared preset in a repo's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>lucacome/common"]
}
```

Keep repo-specific managers, schedules, and `packageRules` in the repo's own `renovate.json`.

### hk

The shared module puts common linters (including `typos`, with global `arbitre` ignore word) at top-level `steps` (used by `check`, `fix`, and `pre-commit`) and pre-commit-only checks under `hooks["pre-commit"]`.

An adopting repo's `hk.pkl` only needs the shared base plus its own steps:

```pkl
amends "hk:/git/github.com/lucacome/common@~main/hk.pkl"

import "hk:/Builtins.pkl"

steps {
  ["dockerfile-roast"] = Builtins.droast
}
```

Don't redefine a shared step name such as `["typos"] = Builtins.typos` in a repo: it replaces the shared step (including the global typos config). Put repo-specific spellcheck words in the repo's `.typos.toml`; typos merges them with the shared config.

Use a tag or full commit SHA instead of `~main` when a repo should pin the shared config. `@~main` follows the `main` branch and is re-fetched after the branch cache TTL (one hour by default). Run `hk install` in each repo to install the Git hooks. Shared builtins assume their tools (for example `arbitre`, `ryl`, `betterleaks`, `pkl`, `editorconfig-checker`, `gh-actions-lock`) are available in the repo's environment. Builtins invoke standalone binaries directly where available, for example `gh-actions-lock` rather than the `gh actions-lock` extension.

The shared `exclude` list skips `dist`, `lib`, `node_modules`, `.agents`, and `*lock.json`. A repo-level `exclude` replaces the inherited list, so repeat any shared patterns a repo still needs.

### labeler

Check out `labeler.yml` from this repository in the consuming repo's labeler workflow and point `actions/labeler` at it:

```yaml
- uses: actions/checkout@v7.0.1
  with:
    sparse-checkout: |
      labeler.yml
    sparse-checkout-cone-mode: false
    repository: lucacome/common

- uses: actions/labeler@v7.0.0
  with:
    configuration-path: labeler.yml
```

The shared rules cover Go (`go.mod`, `go.sum`, `tests/`, `*_test.go`), Node (`package.json`, `yarn.lock`, `package-lock.json`, `__tests__/`), Swift (`Package.resolved`, `Tests/`), and Python (`tests/requirements.txt`) conventions.

## Checks

- `hk validate --deny-warnings`
- `hk check --all`
- `jq empty default.json`
