# aur-packages

AUR packages maintained by me. Layout and automation modeled on [watzon/aur-packages](https://github.com/watzon/aur-packages).

Each package lives in its own `packages/<name>/` directory with a `PKGBUILD` and `.SRCINFO`. Two workflows per package:

- `<name>_check.yml`: runs daily, checks upstream for a new release, bumps `pkgver`, regenerates checksums and `.SRCINFO`, opens a PR.
- `<name>_update.yml`: on push to `main` touching that package's `PKGBUILD`/`.SRCINFO`, publishes the update to the AUR over SSH.

## Packages

| Package | Description |
|---|---|
| [higgsfield-cli-bin](packages/higgsfield-cli-bin) | Prebuilt binary of the [Higgsfield AI CLI](https://github.com/higgsfield-ai/cli) (`higgsfield`, `higgs`, `hf`) |

## Setting up AUR publishing

Required repo secrets for `*_update.yml`:

- `AUR_SSH_PRIVATE_KEY`: private key whose matching public key is added to your AUR account.
- `AUR_USERNAME`, `AUR_EMAIL`: used for the commit pushed to the AUR repo.

The AUR package itself does not exist until you push the first commit manually to `ssh://aur@aur.archlinux.org/<pkgname>.git` — the GitHub Action only updates an existing AUR package, it cannot create one.
