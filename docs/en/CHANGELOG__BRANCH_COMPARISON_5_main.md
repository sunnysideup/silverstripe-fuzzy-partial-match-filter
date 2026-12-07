# Breaking changes: 5 -> main

Compared: `5` (137cded) -> `main` (abb0cbd), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework ^6.3.10, and `FuzzyPartialMatchFilter` now escapes search values in its SQL.

## Breaking changes

### PHP

- `FuzzyPartialMatchFilter::searchForFragments()` was declared without a visibility keyword, so it was implicitly public. It is now explicitly `public`, so there is no change for callers.
- Search values are now escaped with `DB::get_conn()->quoteString()` in the LIKE and SOUNDEX conditions, including the generated `searchForFragments()` SQL. Values containing quotes or `%` now behave differently. Previously they were inserted raw, so quotes could break the query. Check any code that relied on the old raw output or that pre-escaped values itself. Pre-escaped values would now be escaped twice. Pass raw values instead.
- `isEmpty()` now uses a strict comparison. It still returns true only for `[]`, `null` and `''`, so behaviour is effectively the same (unconfirmed).

### Composer

- `silverstripe/framework` constraint changed from `^5.0` to `^6.3.10`. Sites on Silverstripe 5 can no longer install this branch. Upgrade the site to Silverstripe 6 first.
- The empty `require-dev` section was removed. This has no effect.
