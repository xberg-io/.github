# xberg-io/.github

This repository holds the [xberg-io](https://github.com/xberg-io) organization profile
([`profile/README.md`](profile/README.md)), the org-default community health files such as
[`SECURITY.md`](SECURITY.md) and [`.github/FUNDING.yml`](.github/FUNDING.yml), and the
repository's agent governance under `.ai-rulez/`.

## Sponsorship

[`.github/FUNDING.yml`](.github/FUNDING.yml) points at the organization's
[GitHub Sponsors listing](https://github.com/sponsors/xberg-io). This repository is the public
org-level `.github` repository, so GitHub uses its files as the defaults for every repository the
organization owns: the **Sponsor** button appears in each repository that has no `FUNDING.yml` of
its own, and one edit here reaches all of them.

`FUNDING.yml` is one of the files GitHub requires in the `.github` folder (not the repository
root), so the path is `.github/FUNDING.yml` inside this `.github` repository. A repository that
needs a different funding target overrides it with its own `.github/FUNDING.yml`.

Tiers, prices, and the sponsors shown on the docs sites live in one place,
[`@xberg-io/docs-theme`](https://github.com/xberg-io/docs-theme/blob/main/src/data/sponsors.json)
(`src/data/sponsors.json`), which every documentation site renders through its `Sponsors`
component. The flagship placements the tiers promise are in the
[xberg README](https://github.com/xberg-io/xberg#sponsors) and on
[docs.xberg.io](https://docs.xberg.io). Adding a sponsor is a one-line change to that JSON file for
the docs placements; the flagship README section is edited by hand.
