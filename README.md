# higgsfield-cli-bin (AUR)

[![release](https://img.shields.io/github/v/release/higgsfield-ai/cli?style=flat-square)](https://github.com/higgsfield-ai/cli/releases)
[![npm](https://img.shields.io/npm/v/@higgsfield/cli?style=flat-square)](https://www.npmjs.com/package/@higgsfield/cli)
[![license](https://img.shields.io/github/license/higgsfield-ai/cli?style=flat-square)](https://github.com/higgsfield-ai/cli/blob/main/LICENSE)

Unofficial AUR packaging for the [Higgsfield CLI](https://github.com/higgsfield-ai/cli), so Arch/pacman users have something to install it with. I'm not affiliated with Higgsfield — I just wanted it on the AUR.

```bash
yay -S higgsfield-cli-bin
# or
paru -S higgsfield-cli-bin
```

Installs `higgsfield` (aliases `higgs`, `hf`) from upstream's prebuilt GitHub release binaries. Tracks new upstream releases automatically (see [Packaging](#packaging) below).

Everything past this point is the upstream [Higgsfield CLI](https://github.com/higgsfield-ai/cli) README, kept here for reference.

---

# Higgsfield CLI

![Higgsfield CLI demo](assets/higgsfield-cli-demo.png)

Generate images, videos, 3D assets, audio, and finished-video analysis from the terminal using 40+ [Higgsfield AI](https://higgsfield.ai) models — Nano Banana Pro, Nano Banana 2 Lite, Gemini Omni Flash, FLUX.2, Soul V2, Veo 3.1, Kling v3.0, Seedance 2.5, Marketing Studio, Virality Predictor, and more. Train face-faithful Soul characters and produce branded marketing assets without leaving your shell.

## Quickstart

Authenticate:

```bash
higgsfield auth login
```

Generate an image and wait for the result URL:

```bash
higgsfield generate create nano_banana_2 --prompt "a quiet beach at sunrise" --wait
```

## Commands

| Command | Purpose |
|---|---|
| `higgsfield auth` | login / logout / inspect token |
| `higgsfield account` | credits balance, transactions |
| `higgsfield workspace` | list / select / unset billing workspace |
| `higgsfield model` | list models, inspect parameter schema |
| `higgsfield generate` | create / cost / wait / get / list jobs |
| `higgsfield workflow` | list workflows, inspect workflow parameter schema |
| `higgsfield preset` | list server-managed styles/actions and resolve explainer style inputs |
| `higgsfield game` | deploy browser-game ZIPs and explicitly publish marketplace listings |
| `higgsfield voices` | list voices / inspect a voice for text2speech & voice-change |
| `higgsfield upload` | upload an image / video / audio file |
| `higgsfield soul-id` | train and manage Soul characters |
| `higgsfield marketing-studio` | branded ads (avatars, products, ad references, brand kits, ad formats, DTC Ads Engine) |
| `higgsfield product-photoshoot` | brand image generation with mode-specific enhancement |
| `higgsfield website` | create / list categories / edit (via git repo access) / deploy / rename the subdomain / publish / enter the app contest / inspect DB / manage secrets |
| `higgsfield version` | print build info |

Run `higgsfield <command> --help` for flags and examples.

## Flags

Flags work across all commands.

| Flag | Purpose |
|---|---|
| `--wait` | block until the job finishes; print the result URL |
| `--wait-timeout` | max wait duration (default `10m`) |
| `--wait-interval` | poll interval (default `3s`) |
| `--json` | machine-readable JSON output |
| `--no-color` | disable color output |

Example pipeline:

```bash
higgsfield generate list --json | jq -r '.[] | select(.status=="completed") | .result_url'
```

## Troubleshooting

**`Session expired` / `Not authenticated`** — tokens are short-lived. Re-run `higgsfield auth login`.

**`Unknown model "<name>"`** — run `higgsfield model list` for the current catalog.

## Support

For CLI bugs/features: [github.com/higgsfield-ai/cli/issues](https://github.com/higgsfield-ai/cli/issues) (upstream, not this repo).
For AUR packaging issues: open an issue on this repo.

## License

Upstream CLI: [MIT](https://github.com/higgsfield-ai/cli/blob/main/LICENSE). This packaging repo: [MIT](LICENSE).

---

## Packaging

Each package lives in its own `packages/<name>/` directory with a `PKGBUILD` and `.SRCINFO`, with two GitHub Actions workflows:

- `<name>_check.yml`: runs daily, checks upstream for a new release, bumps `pkgver`, regenerates checksums and `.SRCINFO`, opens a PR.
- `<name>_update.yml`: on push to `main` touching that package's `PKGBUILD`/`.SRCINFO`, publishes the update to the AUR over SSH.

Required repo secrets for `*_update.yml`: `AUR_SSH_PRIVATE_KEY`, `AUR_USERNAME`, `AUR_EMAIL`.

Repo layout and automation modeled on [watzon/aur-packages](https://github.com/watzon/aur-packages).
