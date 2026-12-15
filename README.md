# Elmhurst Family Theme

Custom WordPress theme for the Elmhurst Family site, built on the Underscores starter theme. It provides the site's templates, navigation, styles, and front-end interactions, along with custom Gutenberg blocks powered by Advanced Custom Fields (ACF): Hero, Team, and Cards.

Theme PHP templates live in the theme root and `template-parts/`. Theme setup and shared functionality are in `functions.php` and `inc/`. Styles are authored in `sass/` and compiled into the CSS assets. Front-end JavaScript is in `js/`.

## Requirements

- WordPress with the Advanced Custom Fields plugin used by this site. The custom blocks and field groups depend on ACF.
- PHP 8.1 for the site's current runtime.
- Composer for PHP development tools.
- Node.js and npm for the stylesheet and JavaScript build tools.

## Install development dependencies

From the theme directory, install the Composer and npm dependencies:

```sh
composer install
npm install
```

Composer installs PHP_CodeSniffer, WordPress Coding Standards, and PHP syntax linting tools into `vendor/`. The `vendor/` directory is ignored by Git; `composer.json` and `composer.lock` define the dependencies and should be committed.

## PHP coding standards

Run these commands from the theme directory. `phpcs` reports coding-standard issues; `phpcbf` automatically fixes the issues it can. Review changes made by `phpcbf`, then run `phpcs` again. Some findings need to be fixed manually.

Check one file:

```sh
vendor/bin/phpcs inc/theme-styles.php
```

Automatically fix one file:

```sh
vendor/bin/phpcbf inc/theme-styles.php
```

Check or fix a directory (including PHP files in its subdirectories):

```sh
vendor/bin/phpcs inc
vendor/bin/phpcbf inc
```

Check or fix the whole theme:

```sh
vendor/bin/phpcs .
vendor/bin/phpcbf .
```

The theme's `phpcs.xml.dist` configures the WordPress standards and excludes dependency and build directories. Composer shortcuts are also available:

```sh
composer lint:wpcs
composer lint:php
```

`lint:wpcs` checks the theme against the configured coding standards. `lint:php` checks PHP files for syntax errors.

## Build assets

The npm scripts use Gulp to compile the theme assets:

```sh
npm run build   # Compile CSS and JavaScript
npm run css     # Compile CSS only
npm run js      # Compile JavaScript only
npm run watch   # Watch source files and rebuild on changes
```

## License

This theme is licensed under GPL-2.0-or-later. See [LICENSE](LICENSE).
