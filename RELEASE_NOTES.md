# Frequenz Client Marketmetering Library Release Notes

## Summary

<!-- Here goes a general summary of what this release is about -->

## Upgrading

<!-- Here goes notes on how to upgrade from previous versions, including deprecations and what they should be replaced with -->

- CLI: `list` always fetches every page, and its `--all-pages` option is
  removed. Drop `--all-pages` from any `marketmetering-cli list` invocation.
- CLI: `stream` writes CSV by default, except with `--raw`. Pass
  `--format text` for the previous output.

## New Features

<!-- Here goes the main new features and examples or instructions on how to use them -->

- CLI: `list --format csv` writes one row per Market Location to stdout, e.g.
  `marketmetering-cli list --activation ALL --format csv > malos.csv`.
- CLI: `stream` writes one CSV row per sample to stdout, e.g.
  `marketmetering-cli stream EU_DE:51004245647:MALO_ID -d IMPORT -d EXPORT
  --start-time 2026-10-01 --end-time 2026-11-01 > samples.csv`.
- CLI: `stream` without Market Locations streams all of the enterprise's
  Market Locations, active or not.
- CLI: when neither an auth key nor a signing secret is given, both are read
  from `FREQUENZ_API_KEY` and `FREQUENZ_API_SECRET`. `MARKETMETERING_API_*` and
  the flags still take precedence, and the two are never mixed.

## Bug Fixes

<!-- Here goes notable bug fixes that are worth a special mention or explanation -->
