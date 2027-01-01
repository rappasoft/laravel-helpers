---
title: Introduction
weight: 1
---

[![Latest Version on Packagist](https://img.shields.io/packagist/v/rappasoft/laravel-helpers.svg?style=flat-square)](https://packagist.org/packages/rappasoft/laravel-helpers)
[![Total Downloads](https://img.shields.io/packagist/dt/rappasoft/laravel-helpers.svg?style=flat-square)](https://packagist.org/packages/rappasoft/laravel-helpers)
[![Tests](https://github.com/rappasoft/laravel-helpers/workflows/Tests/badge.svg)](https://github.com/rappasoft/laravel-helpers/actions)

Laravel Helpers brings familiar Laravel-style functions to standalone PHP projects. Composer loads the functions automatically, without a framework dependency.

## Version 3.x

- Read nested data with `array_get()` and filter collections of values with `array_where()`.
- Format strings with `str_slug()`, `str_mask()` and `str_headline()`.
- Retry a task with `retry()` or transform a value with `transform()`.

See the [usage guide](https://rappasoft.com/docs/laravel-helpers/v3/usage) for function signatures, examples and differences between PHP versions.

### Requirements

- PHP 8.1 or higher
- PHP extensions: `ctype` and `mbstring`
- Composer
