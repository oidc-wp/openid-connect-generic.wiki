The `main` branch of the repository represents a stable, released, versioned plugin release. Ongoing development will happen in feature branches branched off a `develop` branch, which is itself branched off `main`. This pattern is commonly referred to as [the Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows#gitflow-workflow).

## Branching

New features should be branched off `develop` and, once complete, merged back into `develop` via a Pull Request, using a squash merge in order to keep a clean commit history.

### Commits

Commits should be small and independent items of work, containing changes limited to a distinct idea. Distinct commits are essential in keeping features separate, pushing specific features forward, or reversing or rolling back code if necessary.

#### Commit Messages

The first line of a commit message is a brief summary of the changeset, describing the expected result of the change or what is done to affect change.

```sh
git log --oneline -4

# f8a844b Fixes invalid wp-env plugin configuration (#225)
# 1a419d6 Fixes space/typo with Wiki link (#224)
# cbd1a07 Fixes Support GitHub Issue Template (#223)
# 238f8c6 Adds Contribution Guide and Issue & PR Templates (#222)
```

This brief summary is always required. It is around 50 characters or less, always stopping at 60 characters. The high visibility of the first line makes it critical to craft something that is as descriptive as possible within space limits.

```sh
git commit -m "Adds Additional Validation & Fixes Redirect Back URL"
```

Separated from the summary by a blank line is the longer description. It is optional and includes more details about the commit and its repercussions for developers. It may include links to the related issue, side effects, other solutions that were considered, or backstory. A longer description may be useful during the merge of a feature branch, for example.

```sh
git commit

# Adds Additional Validation & Fixes Redirect Back URL
# 
# Closes #298 .
# Closes #300 .
# Adds URL request validation.
# Updates the way the redirect back URL is formed.
# Consolidates make_authentication_url & get_authentication_url.
# Fixes redirect client back support for login button and make authentication URL.
# Fixes Redirect URL Logic to Handle Sub-directory Installs.
# Provides proper home page login for redirect back.
# Provides proper sub-page login for redirect back.
# Support non-permalink sites.
```

### Merges

In order to avoid large merge conflicts, merges should occur early and often. Do not wait until a feature is complete to merge ```main``` into it. Merging should be done as non-fast-forwards (`--no-ff`) to ensure a record of the merge exists.

## Preparing a Release

When `develop` is at a state where it's ready to form a new release, create a new `release/<version>` branch off of `develop`. In this branch, you'll bump version numbers, update documentation, and generally prepare your release.

### Versioning

We follow the [WordPress Core style of versioning](https://make.wordpress.org/core/handbook/about/release-cycle/version-numbering/) rather than traditional [SemVer](https://semver.org/). This means that a move from version 3.9 to 4.0 is no different from a move from version 3.8 to 3.9. When a **PATCH** version is released it represents a bug fix, or non-code, only change.

#### Version Bump

Updating the plugin version uses [NPM package versioning](https://docs.npmjs.com/cli/v7/commands/npm-version) along with a Grunt task that will update key plugin code and documentation with a matching version.

```ssh
npm run version:bump major | minor | patch
```

Examples of incrementing the plugin version would be:

##### 3.8.5 to 3.8.6

```ssh
npm run version:bump patch
```

##### 3.8.5 to 3.9.0

```ssh
npm run version:bump minor
```

##### 3.9.1 to 4.0.0

```ssh
npm run version:bump major
```

##### to 4.0.1

To set a specific version without a **PATCH**/**MINOR**/**MAJOR** you can supply that specific version.

```ssh
npm run version:bump 4.0.1
```

### Update the Change Logs

This repository contains a `CHANGELOG.md` file, to help provide an accurate, up-to-date record of changes that make it easy to see – in human-friendly terms – what has changed between releases without having to read through the entire Git history. As a general rule, every merge into the `develop` branch should contain at least one line in the change log, describing the feature or fix. This changelog is used as the source for the changelog found in the plugin `readme.txt`, which is also available to users of the WordPress.org plugin repository. Both the `CHANGELOG.md` and the `readme.txt` need to be independently updated.

### Generate a Build

This includes running some checks, updating the GitHub `README.md` from the WordPress plugin `readme.txt`, and generating an updated language POT file.

```ssh
npm run build
```

### Commit & Merge Prepared Release

Once the release changes are ready commit and push the branch to GitHub. Open up a Pull Request against `main` and merge the release branch (using a non-fast-forward merge which is the default style of GitHub Pull Request merge) into `main` for deployment.

## Deploying

Once all code quality checks have completed against `main` prepare a new GitHub Release using the "Draft a new release" functionality. Include a Tag that matches the version bump that was performed in in the release branch, targeting the `main` branch. Provide a release title that indicates the version and type of release (i.e. "3.8.5 Maintenance Release", "3.9.0 Feature Release"). The release description should be the same as the Changelog entry for the same release number. When all items have been provided "Publish release".

When a release is published a GitHub Action will be triggered to build a release version of the plugin and deploy it to the WordPress.org Plugin repository via Subversion.

## Post-Release Finalization

Once the release has been deployed, merge `main` into `develop` through a Pull Request, using a merge commit rather than a squash merge, so that `develop` includes all of the work that was done in the release branch and is aware of the current state of `main`.


***
**Credits**: *Much of these instructions were written using the [10up Version Control Best Practices](https://10up.github.io/Engineering-Best-Practices/version-control/) as a baseline.*