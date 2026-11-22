This page sets up the plugin for development and runs the same checks as CI. It works on Linux, macOS and Windows with WSL.

## Requirements

- [Git](https://git-scm.com/)
- PHP 8.2 or newer, and [Composer](https://getcomposer.org/download/)
- [Node.js](https://nodejs.org/) 20 (see `.nvmrc`), for the build tasks
- [Docker](https://docs.docker.com/get-docker/), or any MySQL 8 server, for the test database

## Install

Fork the repository on GitHub, then clone your fork, replacing `USER_NAME` with your GitHub username:

```sh
git clone git@github.com:USER_NAME/openid-connect-generic.git
cd openid-connect-generic
composer install
npm ci
```

`composer install` also installs WordPress into `tools/local-env/wp/` for the test suite.

## Run the tests

Start a MySQL server for the test database. The tests drop and recreate its tables, so don't point them at a database you care about.

```sh
docker run -d --name oidc-test-db -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=password \
  -e MYSQL_DATABASE=wordpress_test \
  mysql:8.0
```

Then run the suite:

```sh
export WORDPRESS_ABSPATH="$PWD/tools/local-env/wp/"
export WORDPRESS_DB_HOST=127.0.0.1
export WORDPRESS_DB_USER=root
export WORDPRESS_DB_PASSWORD=password

composer phpunit
```

To run the suite as multisite, as CI also does:

```sh
WP_MULTISITE=1 composer phpunit
```

The PHPUnit configuration always requests a coverage report, so without Xdebug or PCOV installed PHPUnit prints a warning. Add `-- --no-coverage` to skip it: `composer phpunit -- --no-coverage`.

Stop the database with `docker stop oidc-test-db`, and start it again later with `docker start oidc-test-db`.

## Check coding standards and static analysis

```sh
composer lint      # PHPCS, WordPress Coding Standards
composer lint-fix  # fix what PHPCS can fix automatically
composer analyze   # PHPStan
```

GrumPHP checks every commit. Besides PHPCS and PHPStan, it refuses commits on branches named `main`, `master` or anything starting with `dev` (including `develop`), and commit subjects that end with a period. Commit on a feature branch, as described below.

## Build

```sh
npm run build  # regenerate the translation files, and README.md from readme.txt
```

## Try the plugin on a site

To test the plugin by hand, use any local WordPress site and link your clone into its plugins folder:

```sh
ln -s "$PWD" /path/to/wordpress/wp-content/plugins/openid-connect-generic
```

Then activate it in WP Admin. Your identity provider must allow the redirect URI shown on the plugin's settings page.

## Pull requests

Create a feature branch from `develop`, such as `123--short-description` for issue #123, and open your pull request against `develop`. The Unit Testing, Coding Standards, Static Analysis and Internationalization workflows run on every pull request. For a first-time contributor, they start once a maintainer approves them.

## Related Documentation

- [[Version Control & Release Management|Version-Control-&-Release-Management]]
- [[Hooks and Filters Reference|Hooks-and-Filters-Reference]]
- [[Settings Reference|Settings-Reference]]
