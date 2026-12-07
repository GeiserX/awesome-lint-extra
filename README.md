<div align="center">
  <img src="https://raw.githubusercontent.com/GeiserX/awesome-lint-extra/main/docs/images/banner.svg" alt="awesome-lint-extra" width="700">
  <br><br>
  <p>
    <a href="https://pypi.org/project/awesome-lint-extra/"><img src="https://img.shields.io/pypi/v/awesome-lint-extra?style=flat-square" alt="PyPI"></a>
    <a href="https://github.com/GeiserX/awesome-lint-extra/actions/workflows/tests.yml"><img src="https://github.com/GeiserX/awesome-lint-extra/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>
    <a href="https://github.com/GeiserX/awesome-lint-extra/blob/main/LICENSE"><img src="https://img.shields.io/github/license/GeiserX/awesome-lint-extra?style=flat-square" alt="License"></a>
    <a href="https://github.com/GeiserX/awesome-lint-extra/releases/latest"><img src="https://img.shields.io/github/v/release/GeiserX/awesome-lint-extra?style=flat-square&label=release" alt="Release"></a>
    <a href="https://codecov.io/gh/GeiserX/awesome-lint-extra"><img src="https://img.shields.io/codecov/c/github/GeiserX/awesome-lint-extra?style=flat-square" alt="Coverage"></a>
    <a href="https://owndata.club/projects/awesome-lists/"><img src="https://owndata.club/assets/badge/member.svg" alt="Member of OwnDataClub"></a>
  </p>
</div>

---

Command-line linter for [awesome lists](https://github.com/sindresorhus/awesome), also packaged as a GitHub Action. Validates entry format, alphabetical order, badge presence, and URL hosts.

Designed as a complement or replacement for [awesome-lint](https://github.com/sindresorhus/awesome-lint) when your list uses advanced formatting (clickable badges, custom tags, etc.) that the standard linter doesn't support.

## Features

- Entry format: `- [Name](url) ... - Description.`
- Description style: starts with a capital letter, ends with a period, does not start with the project name.
- Alphabetical order: entries sorted within each section and subsection.
- No duplicate URLs: each project listed once.
- URL host check: only approved git hosting domains (configurable).
- Badge presence: optionally require shields.io badges (stars, last commit, language, license).
- Custom tag badges: require coloured tag badges (for example an EU regulation or a Spanish institution).
- Table of contents: every entry in the contents list has a matching `##` section.

## Quick start

```bash
pip install awesome-lint-extra
awesome-lint-extra   # run in the folder that holds README.md; exit code 1 on errors
```

As a GitHub Action, after `actions/checkout`:

```yaml
- uses: GeiserX/awesome-lint-extra@v1.1.1
  with:
    require_badges: 'true'
```

The full workflow and running from a checkout without installing are in [Getting started](https://github.com/GeiserX/awesome-lint-extra/blob/main/docs/getting-started.md).

The repo also ships `links-changed`, the PR link check the GeiserX awesome lists share. It runs lychee over only the README lines a pull request adds or changes, with a second pass a minute later, after a checkout with `fetch-depth: 0`:

```yaml
- uses: GeiserX/awesome-lint-extra/links-changed@main
```

## Documentation

- [Getting started](https://github.com/GeiserX/awesome-lint-extra/blob/main/docs/getting-started.md): pip, the GitHub Action and a checkout.
- [Configuration](https://github.com/GeiserX/awesome-lint-extra/blob/main/docs/configuration.md): `.awesomerc.json` keys and Action inputs.

## Useful tools & discounts

Other tools and discounts from the same author:

- **[CashPilot](https://github.com/GeiserX/CashPilot)** — another project by the same author: a self-hosted dashboard that puts idle homelab hardware to work.
- More tools and discounts across GeiserX projects: **[geiserx.github.io/referrals](https://geiserx.github.io/referrals/)**.

<sub>Some links above may be affiliate links — if you use them, the author may earn a small commission at no extra cost to you, which helps keep this project maintained. Direct support: [GitHub Sponsors](https://github.com/sponsors/geiserx) · [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).</sub>

## License

[GPL-3.0-or-later](https://github.com/GeiserX/awesome-lint-extra/blob/main/LICENSE)
