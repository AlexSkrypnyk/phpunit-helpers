# Contributing

Thank you for considering a contribution to this project. This guide covers setting up a local environment and running the linting and tests. To release a version, follow [`RELEASING.md`](RELEASING.md).

## Requirements

- PHP 8.3 or newer
- Composer

## Setup

    composer install

To start from a clean state, remove the installed dependencies and the lock file first:

    composer reset
    composer install

## Linting

`composer lint` runs PHP_CodeSniffer, PHPStan at level 9 and Rector in dry-run mode:

    composer lint

`composer lint-fix` applies the fixes that Rector and PHP_CodeSniffer can make automatically:

    composer lint-fix

## Testing

    composer test

`composer test-coverage` runs the same suite with coverage, writing an HTML report to `.logs/.coverage-html/index.html` and a Cobertura report to `.logs/cobertura.xml`:

    composer test-coverage

A single file or a single test method can be run directly:

    ./vendor/bin/phpunit tests/Unit/ProcessTraitTest.php
    ./vendor/bin/phpunit --filter testMethodName

Tests in the `manual` group are excluded from the default suite. They exist to be read rather than asserted on, and some of them fail by design so that the failure output can be inspected. Run them on demand:

    ./vendor/bin/phpunit --group=manual

## Benchmarking

`composer benchmark` runs PHPBench once and reports the timings:

    composer benchmark

There is no stored baseline. A comparison measures both revisions on the machine it runs on, because the spread between two hosts is several times larger than the change most benchmarks are meant to detect.

`composer benchmark-compare` measures two checkouts back to back and asserts that no subject in the head one got slower by more than the threshold, which defaults to 15%:

    mkdir -p .artifacts/bench
    git clone -q --no-hardlinks . .artifacts/bench/base
    git -C .artifacts/bench/base checkout main
    git clone -q --no-hardlinks . .artifacts/bench/head
    cp -R vendor .artifacts/bench/base/vendor
    cp -R vendor .artifacts/bench/head/vendor
    composer benchmark-compare -- --base=.artifacts/bench/base --head=.artifacts/bench/head

Give the two checkouts names of the same length and the same toolchain. A subject that resolves against the working directory pays for every character of that path, so unequal names would be reported as a difference between the revisions. The script warns when the two paths differ in length.

Reports are written to `.logs/performance-report.*` as JSON, CSV and HTML.

Benchmark subjects live in `benchmarks/` and cover the traits that do pure computation. The traits that spawn processes or touch the filesystem are excluded on purpose: their deviation on a shared runner swamps the cost being measured.

## Pull requests

Continuous integration runs the test suite on Ubuntu and Windows, in 22 legs per operating system. The legs cover:

- PHP 8.3, 8.4, 8.5 and 8.6
- Symfony 6, 7 and 8
- The newest and the lowest dependencies

The version each leg installs comes from the constraint in `composer.json` through `.github/scripts/symfony-constraint.php`, so the workflow itself names no Symfony version. Linting runs on the Ubuntu leg with PHP 8.4, Symfony 8 and the newest dependencies. Tests that need POSIX utilities skip themselves on Windows. The `Audit` workflow also scans each pull request against `main` or a `feature/**` branch with CodeQL and Semgrep. Make sure `composer lint` and `composer test` pass locally before you open a pull request.

To report a security issue, follow [`SECURITY.md`](SECURITY.md) instead of opening a pull request.

## Maintain the project

Only the project's maintainers need the steps in this section.

### Update from the template

To pull the latest infrastructure from the Scaffold template into this project, ask Claude Code to "update scaffold". Claude Code follows the instructions in [`AGENTS.md`](AGENTS.md).

### Configure the GitHub repository

To apply the Scaffold repository settings, labels, security settings and rulesets to this project's GitHub repository, wait until every CI workflow on `main` finishes. The command reads the required checks from that run. Then run the following command in the project's root directory:

```bash
curl -fsSL https://getscaffold.dev/install.sh | bash -s -- github --no-github-labels-prune
```

The `--no-github-labels-prune` option keeps the repository's own labels, which the command otherwise deletes. The command needs [GitHub CLI](https://cli.github.com) and a GitHub token in `SCAFFOLD_GITHUB_TOKEN`. The [GitHub repository setup](https://getscaffold.dev/github) page lists the permissions the token needs.

After the repository is configured, follow [Harden your project](https://getscaffold.dev/harden) for the security steps that only the project's owner can take, such as earning the OpenSSF Best Practices badge.
