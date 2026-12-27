<p align="center">
  <a href="https://www.openaustralia.org.au"><img src="docs/images/readme-banner.png" width="100%" alt="OpenAustralia.org.au: read and search what's said in Parliament"></a>
</p>

<h3 align="center">Keeping tabs on your representatives in the Australian Parliament</h3>

<p align="center"><a href="https://www.openaustralia.org.au">openaustralia.org.au</a> is brought to you by the <a href="https://oaf.org.au">OpenAustralia Foundation</a>.</p>

<p align="center">
  <a href="https://www.openaustralia.org.au"><b>Website</b></a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="docs/runbooks/README.md">Runbooks</a> ·
  <a href="#contributing">Contributing</a> ·
  <a href="#support-our-work">Support our work</a>
</p>

<p align="center">
  <a href="https://github.com/openaustralia/openaustralia/commits/main"><img src="https://img.shields.io/github/last-commit/openaustralia/openaustralia?style=flat-square&amp;color=0f766e" alt="Date of the last commit"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-AGPL--3.0-26343b?style=flat-square" alt="Licence: AGPL 3.0"></a>
  <a href="#contributing"><img src="https://img.shields.io/badge/contributions-welcome-0f766e?style=flat-square" alt="Contributions welcome"></a>
</p>

## Introduction

For all its faults and foibles, our democracy is a profound gift from previous generations. Yet most people don't know the name of their representative, let alone what they do or say in their name.

We aim to help bridge this growing democratic disconnect, in the belief that there is little wrong with Parliament that a healthy mixture of transparency and public engagement won't fix.

OpenAustralia.org.au makes the official record of Federal Parliament - Hansard - searchable and easy to follow. Find what your representatives said, and get an email when they speak about what matters to you.

### What this repository is

This is the master OpenAustralia.org.au repository. Here you'll find [issue tracking](https://github.com/openaustralia/openaustralia/issues) for the whole project and how to deploy it. This repository doesn't contain much code itself; almost everything lives in submodules.

The submodules are:

* The web application: [openaustralia/twfy](https://github.com/openaustralia/twfy)
* The parser: [openaustralia/openaustralia-parser](https://github.com/openaustralia/openaustralia-parser)
* Shared libraries: [openaustralia/phplib](https://github.com/openaustralia/phplib), [openaustralia/perllib](https://github.com/openaustralia/perllib), [openaustralia/rblib](https://github.com/openaustralia/rblib), [openaustralia/shlib](https://github.com/openaustralia/shlib)

> [!TIP]
> **Something broken?** See the [runbooks](docs/runbooks/README.md) for how to diagnose and fix deploys, the daily parse, search, alert emails, the database and backups.

## Getting started

### Setup

```bash
make init-submodules   # git submodule update --init
make init-bundle       # bundle install (deploy tooling only)
```

This repository's own `Gemfile` is deployment tooling (Capistrano and friends), pinned to Ruby 3.4.9 (`.ruby-version`). It isn't the app runtime - `config/deploy.rb` reads `openaustralia-parser/.ruby-version` and uses `openaustralia-parser/Gemfile` for that.

### Development

This repository is deployment tooling and issue tracking, not a development environment. To work on the code itself:

* **The web application (`twfy`)**: the maintained Docker Compose development environment is in the `twfy` submodule. See the [twfy README](https://github.com/openaustralia/twfy#readme) - roughly `make up`, then `make docker-db-seed`, with the site at <http://localhost>.
* **The parser (`openaustralia-parser`)**: see that submodule's own README.

## Deployment

Today every deploy is run by a person with these Make targets. [Deployment](docs/deployment.md) covers what deploying requires.

```bash
make staging-deploy
make production-deploy
```

## Documentation

- [Deployment](docs/deployment.md): <a id="update-submodules-with-dependabot"></a>[Update submodules with Dependabot](docs/deployment.md#update-submodules-with-dependabot), <a id="deploying-from-github-actions-not-working-yet"></a>[Deploying from GitHub Actions (not working yet)](docs/deployment.md#deploying-from-github-actions-not-working-yet), <a id="php--composer-dependencies-twfy"></a>[PHP / Composer dependencies (twfy)](docs/deployment.md#php--composer-dependencies-twfy)
- <a id="updating-images"></a>[Updating images](docs/updating-images.md): when a member's photo is missing
- [Runbooks](docs/runbooks/README.md): how to diagnose and fix deploys, the daily parse, search, alert emails, the database and backups
- [The Hansard pipeline](docs/hansard-pipeline.svg): how the debates get from Parliament's website to ours
- [AGENTS.md](AGENTS.md): working knowledge of the codebase for AI coding agents, and a useful orientation for people too
- [Glossary](GLOSSARY.md)

## Contributing

This repository follows the OpenAustralia Foundation's [contributing guide](https://github.com/openaustralia/.github/blob/main/.github/CONTRIBUTING.md), which covers branches, pull requests, sign-off and how to disclose help from AI tools. Report a bug or suggest a feature in [GitHub issues](https://github.com/openaustralia/openaustralia/issues).

<a href="https://github.com/openaustralia/openaustralia/graphs/contributors"><img src="https://contrib.rocks/image?repo=openaustralia/openaustralia&amp;max=24&amp;columns=12" alt="People who have contributed to OpenAustralia.org.au"></a>

## Support our work

We're powered by donations from people like you. Your donations keep OpenAustralia.org.au running.

<a href="https://donate.oaf.org.au"><img src="https://img.shields.io/badge/Donate-800000?style=for-the-badge" alt="Donate"></a>
<a href="https://github.com/sponsors/openaustralia"><img src="https://img.shields.io/badge/Sponsor_on_GitHub-24292f?style=for-the-badge&amp;logo=githubsponsors" alt="Sponsor on GitHub"></a>

<sub>OpenAustralia Foundation is an online library and a charity registered with [ACNC](https://www.acnc.gov.au/charity/charities/6bf25724-39af-e811-a960-000d3ad24282/profile), endorsed for charity tax concessions. At this time, donations are **not** tax deductible.</sub>

## Credits

We owe a great debt to a UK charity, [mySociety](https://www.mysociety.org), which built [TheyWorkForYou](https://www.theyworkforyou.com/), which this site is based on.

<a id="copyright--license"></a>

## Licence

Copyright OpenAustralia Foundation Limited. Licensed under the Affero GPL. See the [LICENSE](LICENSE) file for more details.
