# Security Policies and Procedures

This document outlines security procedures and general policies for the
Appcast project.

- [Disclosing a security issue](#disclosing-a-security-issue)
- [Vulnerability management](#vulnerability-management)
- [Supported versions](#supported-versions)
- [Scope](#scope)
- [Security advisories](#security-advisories)

## Disclosing a security issue

The Appcast maintainers take all security issues in the project seriously.
Thank you for improving the security of Appcast. We appreciate your dedication
to responsible disclosure and will make every effort to acknowledge your
contributions.

Here are some helpful details to include in your report:

- a detailed description of the issue
- the steps and configuration required to reproduce the issue, such as a
  minimal appcast feed that triggers it
- versions of the project that may be affected by the issue
- whether the issue has already been reported elsewhere, or a CVE has been
  requested
- if you have already developed a fix, a copy of the fix that you wish to
  contribute to the project
- if known, any mitigations for the issue

To file your report, please reach out via the
[Cisco Open security contact email](mailto:oss-security@cisco.com). Do not open
public issues or pull requests for security problems. To protect the security
of Appcast and its users, we ask reporters to keep details of the issue
confidential until a fix is available or an agreed upon disclosure date has
passed.

After the initial reply to your report, the maintainers may ask for additional
information or guidance, and where appropriate provide you with updates on
progress.

## Vulnerability management

When the maintainers receive a disclosure report, they will assign it to a
primary handler. The primary handler is responsible for coordinating the
process to address the disclosure report, which may include validating the
report, and if we have validated the existence of an exploitable
vulnerability. Some steps when receiving a report may include:

- validating and assessing its severity
- determining affected versions of the project
- developing fixes and/or recommended mitigations for affected releases
- preparing a security advisory

## Supported versions

Only the [latest release](https://github.com/slidoapp/Appcast/releases/latest)
receives security fixes.

## Scope

This policy covers the Appcast library code in this repository. Appcast parses
appcast feeds and decodes the update signatures they contain, but it does not
download updates or verify signatures. The application that uses Appcast is
responsible for those steps.

Appcast is based on the appcast implementation of the
[Sparkle project](https://sparkle-project.org). If an issue also affects
Sparkle, please report it to Sparkle through its
[security page](https://github.com/sparkle-project/Sparkle/security) as well.

## Security advisories

Appcast publishes security advisories
[in the project repository](https://github.com/slidoapp/Appcast/security/advisories/),
in a machine readable format (where appropriate). Advisories typically include
information describing the vulnerability, affected and fixed versions, the
assigned severity rating, and recommended mitigations (if any).
