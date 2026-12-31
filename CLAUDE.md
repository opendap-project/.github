# .github

The OpenDAP organization's GitHub profile (`profile/README.md`, with its concept art) and the contributor guide (`CONTRIBUTING.md`), which GitHub shows for every OpenDAP repository that has none of its own.

<!-- >>> odw sync: managed block from the workspace templates; edit them, not this block -->
Part of [OpenDAP](https://github.com/opendap-project). This repository is Open Source.

Contributor rules (English, confirmed information only, REUSE licensing, the `docs/` layout and its skills): the [contributor guide](https://github.com/opendap-project/.github/blob/main/CONTRIBUTING.md).
<!-- <<< odw sync -->

## Working here

- Nothing here is edited by hand: `odw sync --apply` in the workspace renders `profile/README.md` from the workspace's `templates/github/` (prose and repository rows), `manifest.toml` and `templates/licensing.toml`, and copies `CONTRIBUTING.md` and `profile/concept.png` from the workspace's own. Change the workspace source, then apply. The pre-commit hook `generated-current` (`odw sync --check --repo public/.github`) fails on any difference.
