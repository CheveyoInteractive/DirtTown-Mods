# Dirt Town Mods

Mods for [Dirt Town](https://store.steampowered.com/search/?term=Dirt%20Town), shared from the **Dirt Town Mod Converter** app.
Open **Browse** in the app to install them with one click.

## How it works

- Players upload a mod from the app's **Publish** page. Uploads land in `incoming/` and are **not** shown in the app until the
  repository owner has looked at them and approved them.
- Approved mods are kept in `mods/` and listed in `catalog.json`. The app only trusts a `catalog.json` signed with the owner's
  key (`catalog.sig`), and checks every download against the SHA-256 the catalog lists, so a file changed here is never installed.

## Credit and permission

Every mod lists its maker, and a Farming Simulator conversion always names the original model's makers. Uploaders confirm
that they made the mod, or that its original author said they may share it.

If a mod here is yours and you did not agree to it being shared, [open an issue](../../issues) and it will be taken down.
