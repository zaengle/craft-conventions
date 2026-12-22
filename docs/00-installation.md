# Installation

## Requirements

This plugin requires Craft CMS 4.1.0 & PHP 8.0+

## Installation

```bash
composer require zaengle/craft-conventions
./craft plugin/install conventions
```

### Configuring the plugin

Conventions is entirely configured via its config file, a starter version of which will be created at `config/craft/conventions.php` as part of the plugin install command. It ships with defaults that suit how we work at [Zaengle](https://zaengle.com/), but it is completely customizable to fit your own workflow.

If you are upgrading from Craft 5, move your existing `config/conventions.php` to `config/craft/conventions.php`.

See the [next page](/01-basic-usage.md) for more information about how to set the plugin up for your needs.
