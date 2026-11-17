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

Stop the database with `docker stop oidc-test-db`, and start it again later with `docker start oidc-test-db`.

## Check coding standards and static analysis

```sh
composer lint      # PHPCS, WordPress Coding Standards
composer lint-fix  # fix what PHPCS can fix automatically
composer analyze   # PHPStan
```

GrumPHP runs PHPCS and PHPStan on every commit.

## Build

```sh
npm run build  # regenerate the translation files, and README.md from readme.txt
```

## Pull requests

Branch from `develop` and open your pull request against `develop`. The Unit Testing, Coding Standards, Static Analysis and Internationalization workflows run on every pull request.

## Related Documentation

- [[Version Control & Release Management|Version-Control-&-Release-Management]]
- [[Hooks and Filters Reference|Hooks-and-Filters-Reference]]
- [[Settings Reference|Settings-Reference]]
