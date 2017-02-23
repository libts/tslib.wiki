## how to contribute
Ideally you fork the project on github, make your changes and create a pull request. You can, however, send your patch to the current maintainer, [Martin Kepplinger](mailto:martink@posteo.de) too. We don't have a mailing list at the moment. Before you send changes, it would be awesome if you checked the following:
* update the NEWS file's changelog if you added a feature
* update or add man pages if applicable
* update the README if applicable
* add a line containing `Fixes #XX` in your git commit message; XX being the github issue's number if you fix an issue
* update the wiki

## module development notes
For those creating tslib modules, it is important to note a couple things with regard to handling of the ability for a user to request more than one ts event at a time. The first thing to note is that the lower layers may send up less events than the user requested, because some events may be filtered out by intermediate layers. Next, your module should send up just as many events as the user requested in nr. If your module is one that consumes events, such as variance, then you loop on the read from the lower layers, and only send the events up when

1. you have the number of events requested by the user, or
2. one of the events from the lower layers was a pen release.

## coding style
We loosely tie to the [Linux coding style](https://www.kernel.org/doc/html/latest/process/coding-style.html)

## release procedure
A release can be done when either
* an issue tagged as "improvement" is implemented, or
* the previous release contains a user visible regression

The procedure looks like this:

1. update the NEWS file with the changelog
* switch to a new release/<version> branch
* update configure.ac versions
  * `AC_INIT` - includes the tslib package version. generally we increment the minor version
  * `LT_CURRENT` - increment **only if there are API changes** (additions / removals / changes)
  * `LT_REVISION` - always increment. should match the minor version of the package version
  * `LT_AGE` - increment **only if `LT_CURRENT` was incremented** and these **API changes are backwards compatible** (should always be the case, so it should match `LT_CURRENT`)
  * `LT_RELEASE` - matches the `AC_INIT` package version

3. update gitignore for autobuilt files
* autobuild and add the files for the tarball to git
* commit "add generated files for X.X release"
* git tag -s X.X
* git push origin release/X.X --tags
* make dist
* shas256sum <tarball> > <tarball>.sha256 for the 3 tarballs
* create a github release off the signed tag
* add the 6 files and the release notes
* publish and inform distributors
* celebrate!

## specifications relevant to tslib

### evdev interface used by input-raw
* [Wikipedia evdev](https://en.wikipedia.org/wiki/Evdev)
* [Linux event codes documentation](https://www.kernel.org/doc/Documentation/input/event-codes.txt)
* [Linux event codes definitions](https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/input-event-codes.h)