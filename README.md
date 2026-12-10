# About php-devbox

php-devbox provides a containerized PHP 8.5 command-line environment for coding
exercises and local software development.
The project is maintained by Stefan Priebsch <stefan@thephp.cc>.

php-devbox works particularly well for code examples on https://the-fluent-developer.com
and for coding exercises in Stefan's trainings at https://thephpcc.academy.

## Installation

Install Podman or Docker. If both are available, php-devbox uses Podman.

Clone the repository and run the installer from its root directory.

```bash
git clone https://github.com/spriebsch/php-devbox.git
cd php-devbox
bin/install
```

The installer builds the image as your user, then uses `sudo` to create the
`php-devbox` symlink and copy `show-coverage` into `/usr/local/bin`.
Keep the checkout in place because the symlink points to `bin/php-devbox` there.

## Updating PHP

The image uses Ubuntu 24.04 and PHP 8.5 packages from Ondřej Surý's `ppa:ondrej/php`.
PHP and its extensions use the versions available from the package repository
when the package installation step runs.

To fetch the current base image and install fresh packages, run the following
from the php-devbox directory with the same container engine and user account
you use to run php-devbox. For Docker, replace `podman` with `docker`.

```bash
podman build --pull --no-cache -t php-devbox:latest -f container/Containerfile .
```

## Working inside the container

In the shell, change to your project directory (the directory that contains the PHP code you want to work on). 
Usually, your project directory will have a `src/` folder containing the PHP code. 
Do not change into the `src/` folder, but stay in the project's root directory.

So from your project directory, run the container with

```bash
php-devbox
```

This starts a shell in a container with the hostname `php-devbox`. Your project
directory is mounted at `/workspace`, so changes there are saved on the host.
The container is removed when the shell or command exits.

You can now run PHP scripts with

```bash
php src/example.php
```

### Running commands inside the container

You can execute any command directly inside the container by passing it to php-devbox.
If no command is provided, an interactive shell is started.

Examples:

```bash
# Show PHP version
php-devbox php -v

# Run a PHP script
php-devbox php src/example.php

# Run Composer in your current project
php-devbox composer install

# Rebuild the autoloader for your project
php-devbox composer dump-autoload

# Run PHP inline
php-devbox php -r 'echo "Hello from container!\n";'
```

## Running tools

The following tools are pre-installed in the container:

```bash
# Run PHPUnit
phpunit

# Run Composer
composer install
composer require package/name
composer update

# Run PHPStan
phpstan

# Run Infection
infection

# Run PHP-CS-Fixer
php-cs-fixer

# Run PHPBench
phpbench
```

PHPUnit, PHPStan, Infection, PHP-CS-Fixer, and PHPBench each have their own
Composer project under `container/tools/` and are installed from their lock
files. To update a tool, run Composer from the php-devbox checkout and rebuild
the image.

```bash
composer update --working-dir=container/tools/phpunit
bin/build
```

## Generating a coverage report

From the root of a project with PHPUnit configured for coverage, run either
`php-devbox code-coverage` or `php-devbox path-coverage`. Both commands enable
Xdebug coverage and write an HTML report to `build/code-coverage/index.html`.
`path-coverage` also collects branch and path coverage.

To open the report in your browser, run `show-coverage` from the project root on
the host. The helper uses `gio open`. You can also open the HTML file directly.

## Exiting the container

To leave the container, use

```bash
exit
```

## Troubleshooting

### "Error: call this script from the php-devbox directory"

The `bin/install` and `bin/build` scripts must be run from the root of the `php-devbox` directory.

### Docker permission issues

If Docker reports a permission error, check that `docker info` works under the
account you use for `bin/install` and `php-devbox`.

# Frequently Asked Questions

## Why is there no git configuration in the container?

While `git` is installed, your local git setup usually requires SSH keys and your global git configuration.
The container does not have access to these files by default.

You should therefore perform any git operations on the host itself.
