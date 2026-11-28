## Fixed
- src/FuzzyPartialMatchFilter.php: search value was concatenated into raw SQL (SOUNDEX and LIKE clauses); now escaped with `DB::get_conn()->quoteString()` to prevent SQL injection.
