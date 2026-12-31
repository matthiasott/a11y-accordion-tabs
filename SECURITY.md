# Security Policy

Thank you for helping to keep a11y-accordion-tabs and its users safe.

## Supported versions

Only the [latest release](https://github.com/matthiasott/a11y-accordion-tabs/releases/latest) of a11y-accordion-tabs receives security updates. Please update before you report an issue, if you can.

## Reporting a vulnerability

**Please don't report vulnerabilities in public**, for example in issues, discussions, pull requests, forums, or chat.

Report them privately instead:

- Use the [private reporting form](https://github.com/matthiasott/a11y-accordion-tabs/security/advisories/new) on GitHub.

Please include:

- the affected version and any relevant configuration
- steps to reproduce the issue, or a minimal proof of concept
- the impact: what an attacker could do, and what access they would need

You're welcome to use scanners or AI tools, but please verify the issue yourself before you report it.

Please test only on installations that belong to you, and never on other people's sites, accounts, or data.

## What happens next

1. I confirm that I received your report within 10 working days.
2. I tell you whether I can reproduce the issue, and how I rate it, within 20 working days.
3. I keep you up to date while I work on a fix.
4. I release the fix and publish a security advisory. I credit you in it, unless you prefer to stay anonymous.

Please keep the details private until the advisory is out. If there is no fix after 90 days, I'll agree on a publication date with you.

Please don't request a CVE ID yourself. I request one through GitHub where it is appropriate.

I don't offer a bug bounty.

## Scope

This policy covers the a11y-accordion-tabs script, its minified build, the npm package, and the example markup in the README and demo.

Examples of issues I want to hear about:

- a crafted link that runs code or sends visitors to another site when deep links (`data-deep-link`) are turned on
- a `data-*` attribute, constructor option, or panel ID whose value ends up running as code
- safely escaped text in a tab or panel that the script turns into active HTML
- code in the minified file or the npm package that doesn't come from the source in this repository

Not covered:

- vulnerabilities in browsers or in the development tools, such as Playwright, ESLint, or Sass. Please report those to their maintainers. If a11y-accordion-tabs uses them in an unsafe way, I do want to know.
- unsafe HTML that a site puts into its own tabs or panels. The script enhances the markup it finds and doesn't sanitize it.
- scanner results or theoretical issues without a realistic way to exploit them
