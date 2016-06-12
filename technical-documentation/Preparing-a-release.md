[**DEVELOPER DOCUMENTATION**](Tech Home) > [**RELEASE**](Prepairing a release)
# Prepare a release!

ElkArte uses the release system provided by github.

A few days before the release [start a draft](https://github.com/elkarte/Elkarte/releases/new) of the release announcement.<br />
In order to have a formatted result in the news section of the admin panel, remember to use html in the text of the release announcement.<br />
There are basically two kind of releases:
* minor and major releases with two attachments (a zip with the install package and one with an upgrade),
* micro releases with two attachments (a zip with the install package and one with a patch for the micro update)

This checklist is intended to be used as a template for the preparation of any release.

## Before the release
- [ ] Do a fresh clone of the repository
- [ ] Verify that index.php, SSI.php, install.php and upgrade.php have the correct CURRENT_VERSION and CACHE_STALE.
- [ ] generate detailed-version.js:
   * run ```generate_detailed-version.php``` from the root directory
   * move the newly generated ```detailed-version.js``` out of the package directory
   * delete ```generate_detailed-version.php```
   * **note**: ```generate_detailed-version.php``` will check that all the files changed during the preparation of the patch have the correct version number. The following git command is used by the script to obtain the list of files changed between two branches:
```
git log --name-only --pretty=oneline --full-index master..patch_1-0-x | grep -vE '^[0-9a-f]{40} ' | sort | uniq
```
- [ ] commit detailed-version.js to gh-pages:
   * checkout the gh-pages branch (fetch the repository if necessary)
   * create a new branch
   * replace the file ```detailed-version.js``` with the one just generated
   * commit the changes
   * push online and send a PR to the ElkArte repository
- [ ] create a pull request from the release branch (e.g. patch_1-0-x) to the master branch
- [ ] Write a draft of the release announcement. It should consist of:
   * a general description of the release
   * a *release notes* document including the major changes since the previous version (for development versions like alpha, beta and RC is the previous dev version, for final versions is the previous stable version).
   * a *known issues* document listing the major issues affecting the release (i.e. bugs not critical enough to be blocker, but potentially annoying)

The following command helps writing the list of changes used in the *release notes*:
```
git log --pretty=format:'[*][bugfix] %s ([url=https://github.com/elkarte/Elkarte/commit/%h]ref[/url]).' --abbrev-commit
```

## Packages creation check list:
- [ ] Do a fresh clone of the repository
- [ ] From the install directory, move the following files to the base directory:
   * Settings.php
   * Settings_bak.php
   * install.php
   * db_last_error.php
   * install_1-0_mysql.sql
   * install_1-0_postgresql.sql
- [ ] remove the following files and directories:
   * .git
   * .gitattributes
   * .gitignore
   * .scrutinizer.yml
   * .travis.yml
   * CONTRIBUTING.md
   * DCO.txt
   * phpdoc.yml
   * README.md
   * docs
   * install
   * tests
- [ ] create a package with the remaining files

## Complete the release
- [ ] Merge the pull request for the detailed-version.js update
- [ ] Merge the pull request from the patch branch to the master branch
- [ ] Create a new release at github using the announcement previously drafted, and attach the packed files
- [ ] ...
- [ ] Profit!!!