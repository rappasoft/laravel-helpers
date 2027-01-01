---
title: Installation
weight: 4
---

## Requirements

- PHP 8.1 or higher
- PHP extensions: `ctype` and `mbstring`
- Composer

## Installation

You can install the package via composer:

```bash
composer require rappasoft/laravel-helpers
```

## Version Compatibility

Version 3.x requires PHP 8.1 or later with `ctype` and `mbstring`. The CI suite covers PHP 8.1 through 8.6. Use a [supported PHP release](https://www.php.net/supported-versions.php) for production.

PHP 8.5 and later provide native `array_first()` and `array_last()` functions that accept only an array. See the [usage guide](https://rappasoft.com/docs/laravel-helpers/v3/usage) for portable filtering and default values.

## After Installation

Once installed, all helper functions are automatically available in your project. No additional configuration is required!

```php
<?php

require 'vendor/autoload.php';

$data = ['user' => ['name' => 'Taylor']];
$slug = str_slug('Hello World'); // "hello-world"
$value = array_get($data, 'user.name'); // "Taylor"
$isEmpty = blank($value);
```
