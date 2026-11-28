# Upgrading to Silverstripe CMS 6

## Requirements

⚠️ BREAKING CHANGE: `silverstripe/framework` constraint changed from `^5.0` to `^6.0`. The module no longer installs on Silverstripe 5. Stay on the previous major release for SS5 projects.

- Update your project's `composer.json` to require the SS6-compatible release of `sunnysideup/fuzzy-partial-match-filter`, then run `composer update`.

## Security

- Escape search values in generated SQL. Previously the search value was concatenated directly into raw SQL in the `SOUNDEX(...)` and `LIKE` clauses, which allowed SQL injection. Values are now quoted with `DB::get_conn()->quoteString()`. This applies to:
  - `applyOne()` (`OR SOUNDEX(...) = SOUNDEX(...)`)
  - the exclude counterpart (`AND SOUNDEX(...) != SOUNDEX(...)`)
  - `searchForFragments()` (short-value `LIKE` and per-chunk `LIKE` conditions)
- No API change: method signatures are untouched. Projects that worked around the lack of escaping (for example by pre-escaping values before filtering) should remove that workaround, otherwise values will be double-escaped.

**🚨 CRITICAL REVIEW REQUIRED: Only the search value is escaped. The `LIKE` wildcards `%` and `_` inside user input are not escaped, so users can still inject wildcards and change match behaviour. The field name (`getDbName()`) is still concatenated unquoted. Review this if the filter is exposed to untrusted input.**

**🚨 CRITICAL REVIEW REQUIRED: The diff contains no automated tests, and `quoteString()` output is database-specific. Run your searches (including values with quotes, e.g. `O'Brien`) against your production database platform before releasing.**

## Housekeeping (no action needed)

- `composer.json` reformatted from 2 to 4 space indentation.
- `.gitignore` now ignores `.agents/`.
- Added `docs/en/FINAL_REVIEW.md` (internal review note for the escaping fix).
