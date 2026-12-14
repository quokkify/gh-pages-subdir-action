# Changelog

## [0.1.4](https://github.com/quokkify/gh-pages-subdir-action/compare/v0.1.3...v0.1.4) (2026-12-14)

<!-- project-toolkit:release-notes v2 source=b790a8a8b166f890b79bc0f75156e26a2bba76a7 -->
**At a glance:** 7 internal

<details><summary>Internal changes (7 PRs)</summary>

**Maintenance**

- **release:** release through the dev to main branch flow ([#81](https://github.com/quokkify/gh-pages-subdir-action/pull/81))
- **renovate:** adopt the supply-chain hardening and stack grouping presets ([#75](https://github.com/quokkify/gh-pages-subdir-action/pull/75))
- **template:** update shared project template ([#73](https://github.com/quokkify/gh-pages-subdir-action/pull/73), [#77](https://github.com/quokkify/gh-pages-subdir-action/pull/77)–[#80](https://github.com/quokkify/gh-pages-subdir-action/pull/80))

</details>

## [0.1.3](https://github.com/quokkify/gh-pages-subdir-action/compare/v0.1.2...v0.1.3) (2026-11-21)

<!-- project-toolkit:release-notes v2 -->
**At a glance:** 1 fixed · 6 internal

### 🐛 Fixed

- reject destinations redirected by symlinks on the pages branch — The action now fails without writing anything when a symlink on the Pages branch is part of `destination-dir` or is `.nojekyll`, or when the destination resolves to the branch root or into Git metadata (including spellings like `.GIT`). Pruning no longer follows symlinks. ([#74](https://github.com/quokkify/gh-pages-subdir-action/pull/74))

<details><summary>Internal changes (6 PRs)</summary>

**Maintenance**

- **ci-kit:** add labels module ([#64](https://github.com/quokkify/gh-pages-subdir-action/pull/64))
- **template:** update shared project template ([#67](https://github.com/quokkify/gh-pages-subdir-action/pull/67), [#69](https://github.com/quokkify/gh-pages-subdir-action/pull/69)–[#72](https://github.com/quokkify/gh-pages-subdir-action/pull/72))

</details>

## [0.1.2](https://github.com/quokkify/gh-pages-subdir-action/compare/v0.1.1...v0.1.2) (2026-11-07)

<!-- project-toolkit:release-notes v2 -->
**At a glance:** 2 fixed · 51 internal

### 🐛 Fixed

- **ci:** restore rendered validate.yml contract ([#42](https://github.com/quokkify/gh-pages-subdir-action/pull/42))
- **release:** show dependency updates in release notes ([#46](https://github.com/quokkify/gh-pages-subdir-action/pull/46))

<details><summary>Internal changes (51 PRs)</summary>

**Dependencies**

- actions/upload-artifact v7.0.1 → v7.0.2 ([#41](https://github.com/quokkify/gh-pages-subdir-action/pull/41))

**Maintenance**

- authenticate release-please debug-config ([#55](https://github.com/quokkify/gh-pages-subdir-action/pull/55))
- **ci-kit:** hand off base, security, release, allure, renovate to modules ([#60](https://github.com/quokkify/gh-pages-subdir-action/pull/60))
- **ci-kit:** hand off validate to core module ([#45](https://github.com/quokkify/gh-pages-subdir-action/pull/45))
- **ci-kit:** prepare for the legacy template exit ([#59](https://github.com/quokkify/gh-pages-subdir-action/pull/59))
- **template:** resolve Copier update conflicts ([#11](https://github.com/quokkify/gh-pages-subdir-action/pull/11))
- **template:** update shared project template (40 PRs, [#10](https://github.com/quokkify/gh-pages-subdir-action/pull/10)–[#66](https://github.com/quokkify/gh-pages-subdir-action/pull/66))
- **template:** update shared project template to v2.17.0 ([#15](https://github.com/quokkify/gh-pages-subdir-action/pull/15))
- **template:** update shared project template to v2.18.0 ([#16](https://github.com/quokkify/gh-pages-subdir-action/pull/16))
- update project-toolkit to v2.12.4 ([#13](https://github.com/quokkify/gh-pages-subdir-action/pull/13))
- **template:** update shared project template
- **template:** update shared project template

</details>

## [0.1.1](https://github.com/quokkify/gh-pages-subdir-action/compare/v0.1.0...v0.1.1) (2026-08-03)


### Bug Fixes

* **ci:** align Copier template baseline ([#9](https://github.com/quokkify/gh-pages-subdir-action/issues/9)) ([a061b3f](https://github.com/quokkify/gh-pages-subdir-action/commit/a061b3f45bcb2a861e4a9b9ae7fc1bce9a759bb7))
* use Renovate-compatible Copier source URL ([#7](https://github.com/quokkify/gh-pages-subdir-action/issues/7)) ([670117e](https://github.com/quokkify/gh-pages-subdir-action/commit/670117ea2661831714c159fe31bcac5cff77246d))

## 0.1.0 (2026-08-02)


### Features

* publish gh-pages subdirectories safely ([#1](https://github.com/quokkify/gh-pages-subdir-action/issues/1)) ([6011145](https://github.com/quokkify/gh-pages-subdir-action/commit/6011145420af652bc7ff006807d8e171552cd1d0))


### Bug Fixes

* **release-please:** set initial version 0.1.0 and guard bootstrap ([#5](https://github.com/quokkify/gh-pages-subdir-action/issues/5)) ([30aea1d](https://github.com/quokkify/gh-pages-subdir-action/commit/30aea1d4a1f6322d738d9b502319165902fe0bfc))

## Changelog

All notable changes to this project will be documented in this file. Releases are managed by Release Please.
