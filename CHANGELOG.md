# try-in-web-ide Changelog

## v2.0.1

### Security
- **Fix `js-yaml` DoS (GHSA-5p4m-2wfm-xmqj)**: Update `js-yaml` from 3.14.1 to 3.15.1. [#62](https://github.com/redhat-actions/try-in-web-ide/pull/62)

### CI & Infrastructure
- Add workflow to rebuild bundle on Dependabot PRs. [#59](https://github.com/redhat-actions/try-in-web-ide/pull/59)
- Add workflow to auto-approve and auto-merge Dependabot PRs. [#83](https://github.com/redhat-actions/try-in-web-ide/pull/83)
- Change Dependabot schedule from weekly to monthly.
- Update CODEOWNERS to use `@redhat-actions/maintainers`; remove repo-level `SECURITY.md` in favor of org default.

### Dependency Updates
- Bump `cross-spawn` from 7.0.6 to 7.1.2. [#103](https://github.com/redhat-actions/try-in-web-ide/pull/103)
- Bump `undici` from 6.28.0 to 6.29.1. [#89](https://github.com/redhat-actions/try-in-web-ide/pull/89), [#92](https://github.com/redhat-actions/try-in-web-ide/pull/92)
- Bump `brace-expansion` from 5.0.13 to 5.0.12. [#90](https://github.com/redhat-actions/try-in-web-ide/pull/90)
- Bump `handlebars` from 4.7.8 to 4.7.8. [#91](https://github.com/redhat-actions/try-in-web-ide/pull/91)
- Bump `@vercel/ncc` from 0.44.1 to 0.45.0. [#65](https://github.com/redhat-actions/try-in-web-ide/pull/65)
- Bump `inversify` from 8.2.3 to 8.3.0. [#102](https://github.com/redhat-actions/try-in-web-ide/pull/102)
- Bump `actions/setup-node` from 7.0.0 to 7.1.0. [#97](https://github.com/redhat-actions/try-in-web-ide/pull/97)
- Bump `@octokit/plugin-rest-endpoint-methods` from 17.0.0 to 18.0.0. [#60](https://github.com/redhat-actions/try-in-web-ide/pull/60)
- Bump `eslint` from 10.8.0 to 10.16.0. [#63](https://github.com/redhat-actions/try-in-web-ide/pull/63), [#68](https://github.com/redhat-actions/try-in-web-ide/pull/68), [#73](https://github.com/redhat-actions/try-in-web-ide/pull/73), [#75](https://github.com/redhat-actions/try-in-web-ide/pull/75), [#84](https://github.com/redhat-actions/try-in-web-ide/pull/84), [#94](https://github.com/redhat-actions/try-in-web-ide/pull/94), [#98](https://github.com/redhat-actions/try-in-web-ide/pull/98)
- Bump `typescript-eslint` from 8.65.0 to 8.74.0. [#61](https://github.com/redhat-actions/try-in-web-ide/pull/61), [#67](https://github.com/redhat-actions/try-in-web-ide/pull/67), [#70](https://github.com/redhat-actions/try-in-web-ide/pull/70), [#76](https://github.com/redhat-actions/try-in-web-ide/pull/76), [#80](https://github.com/redhat-actions/try-in-web-ide/pull/80), [#86](https://github.com/redhat-actions/try-in-web-ide/pull/86), [#96](https://github.com/redhat-actions/try-in-web-ide/pull/96), [#101](https://github.com/redhat-actions/try-in-web-ide/pull/101)
- Bump `@types/node` from 26.1.2 to 26.6.11. [#66](https://github.com/redhat-actions/try-in-web-ide/pull/66), [#69](https://github.com/redhat-actions/try-in-web-ide/pull/69), [#78](https://github.com/redhat-actions/try-in-web-ide/pull/78), [#81](https://github.com/redhat-actions/try-in-web-ide/pull/81), [#85](https://github.com/redhat-actions/try-in-web-ide/pull/85), [#100](https://github.com/redhat-actions/try-in-web-ide/pull/100)
- Bump `eslint-plugin-jest` from 29.16.0 to 29.17.2. [#64](https://github.com/redhat-actions/try-in-web-ide/pull/64), [#71](https://github.com/redhat-actions/try-in-web-ide/pull/71), [#77](https://github.com/redhat-actions/try-in-web-ide/pull/77), [#95](https://github.com/redhat-actions/try-in-web-ide/pull/95), [#99](https://github.com/redhat-actions/try-in-web-ide/pull/99)
- Bump `jest` from 30.4.2 to 30.5.2. [#72](https://github.com/redhat-actions/try-in-web-ide/pull/72), [#82](https://github.com/redhat-actions/try-in-web-ide/pull/82), [#87](https://github.com/redhat-actions/try-in-web-ide/pull/87)
- Bump `ts-jest` from 29.4.12 to 29.4.15. [#88](https://github.com/redhat-actions/try-in-web-ide/pull/88), [#93](https://github.com/redhat-actions/try-in-web-ide/pull/93)
- Bump `redhat-actions/common` from 1 to 2 (bundle-verifier, action-io-generator). [#57](https://github.com/redhat-actions/try-in-web-ide/pull/57), [#58](https://github.com/redhat-actions/try-in-web-ide/pull/58)

## v2.0.0

### Breaking Changes
- **Node 24 runtime** — action now runs on `node24` (previously `node16`/`node20`)

### Dependencies
- Upgraded TypeScript 5.8 → 6.0.3
- Upgraded ESLint 8 (EOL) → 10 with flat config migration
- Upgraded Jest 29 → 30
- Upgraded `@types/node` ^20 → ^26, `fs-extra` ^10 → ^11
- Fixed high-severity `brace-expansion` DoS vulnerability ([GHSA-mh99-v99m-4gvg](https://github.com/advisories/GHSA-mh99-v99m-4gvg))

### CI & Security
- Hardened all workflows with least-privilege `permissions` blocks
- Upgraded runners to `ubuntu-24.04`
- Upgraded `actions/checkout` to v7, `actions/setup-node` to v7
- Replaced archived `markdown-link-check` with [`lychee-action`](https://github.com/lycheeverse/lychee-action)
- Added concurrency groups to cancel redundant runs
- Added Dependabot version updates for npm and GitHub Actions
- Enabled secret scanning and push protection
- Set default workflow permissions to read-only
- Added `SECURITY.md`

### Docs
- Added `devfile.yaml`, VS Code extensions config, and `CONTRIBUTING.md` ([#39](https://github.com/redhat-actions/try-in-web-ide/pull/39))
- Fixed outdated references in `CONTRIBUTING.md`

## v1.4.2
- [Try to update earliest matching comment](https://github.com/redhat-actions/try-in-web-ide/pull/37)

## v1.4.1
- [Allow detecting and updating existing badge comments made by bots other than the github-actions bot](https://github.com/redhat-actions/try-in-web-ide/pull/29)

## v1.4
- [Update the existing comment instead of adding a new one](https://github.com/redhat-actions/try-in-web-ide/issues/13)

## v1.3
- Introduce new action input `setup_remotes`

## v1.2
- Update action to run on Node16. https://github.blog/changelog/2022-05-20-actions-can-now-run-in-a-node-js-16-runtime/

## v1.1
- Update pull request comment and status check text
- Listen for `pull_request_target` events instead of `pull_request` events to support pull requests from forks

## v1
- Initial Release
