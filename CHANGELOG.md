# Changelog

## Unreleased

### Fixed

- Decorators saved during an earlier pytest session now use the current session's
  `lru_cache_disabled` module list when registering new caches.

## [2.1.0] - 2026-09-24

### Fixed

- `lru_cache_disabled` now matches on module-path boundaries. An entry `app.util` matches `app.util`
  and `app.util.helpers`, but no longer matches `app.utilities` or `application`. Configs relying on
  the old raw-string prefix match must list the full module path.
- Fixed a crash where a second pytest session in the same interpreter (for example, an inner
  `pytester` run) would recurse forever and raise `RecursionError` if the first session's patch had
  leaked. `functools.lru_cache` is no longer unpatched at the end of collection; instead the
  installed wrapper switches to a transparent pass-through mode, so a stale wrapper from an earlier
  session can no longer be mistaken for the real implementation.
- An unknown keyword argument to `lru_cache` (for example, a typo like `lru_cache(max_size=128)`)
  now raises `TypeError` from the real `lru_cache`, the same as it would with the plugin uninstalled.
  Previously it was silently discarded, after a warning sent to the root logger that never appeared
  in pytest's warnings summary and could not be filtered with `-W`.
- `CACHED_FUNCTIONS` registry is now cleared on install. Previously it was never reset, so a second
  pytest session in the same interpreter kept calling `cache_clear()` on wrappers registered by an
  earlier, already-exited session.

### Changed

- Caches created after collection ends are no longer recorded, even in a module that imported
  `lru_cache` by name (`from functools import lru_cache`) during collection. Previously such a
  module's runtime-created caches kept being cleared between tests, by accident, while a module that
  wrote `import functools` did not; both now behave the same way. This narrows behaviour that some
  configurations may have relied on, so it ships as a minor release.

## [2.0.1] - 2026-04-29

### Fixed

- `lru_cache_disabled` now applies to `@lru_cache` (no parentheses) form; previously only the `@lru_cache()` path was filtered
- Teardown ordering: caches are now cleared after other teardown hooks, not before

## [2.0.0] - 2024-07-28

Add `lru_cache_disabled` pytest config option, which is an allowlist to selectively apply anti lru on specific
modules.
https://github.com/ipwnponies/pytest-antilru/pull/35

Dropped support for python 2.7, 3.5 to 3.7.
Added support for python 3.10 to 3.13.

## [1.1.1] - 2022-07-05

Fixed pytest plugin name https://github.com/ipwnponies/pytest-antilru/pull/23
This was registering as *name_of_plugin* in pytest (from plugin example): besides being incorrect, it readily conflicts
with plugins who made the same mistake.

Thanks for @Kache for noticing and contributing a fix!

## [1.1.0] - 2022-01-29

Added support for python 3.8+.
Python 3.8 functools.lru_cache added support for using as a plain decorator.

```py
@lru_cache()
def oldway():
  ...

@lru_cache
def newway():
  ...
```

## [1.0.5] - 2019-04-10

[1.0.5]: https://github.com/ipwnponies/pytest-antilru/releases/tag/v1.0.5

Literally no change since 1.0.0.
This release is for versioning reasons with the original, to-be-deprecated internal package.

## [1.0.0] - 2019-04-10

[0.2.1]: https://github.com/ipwnponies/pytest-antilru/releases/tag/v1.0.0

No changes in this release, this is going gold!

## [0.2.1] - 2019-03-13

[0.2.1]: https://github.com/ipwnponies/pytest-antilru/releases/tag/v0.2.1

### Changed

* Minor code quality improvements

## [0.2.0] - 2019-03-12

[0.2.0]: https://github.com/ipwnponies/pytest-antilru/releases/tag/v0.2.0

### Added

* Python 2.7 support for both `functools32` and `backports.functools_lru_cache`
* Added to pypi

## 0.1.0 - Unreleased

### Added

* Initial release
* TravisCI setup
* Python 3
* Project boilerplate
