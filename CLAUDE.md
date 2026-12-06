# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A small CLI (`changeset-conventional`, published as `changeset-conventional-commits`) that generates [Changesets](https://github.com/changesets/changesets) files from conventional commit messages in the current repo. Users run it in the root of a repo that is already set up with changesets.

## Commands

```sh
pnpm install
pnpm build          # tsup: src/ -> bin/ (ESM, unbundled, one file per source file)
pnpm types:check    # tsc --noEmit
pnpm lint           # eslint with --fix on src/**/*.ts
pnpm test           # jest with coverage (coverage/ output)
pnpm test -t 'is-breaking'      # run one describe/test by name (no `--`: pnpm 12 would pass it on to jest)
```

Some tests in `src/utils/index.spec.ts` (`get-repo-root`, `git-fetch`) run real git commands, including `git fetch origin master`, so they need a git checkout with network access.

## Architecture

- `src/index.ts` is the CLI entry point and runs immediately on import. The steps are:
  1. Read `.changeset/config.json` to get `baseBranch` (defaults to `main`).
  2. Find the public, versioned packages with `@manypkg/get-packages`.
  3. Collect the commits since a ref.
  4. Group the commits into conventional messages.
  5. Map the changed files of each group to packages, which gives one changeset per group.
  6. Drop changesets that already exist (`difference`) and write the rest with `@changesets/write`.
- `src/utils/index.ts` holds all the logic. Everything is exported so it can be tested, and git is called through `execSync`.
  - `getCommitsSinceRef`: on the base branch it uses commits since the last tag, or since the first commit if there are no tags. On any other branch it uses commits since `origin/<baseBranch>`.
  - `associateCommitsToConventionalCommitMessages`: each non-conventional commit is folded into the nearest conventional one.
  - Bump type: a breaking change (`!` or `BREAKING CHANGE:`) is `major`, `feat` is `minor`, and anything else is `patch`.
- Source imports use `.js` extensions (NodeNext ESM). Jest maps these back to `.ts` and transforms with `@swc/jest`.

## Toolchain and supply chain

- Node.js is pinned through Volta in `package.json` (`volta.node`). Do **not** add a `packageManager` field or use corepack. CI sets the pnpm version through `pnpm/action-setup`'s `version` input.
- `engines.node` is the runtime floor for users, set by the strictest runtime dependency (`@changesets/*` currently needs `^22.11 || ^24 || >=26`, so odd-numbered Node releases are excluded). It is separate from the Volta/CI Node version.
- TypeScript stays on 6.0.x because typescript-eslint does not support TS 7 yet.
- `pnpm-workspace.yaml` holds the supply-chain policy: `minimumReleaseAge: 1440`, `trustPolicy: no-downgrade`, `blockExoticSubdeps`, `strictDepBuilds`, and an explicit `allowBuilds` map. pnpm 12 fails install on any dependency build script that isn't listed there. Review each one and add it as `false` unless the build is really needed.
- Don't weaken these policies to get an install through. If `trustPolicy` flags a package, upgrading usually resolves it. Otherwise ask before adding a `trustPolicyExclude` entry.
- pnpm 12 recreates `pnpm-lock.yaml` from `node_modules/.pnpm/lock.yaml`, so deleting the lockfile does not trigger a fresh resolution. Use `pnpm clean --lockfile && pnpm install` for that.
- When upgrading dependencies, check `pnpm audit` and `pnpm dedupe --check`. Only fix audit findings that a lockfile update can fix, without adding `overrides`.

## CI and releases

- The workflows in `.github/workflows` pin every action to a full commit SHA, with the version in a comment (`uses: owner/action@<sha> # vX.Y.Z`). Keep that format, because zizmor (`zizmor.yml`) audits the workflows.
- Releases run through `changesets/action` v2 on `master`. npm publishing uses trusted publishing with provenance (`id-token: write`), with no npm token.

## Conventions

- Commits use conventional commits with gitmoji, for example `chore: :arrow_up: upgrade dependencies`, `ci: :lock: ...`, `build: ...`.
- Every PR that should be released needs a changeset in `.changeset/` for `'changeset-conventional-commits'`, added in its own commit `docs: :memo: add changeset`. Dependency upgrades have been released as `patch`.
- The husky pre-commit hook runs lint-staged (prettier on all staged files, plus eslint on `.ts` files).
