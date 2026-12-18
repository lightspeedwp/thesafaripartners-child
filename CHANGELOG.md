# Changelog

All notable changes to this theme are documented here.

## [1.1.1] - 2026-12-18

### Changed
- Modernized the npm build toolchain for Node 26: replaced the unmaintained
  `node-sass` with `sass` (Dart Sass) and upgraded `gulp-sass` to 6.
- `gulp` tasks `sass` and `js` now return their streams, so build errors fail
  the task instead of crashing the process after it reported success.
- The `gulp` default task now signals async completion (required by gulp 5).
- Added `.jshintrc` (ES6, browser, jQuery) and removed a duplicate
  `selectedValue` declaration in `assets/js/custom.js`.

### Fixed
- PHP syntax workflow: pinned `actions/checkout` and replaced the unresolvable
  `overtrue/phplint@master` action with a `php -l` lint of every PHP file.
- Removed the broken `Cancel` workflow (it used the disabled `::set-env`
  command); superseded pull-request runs are cancelled by the workflow's
  `concurrency` setting instead.
- Updated `actions/stale` from v5 to v11.
