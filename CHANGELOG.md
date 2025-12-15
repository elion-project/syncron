# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [2.1.3](https://github.com/elion-project/syncron/compare/v2.1.2...v2.1.3) (2025-12-15)

## [2.1.2](https://github.com/elion-project/syncron/compare/v2.1.1...v2.1.2) (2025-07-11)

### [2.1.1](https://github.com/elion-project/syncron/compare/v2.1.0...v2.1.1) (2024-05-23)


### Bug Fixes

* Correct condition check for 'firstContentSend' in subscriber config ([7dfbfaa](https://github.com/elion-project/syncron/commit/7dfbfaa138da3abfba4859bf794955b43a15c81d))
* Update eslint and related devDependencies ([88d2f03](https://github.com/elion-project/syncron/commit/88d2f0322dfcf11453c4e95f7996bbfc130adf76))

## [2.1.0](https://github.com/elion-project/syncron/compare/v2.0.6...v2.1.0) (2024-04-07)


### Features

* Update `subscriber.ts` to improve event handling and regeneration ([fb75e16](https://github.com/elion-project/syncron/commit/fb75e16cff9ebb105054d7aa245318913f0c3a31))

### [2.0.6](https://github.com/elion-project/syncron/compare/v2.0.5...v2.0.6) (2024-01-31)


### Bug Fixes

* Update dependencies. Add events count test ([4ee911e](https://github.com/elion-project/syncron/commit/4ee911eb924ed1a7fa7865bffe60670773cc06cd))

### [2.0.5](https://github.com/elion-project/syncron/compare/v2.0.4...v2.0.5) (2023-12-17)


### Bug Fixes

* Refactor code for improved readability and efficiency ([79e6b41](https://github.com/elion-project/syncron/commit/79e6b41f2366fbc673a54f929fdfd861ac6b9939))
* Update SonarQube properties file ([5781d44](https://github.com/elion-project/syncron/commit/5781d4443d28b0d6895497f2eaadb333147c04f7))
* Update SonarQube properties file ([55f25fe](https://github.com/elion-project/syncron/commit/55f25fef34f33955d794e8ba29c75c1058a0614e))
* Update SonarQube properties file ([1363983](https://github.com/elion-project/syncron/commit/13639838d137198be5e98406ed153191626b5753))

### [2.0.4](https://github.com/elion-project/syncron/compare/v2.0.3...v2.0.4) (2023-12-17)


### Bug Fixes

* Refactor onUpdateIndex method and update Sonar and README ([99ac2d0](https://github.com/elion-project/syncron/commit/99ac2d084a0147ec06c2e4050ed5c19602e4c478))

### [2.0.3](https://github.com/elion-project/syncron/compare/v2.0.2...v2.0.3) (2023-12-17)


### Bug Fixes

* Add comprehensive unit tests for ModelEvent classes ([5874134](https://github.com/elion-project/syncron/commit/5874134e5a6732ab5c8f7704bbfdb0bddace73e7))
* Add FCR test and strict settings in modelEvent.spec.ts ([ccb9471](https://github.com/elion-project/syncron/commit/ccb9471987661f6777205e0ed9de12fa973d8f63))
* Enhance subscriber model state management ([337c349](https://github.com/elion-project/syncron/commit/337c349163536921f0cbd66b84f09b7c73f9290f))

### [2.0.2](https://github.com/elion-project/syncron/compare/v2.0.1...v2.0.2) (2023-11-16)


### Bug Fixes

* Resolved `Cannot read properties of undefined (reading 'some')` For cases, where `customTriggers` is not used ([0aacd63](https://github.com/elion-project/syncron/commit/0aacd63204b1e85aa7e28238c7f55d259afeda9f))

### [2.0.1](https://github.com/elion-project/syncron/compare/v2.0.0...v2.0.1) (2023-11-14)


### Bug Fixes

* added `regenerateMeta` method. Added meta support in `findIndexDiff` ([44ed35b](https://github.com/elion-project/syncron/commit/44ed35bda93f799bd12bff7f1e3354e2ddc7dc90))

## [2.0.0](https://github.com/elion-project/syncron/compare/v1.0.3...v2.0.0) (2023-11-12)


### ⚠ BREAKING CHANGES

* Add `update-index` event. Fix `regenerateIndexes` issues

### Features

* Add `update-index` event. Fix `regenerateIndexes` issues ([27fab41](https://github.com/elion-project/syncron/commit/27fab41262939c6a8137a090bb6e2bb91fdf1bd4))

### [1.0.3](https://github.com/elion-project/syncron/compare/v1.0.2...v1.0.3) (2023-11-07)


### Bug Fixes

* Update `package.json` ([4a664e7](https://github.com/elion-project/syncron/commit/4a664e7f3c7ffd416feed4cf747d47abd4f05917))

### [1.0.2](https://github.com/elion-project/syncron/compare/v1.0.1...v1.0.2) (2023-11-06)


### Bug Fixes

* Add typescript definitions to package.json ([ac7c64b](https://github.com/elion-project/syncron/commit/ac7c64ba5525e7661a9e773a5bfaf5b5a9c0df38))

### [1.0.1](https://github.com/elion-project/syncron/compare/v1.0.0...v1.0.1) (2023-11-06)


### Bug Fixes

* Add `README.md` ([92f73b7](https://github.com/elion-project/syncron/commit/92f73b7020d8e193bc7a37b71977fe767583a167))

## 1.0.0 (2023-11-06)


### Features

* Initial Commit ([14d527d](https://github.com/elion-project/syncron/commit/14d527dd8f22df0a22cfc2c5be89d1ffad166567))
* Remove old test ([5f05aa2](https://github.com/elion-project/syncron/commit/5f05aa203941a8a7a76a377d594d0ec9301bb3ef))
