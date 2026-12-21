# plog

Laravel package: `plog()` and `dlog()` helpers that log any value in a readable form.

## Commands

- `composer test`: Pest tests (CI runs `vendor/bin/pest --ci` on PHP 8.4 and 8.5).
- `composer analyse`: PHPStan (larastan).
- `composer format`: Pint. CI also fixes the style on push and commits `Fix styling`.

## Git

Push mode: feature-branch

Releases: one `Release x.y.z: <summary>` commit bumps `version` in `composer.json` and adds the
`CHANGELOG.md` entry; the tag is `x.y.z` without a `v`.
