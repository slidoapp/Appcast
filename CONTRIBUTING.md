# How to Contribute

Thanks for your interest in contributing to Appcast! Here are a few general
guidelines on contributing and reporting bugs that we ask you to review.
Following these guidelines helps to communicate that you respect the time of
the contributors managing and developing this open source project. In return,
they should reciprocate that respect in addressing your issue, assessing
changes, and helping you finalize your pull requests. In that spirit of mutual
respect, we endeavor to review incoming issues and pull requests within 10
days, and will close any lingering issues or pull requests after 60 days of
inactivity.

Please note that all of your interactions in the project are subject to our
[Code of Conduct](/CODE_OF_CONDUCT.md). This includes creation of issues or
pull requests, commenting on issues or pull requests, and extends to all
interactions in any real-time space e.g., Slack, Discord, etc.

## Reporting Issues

Before reporting a new issue, please ensure that the issue was not already
reported or fixed by searching through our
[issues list](https://github.com/slidoapp/Appcast/issues).

When creating a new issue, please be sure to include a **title and clear
description**, as much relevant information as possible, and, if possible, a
test case. Include the Appcast version, your Swift version and your platform.
If Appcast reads a feed differently than Sparkle does, attach a minimal
appcast feed that shows the difference.

**If you discover a security bug, please do not report it through GitHub.
Instead, please see security procedures in [SECURITY.md](/SECURITY.md).**

## Sending Pull Requests

Before sending a new pull request, take a look at existing pull requests and
issues to see if the proposed change or fix has been discussed in the past, or
if the change was already implemented but not yet released.

We expect new pull requests to include tests for any affected behavior, and,
as we follow semantic versioning, we may reserve breaking changes until the
next major version release.

### Development

Appcast needs Swift 5.10 or newer. The CI builds the package in both the
Swift 5 and Swift 6 language modes, with strict concurrency checking turned on,
so a change must compile in both modes.

```sh
swift build                              # build the package
swift test                               # run all tests
swift test --filter='AppcastTests'       # run the unit tests only
swift test --filter='IntegrationTests'   # run the integration tests only
```

The integration tests in `Tests/IntegrationTests` check that Appcast behaves
like the original Sparkle implementation. Please do not remove an integration
test, even when it fails, because a failing test shows where Appcast differs
from Sparkle.

The package has no external dependencies, and we would like to keep it that
way. Open an issue to discuss a new dependency before you add one.

Instructions for AI coding agents live in [AGENTS.md](AGENTS.md).
Contributions made with coding agents follow the same rules as any other
contribution, and the human author is responsible for them.

## Other Ways to Contribute

We welcome anyone that wants to contribute to Appcast to triage and reply to
open issues to help troubleshoot and fix existing bugs. Here is what you can
do:

- Help ensure that existing issues follows the recommendations from the
  _[Reporting Issues](#reporting-issues)_ section, providing feedback to the
  issue's author on what might be missing.
- Review existing pull requests, and testing patches against real existing
  applications that use Appcast.
- Write a test, or add a missing test case to an existing test.

Thanks again for your interest on contributing to Appcast!

:heart:
