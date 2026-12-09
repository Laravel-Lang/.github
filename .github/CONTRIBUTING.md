# Contributing

We welcome contributions to Laravel Lang and credit contributors for their work.

## Where to contribute

Fork [Mona](https://github.com/Laravel-Lang/mona) and open a pull request against `main` for changes to its translations, PHP packages, or documentation. Mona exports packages such as Lang, Attributes, and HTTP Statuses to their individual repositories.

For other [Laravel Lang projects](https://github.com/orgs/Laravel-Lang/repositories), open your pull request in the project's repository and follow its contribution instructions.

## Fix or add a translation

1. Find the English phrase in the relevant package's `src/<Package>/source/` directory.
2. Edit the translated value in `src/Library/locales/<locale>/default.json` or add an entry if it is missing. Use the exact English source phrase as the JSON key.
3. Preserve placeholders and plural forms. For an inline validation message, use the same source key in `inline.json`. Omit `:attribute` from the translated value, refer to the field generically, and keep the other placeholders.
4. If the translation intentionally matches the English source, add the source phrase to `excludes` in the locale's `_settings.json` so the translation status report skips it.

If an English source phrase contains an upstream typo, report it to the upstream project. Country, currency, and locale names have their own data files. [Locales and translated names](https://laravel-lang.com/locales)

## Add a locale

Check the list of [supported locale codes](https://laravel-lang.com/available-locales). For a code already in the list, add or update its dictionary in `src/Library/locales/`. Toolkit can [create missing locale directories](https://laravel-lang.com/toolkit#manage-locale-directories).

To propose a new locale code, start a discussion in [Laravel Lang Ideas](https://github.com/orgs/Laravel-Lang/discussions/categories/ideas).

## Prepare your pull request

Run the checks for your change and describe what you changed in the pull request. For translations, include the locale code.

- [Set up Mona for package development](https://laravel-lang.com/contributing#develop-packages)
- [Run Mona's local checks](https://laravel-lang.com/contributing#run-local-checks)
- [Edit and preview Mona's documentation](https://laravel-lang.com/contributing#edit-the-documentation)
