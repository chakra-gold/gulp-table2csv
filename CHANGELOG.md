# Changelog

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- 2018-02-05: jQuery dependency from `~2.1.0` to `^3.3.1`; `package-lock.json` added.

## [1.0.0] — 2014-02-19

### Added

- gulp plugin that converts the HTML tables of each file into CSV (`jsdom` + jQuery, through `map-stream`).
- Output file renaming by string, function or hash (`dirname`, `basename`, `prefix`, `suffix`, `extname`).
- `gulpfile.js` with a `jshint` task, Travis CI config and MIT license.
