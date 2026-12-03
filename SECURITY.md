# Security policy

## Supported versions

Please reproduce vulnerabilities on the latest available FeedAgent 1.x release or current default branch. The current package targets PHP 7.4; PHP itself is end of life and its runtime security is not covered by this policy.
Older releases are assessed case by case; upgrading is recommended.
No security support is promised for end-of-life PHP runtimes.

## Reporting a vulnerability

Report suspected vulnerabilities privately, not in a public issue or pull
request. Use [GitHub private vulnerability reporting](https://github.com/Tornevall/tornelib-php-feedagent/security/advisories/new)
if enabled, or contact the maintainer at [thorne@tornevall.net](mailto:thorne@tornevall.net),
as published in the Composer package metadata.

Include the affected package and PHP versions, a minimal reproduction with
synthetic data, expected and actual behavior, potential security impact,
and any known workaround or prior disclosure. Do not include real
credentials, personal data or production traffic. Test only systems you own
or have explicit authorization to test.

## Coordinated disclosure

Allow the maintainer an opportunity to investigate and prepare a fix before
public disclosure. No specific response or remediation deadline is guaranteed.
Confirmed vulnerabilities may be documented through a GitHub security advisory
and release notes. Ordinary non-security bugs belong in the public issue tracker.
