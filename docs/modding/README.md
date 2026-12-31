# Making mods for Heavenly Kitchen Deluxe

> The mod system is in development. The format below is the design; the compiler and in-game Mod List are not released yet.

## Getting on the Marketplace

The in-game Marketplace will list mods from this repository's [`mods.json`](../../mods.json).
To request a listing, [open a Register a mod issue](https://github.com/LibLabGame/heavenly-kitchen-deluxe/issues/new?template=register-mod.yml).
Submit the issue only; do not open a pull request or modify `mods.json` yourself.

Before submitting:

- Host your mod in a public GitHub repository and attach the compiled `.hkmod` file to a GitHub Release.
  Raise the version in `mod.yml` for each new release and keep old releases available.
- Use the group `io.github.<repository owner>` and the mod ID from your `mod.yml`.
- Provide the Marketplace name, a short English summary (up to 60 characters), content tags,
  and the release asset filename or pattern in the registration form.
- Confirm that you own or have permission to share the content, that it is suitable for everyone,
  and that it contains no LibLab proprietary art, models, or audio.

Maintainers check that the release contains a loadable mod, that its identity matches its repository,
and that its content follows the rules. If the submission is accepted, maintainers add it to the
Marketplace list. Listing is not verification; verification is a separate, release-by-release staff action.
