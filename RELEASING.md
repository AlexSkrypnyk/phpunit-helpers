# Releasing

Follow this guide to release a new version of this project. It's for maintainers with the maintain or admin role, because the repository's `tags` ruleset lets only those roles create a tag. It covers what a release publishes and the steps to publish a version. To change the code, follow [`CONTRIBUTING.md`](CONTRIBUTING.md).

To change how this project releases, follow [Change the release process](#change-the-release-process).

## What a release publishes

A release publishes a version tag and nothing else. The release carries no assets: Composer installs the library from the code at the tag, through Packagist.

A version tag is 3 numbers with an optional suffix, such as `1.2.3` or `1.2.3-rc.1`, with no `v`. Tag a commit on `main` only.

The `Draft release notes` workflow keeps a draft release, with notes for every pull request merged into `main`.

## Release a version

A release of this project starts on the repository's **Releases** page. Publishing the draft release creates its tag.

To release a version:

1. On the **Releases** page, click **Edit** on the draft release. If there's no draft, open the latest `Draft release notes` run for `main` on the **Actions** tab, click **Re-run all jobs** and edit the draft it creates.
2. Set the target to `main`. Keep the drafted tag, or set it to another version, such as `1.2.3`.
3. If you changed the tag, set the release title to the same version. In the notes, replace the drafted version at the end of the **Full Changelog** link.
4. Optional: Edit the release notes.
5. Click **Publish release**. GitHub creates the tag.
6. Confirm that the release page shows the release as immutable.
7. Confirm that the new version appears on the [Packagist page](https://packagist.org/packages/alexskrypnyk/phpunit-helpers).

## Change the release process

The maintainers decide how this project releases. To change where a release starts or to attach assets to it, add a release workflow in `.github/workflows`.

When the process changes, update this guide in the same pull request as the workflow change. Keep these parts of the guide current:

- Where a release starts, and the commands or buttons that start it
- What each workflow publishes, and where
- The secrets and settings each workflow needs
- The checks that confirm a release worked

The [Scaffold release documentation](https://getscaffold.dev/ci/release) explains each release workflow in depth.
