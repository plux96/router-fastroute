# Upgrading Instructions for Yii Router FastRoute Adapter

This file contains the upgrade notes. These notes highlight changes that could break your
application when you upgrade the package from one version to another.

> **Important!** The following upgrading instructions are cumulative. That is, if you want
> to upgrade from version A to version C and there is version B between A and C, you need
> to follow the instructions for both A and B.

## Upgrade from 4.x

- `UrlGenerator::setDefaultArgument()` with `null` as value now removes the default argument previously set for
  the name instead of casting it to an empty string. To store an empty string default, pass `''` explicitly:
  `$urlGenerator->setDefaultArgument('locale', '')`.
- Passing `null` as an argument value to `UrlGenerator::generate()`, `generateAbsolute()` or `generateFromCurrent()`
  now suppresses the default for this call only.
  - For `generate()` and `generateAbsolute()`, omit the key to use the default. For example, use
    `$urlGenerator->generate('home')` instead of `$urlGenerator->generate('home', ['locale' => null])`.
  - For `generateFromCurrent()`, omitting the key keeps the current route's value if it has one.
    To use the default in that case, pass its value explicitly, for example
    `$urlGenerator->generateFromCurrent(['locale' => 'uz'])` if the default is `uz`.
- Suppressing a default argument that corresponds to a required route placeholder makes URL generation fail with
  `RuntimeException` since there is no value to substitute the placeholder with. Pass an explicit argument value
  instead of `null`.
