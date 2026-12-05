# Fuzzy Partial Match Filter

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-fuzzy-partial-match-filter.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-fuzzy-partial-match-filter)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-fuzzy-partial-match-filter/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-fuzzy-partial-match-filter/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-fuzzy-partial-match-filter/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-fuzzy-partial-match-filter?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/fuzzy-partial-match-filter/version)](https://packagist.org/packages/sunnysideup/fuzzy-partial-match-filter)
[![License](https://poser.pugx.org/sunnysideup/fuzzy-partial-match-filter/license)](https://packagist.org/packages/sunnysideup/fuzzy-partial-match-filter)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/fuzzy-partial-match-filter/d/monthly)](https://packagist.org/packages/sunnysideup/fuzzy-partial-match-filter)

## TL;DR

### Usage

Find records, even if the search term is misspelled.

```php

$obj = MyDataObject::create();
$obj->MyField = 'Test';
$obj->write();
$obj = MyDataObject::create();
$obj->MyField = 'Johnson Mike';
$obj->write();

echo PHP_EOL."Matches for Tezt:"
print_r(
    MyDataObject::get()
        ->filter(['MyField:FuzzyFilter' => 'Tezt'])
        ->count()
);

echo PHP_EOL."Matches for Mike Johnson:"
print_r(
    MyDataObject::get()
        ->filter(['MyField:FuzzyFilter' => 'Mike Johnson'])
        ->count()
);
```

If you are getting too many matches or too few, you can change the configuration:

Would you like less matches? Do something like this:

```yml
Sunnysideup\FuzzyPartialMatchFilter\FuzzyPartialMatchFilter:
  min_chunk_length: 5
  min_chunk_match_percentage: 0.75
```

Care for more matches? Do something like this:

```yml
Sunnysideup\FuzzyPartialMatchFilter\FuzzyPartialMatchFilter:
  min_chunk_length: 2
  min_chunk_match_percentage: 0.3
```

### Outstanding issues (Silverstripe 6 review)

- src/FuzzyPartialMatchFilter.php: LIKE wildcards (`%`, `_`) in user input are not escaped, so users can alter match behaviour; low severity.
- src/FuzzyPartialMatchFilter.php: array filter values are not supported (string type hint on `searchForFragments()`); low severity.

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/fuzzy-partial-match-filter
```

### Configuration

In the `_config` folder you will find the `fuzzy-partial-match-filter.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `fuzzy-partial-match-filter.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
