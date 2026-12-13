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
  now suppresses the default argument for this call only. To keep using the default argument, omit the key instead
  of passing `null`: `$urlGenerator->generate('home')` instead of `$urlGenerator->generate('home', ['locale' => null])`.
- Suppressing a default argument that corresponds to a required route placeholder makes URL generation fail with
  `RuntimeException` since there is no value to substitute the placeholder with. Pass an explicit argument value
  instead of `null`.
