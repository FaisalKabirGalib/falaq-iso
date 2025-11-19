# Falaq ISO

The Falaq ISO streamlines the installation of Falaq. It includes the Falaq Configurator as a front-end to archinstall and automatically launches the Falaq Installer after base arch has been setup.

## Downloading the latest ISO

See the ISO link on [falaq.org](https://falaq.org).

## Creating the ISO

Run `./bin/falaq-iso-make` and the output goes into `./release`. You can build from your local $FALAQ_PATH for testing by using `--local-source` or from a checkout of the dev branch (instead of master) by using `--dev`.

### Environment Variables

You can customize the repositories used during the build process by passing in variables:

- `FALAQ_INSTALLER_REPO` - GitHub repository for the installer (default: `faisalkabir/falaq`)
- `FALAQ_INSTALLER_REF` - Git ref (branch/tag) for the installer (default: `master`)

Example usage:
```bash
FALAQ_INSTALLER_REPO="myuser/falaq-fork" FALAQ_INSTALLER_REF="some-feature" ./bin/falaq-iso-make
```

## Testing the ISO

Run `./bin/falaq-iso-boot [release/falaq.iso]`.

## Signing the ISO

Run `./bin/falaq-iso-sign [gpg-user] [release/falaq.iso]`.

## Uploading the ISO

Run `./bin/falaq-iso-upload [release/falaq.iso]`. This requires you've configured rclone (use `rclone config`).

## Full release of the ISO

Run `./bin/falaq-iso-release` to create, test, sign, and upload the ISO in one flow.
