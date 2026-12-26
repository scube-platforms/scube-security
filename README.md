# SCube Security

SCube Security's edge video platform, based on [Frigate](https://github.com/blakeblackshear/frigate) v0.18.4.

This project is not affiliated with or endorsed by Frigate, Inc. Frigate is a trademark of Frigate, Inc. See [TRADEMARK.md](TRADEMARK.md).

The code is available under the MIT License. See [LICENSE](LICENSE).

## Branches

| Branch | Purpose |
|---|---|
| `main` | Our product. Changes come in through pull requests only. |
| `upstream-stable` | Exact copy of a stable Frigate tag. Never edit it. |
| `feature/<JIRA-KEY>-<name>` | Our work. Open a pull request into `main`. |

Don't name a branch `dev` or `master`. Pushing to those names triggers `ci.yml`, which builds and publishes images.

## Pull requests

**Always target `scube-platforms/scube-security`.** This repo is a fork, so GitHub suggests Frigate's repo as the target by default. Check the base repository before you create a pull request.

If you use the GitHub CLI, run this once per clone:

```bash
gh repo set-default scube-platforms/scube-security
```

## Changes to Frigate code

We keep Frigate as close to the original as possible so that upgrades stay simple. Every change to Frigate's own code must be listed in [PATCHES.md](PATCHES.md).

## Upgrading Frigate

1. Move `upstream-stable` to the new stable Frigate tag.
2. Create a branch from `main` and merge `upstream-stable` into it.
3. Resolve conflicts, and check that every entry in `PATCHES.md` still applies.
4. Build and test.
5. Open a pull request into `main`.

Example for steps 1 and 2, assuming Frigate's repo is set up as the `upstream` remote:

```bash
git fetch upstream --tags
git switch upstream-stable
git merge --ff-only <new-tag>
git switch -c feature/<JIRA-KEY>-upgrade-frigate main
git merge upstream-stable
```

## Edge configuration

Turn off the version check so that sites don't contact GitHub:

```yaml
telemetry:
  version_check: false
```

## Coding conventions (from upstream)

- **Python:** target Python 3.11, use type hints, and format and lint with Ruff.
- **Logging:** use a module-level logger with lazy formatting, such as `logger.debug("Value %s", value)`. Never log passwords, keys or tokens.
- **Errors:** catch specific exceptions, keep `try` blocks small, and don't return exception text in API responses.
- **Async code:** don't make blocking calls. Use `asyncio.sleep()` instead of `time.sleep()`.
- **UI text:** never hardcode it in components. Use `t()` and add the English text under `web/public/locales/en`.
- **Generated files:** don't edit `docs/static/frigate-api.yaml` or `web/public/locales/en/config/*.json` by hand. Run `generate_api_auth_spec.py` or `generate_config_translations.py` instead.
- **WebSocket messages:** classify new outbound topics in `frigate/comms/ws.py`, or they are dropped for every client.
- **Tests:** add a test for each bug fix. Backend tests are in `frigate/test/` and run with `python3 -u -m unittest`.
