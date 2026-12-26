# driftwright

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/wave-dark.svg?v=2">
  <source media="(prefers-color-scheme: light)" srcset="assets/wave-light.svg?v=2">
  <img src="assets/wave-light.svg?v=2" alt="A calm current and a lodestar" width="1280">
</picture>

Charting a course by small diffs across **Python, Rust, Go, Java, TypeScript, Ruby, and C**.

### Projects

- [**canibuild**](https://github.com/driftwright/canibuild) — Pre-install CLI, GitHub Action, and pre-commit hook that inspects `uv.lock`, `poetry.lock`, `pylock.toml`, and `requirements.txt` to catch sdists that will fail to build from source before you install.
- [**rlsparity**](https://github.com/driftwright/rlsparity) — Pytest plugin for Django + PostgreSQL that finds views leaking rows or writes if PostgreSQL Row-Level Security were turned off.
- [**reqexpand**](https://github.com/driftwright/reqexpand) — Library, CLI, and Hatch metadata hook that expands local extras and PEP 735 dependency groups without dropping PEP 508 environment markers.

### Selected Upstream Contributions

- **Python:** [django/django](https://github.com/django/django/pull/22417) · [pylint-dev/pylint](https://github.com/pylint-dev/pylint/pull/11945) · [pypa/pipx](https://github.com/pypa/pipx/pull/2725) · [tox-dev/tox](https://github.com/tox-dev/tox/pull/4585) · [jsonpickle/jsonpickle](https://github.com/jsonpickle/jsonpickle/pull/656) · [optiland/optiland](https://github.com/optiland/optiland/pulls?q=is%3Apr+author%3Adriftwright+is%3Amerged) *(4 merged)*
- **Rust:** [tokio-rs/tokio](https://github.com/tokio-rs/tokio/pull/8880) *(LTS backport)* · [web-infra-dev/rspack](https://github.com/web-infra-dev/rspack/pull/17136) · [asterinas/asterinas](https://github.com/asterinas/asterinas/pulls?q=is%3Apr+author%3Adriftwright+is%3Amerged) *(3 merged)*
- **Go:** [go-git/go-git](https://github.com/go-git/go-git/pull/2699) · [go-git/gcfg](https://github.com/go-git/gcfg/pull/26) · [editorconfig/editorconfig-core-go](https://github.com/editorconfig/editorconfig-core-go/pull/253) · [kcl-lang/kcl-go](https://github.com/kcl-lang/kcl-go/pull/644)
- **Java:** [higher-kinded-j/higher-kinded-j](https://github.com/higher-kinded-j/higher-kinded-j/pulls?q=is%3Apr+author%3Adriftwright+is%3Amerged) *(6 merged)* · [ical4j/ical4j](https://github.com/ical4j/ical4j/pulls?q=is%3Apr+author%3Adriftwright+is%3Amerged) *(2 merged)* · [osservatorionessuno/libmvt](https://github.com/osservatorionessuno/libmvt/pulls?q=is%3Apr+author%3Adriftwright+is%3Amerged) *(2 merged)*
- **TypeScript, Ruby & C:** [floydspace/serverless-esbuild](https://github.com/floydspace/serverless-esbuild/pull/625) · [editorconfig/editorconfig-core-js](https://github.com/editorconfig/editorconfig-core-js/pull/187) · [ashphy/jsonpath-js](https://github.com/ashphy/jsonpath-js/pull/88) · [ice-cube-ruby/ice_cube](https://github.com/ice-cube-ruby/ice_cube/pull/589) · [libical/libical](https://github.com/libical/libical/pull/1542)

Patches stay small. Tests come first. CI stays green.
