# changeset-conventional-commits

## 1.0.5

### Patch Changes

- [#55](https://github.com/iamchathu/changeset-conventional-commits/pull/55) [`d5fe073`](https://github.com/iamchathu/changeset-conventional-commits/commit/d5fe073b569b6ae3daf87eca192ea00926e25b66) Thanks [@iamchathu](https://github.com/iamchathu)! - Upgrade dependencies, require Node.js `^22.11 || ^24 || >=26` (drops 22.0–22.10, 23 and 25) and move tooling to pnpm 12 with Node.js 26

## 1.0.4

### Patch Changes

- [#52](https://github.com/iamchathu/changeset-conventional-commits/pull/52) [`3b95a95`](https://github.com/iamchathu/changeset-conventional-commits/commit/3b95a95b86b3bf0dddf3be3055d936ec934634aa) Thanks [@iamchathu](https://github.com/iamchathu)! - Upgrade dev dependencies

## 1.0.3

### Patch Changes

- [#49](https://github.com/iamchathu/changeset-conventional-commits/pull/49) [`bc9e598`](https://github.com/iamchathu/changeset-conventional-commits/commit/bc9e598c05466e2e63f0f475deceefae2c9ff545) Thanks [@iamchathu](https://github.com/iamchathu)! - Upgrade eslint and replace ts-node-dev with ts-node

## 1.0.2

### Patch Changes

- [#47](https://github.com/iamchathu/changeset-conventional-commits/pull/47) [`aa6c376`](https://github.com/iamchathu/changeset-conventional-commits/commit/aa6c376841c47d31d79ee2cd50686a5b8652d86c) Thanks [@iamchathu](https://github.com/iamchathu)! - Upgrade dev dependencies

## 1.0.1

### Patch Changes

- [#45](https://github.com/iamchathu/changeset-conventional-commits/pull/45) [`5dd2be3`](https://github.com/iamchathu/changeset-conventional-commits/commit/5dd2be36cde0a33aa42425477c6928121f668ca3) Thanks [@iamchathu](https://github.com/iamchathu)! - Upgrade dependencies to the latest

## 1.0.0

### Major Changes

- [#43](https://github.com/iamchathu/changeset-conventional-commits/pull/43) [`78a729e`](https://github.com/iamchathu/changeset-conventional-commits/commit/78a729ef68e15212d29e32a48c522f12fc61fbb8) Thanks [@iamchathu](https://github.com/iamchathu)! - - Upgrade to ESM setup
  - Update dependencies to the latest.
  - Upgrade eslint to latest.

## 0.2.5

### Patch Changes

- [#27](https://github.com/iamchathu/changeset-conventional-commits/pull/27) [`e526cfb`](https://github.com/iamchathu/changeset-conventional-commits/commit/e526cfbaf8bed0b2ed5b44d0f94a9e7a0c041a27) Thanks [@mblackrittr](https://github.com/mblackrittr)! - fix: duplicate generation of changesets (#26)

  The same changesets were generated again, because the duplicate detection failed on trailing line breaks (`\n`) it got from `git`.

  <details>
    <summary>Details</summary>
    Imagine this data it holds while duplicate checking:

  `const changesets = ...:`

  ```ts
  // Data from Commits
  [
    {
      releases: [[Object], [Object]],
      summary: 'chore(root): add two test packages\n',
      packagesChanged: [[Object], [Object]],
    },
  ];
  ```

  `const currentChangesets = ...:`

  ```ts
  // Data from Changesets
  [
    {
      releases: [[Object], [Object]],
      summary: 'chore(root): add two test packages',
      packagesChanged: [[Object], [Object]],
    },
  ];
  ```

  Truncating the linebreak at [line 165](https://github.com/iamchathu/changeset-conventional-commits/blob/a4d324693eca549b0d016a162442eef49477ec75/src/utils/index.ts#L165) of `src/utils/index.ts` fixed it:

  ```ts
  const compareChangeSet = (a: Changeset, b: Changeset): boolean => {
    // return a.summary === b.summary && JSON.stringify(a.releases) == JSON.stringify(b.releases);
    return a.summary.replace(/\n$/, '') === b.summary && JSON.stringify(a.releases) == JSON.stringify(b.releases);
  };
  ```

  </details>

## 0.2.4

### Patch Changes

- [#23](https://github.com/iamchathu/changeset-conventional-commits/pull/23) [`9aaa449`](https://github.com/iamchathu/changeset-conventional-commits/commit/9aaa449b662f34d48a848149a6d965a43f2718ff) Thanks [@nerdgore](https://github.com/nerdgore)! - fix: read full git commit message

  Fixes an issue where the body of a git
  commit message was ignored.

## 0.2.3

### Patch Changes

- [#19](https://github.com/iamchathu/changeset-conventional-commits/pull/19) [`4d742d3`](https://github.com/iamchathu/changeset-conventional-commits/commit/4d742d308b8e4aea0786a5fc7aea1cc69edb62e3) Thanks [@iamchathu](https://github.com/iamchathu)! - - Setup npm provenance.
  - Update minor dependencies.

## 0.2.2

### Patch Changes

- [#15](https://github.com/iamchathu/changeset-conventional-commits/pull/15) [`2e103e6`](https://github.com/iamchathu/changeset-conventional-commits/commit/2e103e6939e8cb1f946a129ef5a048d539034168) Thanks [@jakub-hajduk](https://github.com/jakub-hajduk)! - Fixed new line markers in git command causing errors

## 0.2.1

### Patch Changes

- [#13](https://github.com/iamchathu/changeset-conventional-commits/pull/13) [`4849dd6`](https://github.com/iamchathu/changeset-conventional-commits/commit/4849dd675528c77026c7c745387fd31eba635817) Thanks [@iamchathu](https://github.com/iamchathu)! - docs: :memo: update readme

## 0.2.0

### Minor Changes

- [#10](https://github.com/iamchathu/changeset-conventional-commits/pull/10) [`0fa4c0b`](https://github.com/iamchathu/changeset-conventional-commits/commit/0fa4c0b1d74e9ac3b17419dc0b2c77a74bbe4f98) Thanks [@iamchathu](https://github.com/iamchathu)! - feat: :sparkles: improve the changeset difference calculation

## 0.1.1

### Patch Changes

- [#8](https://github.com/iamchathu/changeset-conventional-commits/pull/8) [`0c38ab6`](https://github.com/iamchathu/changeset-conventional-commits/commit/0c38ab618353e35fa8fe616a372be8a27ff7b345) Thanks [@iamchathu](https://github.com/iamchathu)! - fix: :bug: release section missing in changesets

## 0.1.0

### Minor Changes

- [#6](https://github.com/iamchathu/changeset-conventional-commits/pull/6) [`9f6bf0f`](https://github.com/iamchathu/changeset-conventional-commits/commit/9f6bf0fa970f15d1d07e851ca6924415206b5507) Thanks [@iamchathu](https://github.com/iamchathu)! - feat: :sparkles: add case to handle poly repository

- [#6](https://github.com/iamchathu/changeset-conventional-commits/pull/6) [`9f6bf0f`](https://github.com/iamchathu/changeset-conventional-commits/commit/9f6bf0fa970f15d1d07e851ca6924415206b5507) Thanks [@iamchathu](https://github.com/iamchathu)! - feat: :sparkles: handle duplicate changeset creation

### Patch Changes

- [#6](https://github.com/iamchathu/changeset-conventional-commits/pull/6) [`9f6bf0f`](https://github.com/iamchathu/changeset-conventional-commits/commit/9f6bf0fa970f15d1d07e851ca6924415206b5507) Thanks [@iamchathu](https://github.com/iamchathu)! - revert: :rewind: revert git push tags from ci publish script

- [#6](https://github.com/iamchathu/changeset-conventional-commits/pull/6) [`9f6bf0f`](https://github.com/iamchathu/changeset-conventional-commits/commit/9f6bf0fa970f15d1d07e851ca6924415206b5507) Thanks [@iamchathu](https://github.com/iamchathu)! - docs: :memo: update readme

- [#6](https://github.com/iamchathu/changeset-conventional-commits/pull/6) [`9f6bf0f`](https://github.com/iamchathu/changeset-conventional-commits/commit/9f6bf0fa970f15d1d07e851ca6924415206b5507) Thanks [@iamchathu](https://github.com/iamchathu)! - ci: :construction_worker: update github action to publish tags

- [#6](https://github.com/iamchathu/changeset-conventional-commits/pull/6) [`9f6bf0f`](https://github.com/iamchathu/changeset-conventional-commits/commit/9f6bf0fa970f15d1d07e851ca6924415206b5507) Thanks [@iamchathu](https://github.com/iamchathu)! - docs: :memo: add changesets

## 0.0.2

### Patch Changes

- [#4](https://github.com/iamchathu/changeset-conventional-commits/pull/4) [`96ea044`](https://github.com/iamchathu/changeset-conventional-commits/commit/96ea044db4e1f5da03a90f3842db374eb9badace) Thanks [@iamchathu](https://github.com/iamchathu)! - fix: :bug: fix issue with sh bang

## 0.0.1

### Patch Changes

- [#2](https://github.com/iamchathu/changeset-conventional-commits/pull/2) [`39c2ac2`](https://github.com/iamchathu/changeset-conventional-commits/commit/39c2ac28e4289110532f55a3d9f35e585cd532f4) Thanks [@iamchathu](https://github.com/iamchathu)! - Initial release
