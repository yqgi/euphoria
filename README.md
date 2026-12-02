# Euphoria

[日本語](README.ja.md)

Euphoria is a lightweight launcher for Minecraft: Java Edition, built with Rust and Tauri. It lets a group of friends share a custom modpack down to each mod's version and the config files, so everyone plays on the same setup.

Euphoria is in early development and has not been released. The source code will be published in this repository once it is ready.

## Planned features

- When the master pushes a change to the modpack, friends can update to the same state by accepting it.
- Friends can propose changes to the master, and the master only has to approve them. There is one master per profile, and the master can give Admin rights on the profile to others.
- If a friend stops sharing, their local copy of the profile stays as it is.
- Mods are added from Modrinth and CurseForge. All Minecraft versions and mod loaders are planned to be supported.
- Profiles from other launchers can be imported.
- Euphoria will run on Windows. macOS support will be added if possible.

## Signing in with a Microsoft account

Microsoft sign-in is used only so that account owners can launch the game with their own account.

- Sign-in uses the standard OAuth 2.0 authorization code flow in the system browser (redirect URI `http://localhost`), followed by Xbox Live, XSTS and Minecraft Services.
- Euphoria checks game ownership through the entitlements endpoint and does not launch the game for accounts that do not own it.
- Tokens are stored in Windows Credential Manager on the user's PC and are never sent to any other server.
- Euphoria never handles passwords.
- Euphoria will not offer offline accounts or any feature that bypasses authentication or ownership checks.

## Mod files

Euphoria does not redistribute CurseForge files. Each player downloads mod files directly from Modrinth and CurseForge. A shared profile contains only a list of IDs that identify which file of which project to use, plus config files. It never contains the mod files themselves.

## Data sent to the sharing server

This section describes how Euphoria is designed to behave once it is released. The sharing server is planned to run on Cloudflare Workers, and Euphoria uses it only when a profile is shared.

- The name and UUID of the Minecraft account. The sharing server checks the player's identity with Mojang's session server.
- The list of mods in a shared profile (which version of which mod) and the history of its changes.
- The config files that are shared.
- Jar files of mods that are not on Modrinth or CurseForge, only when the master or an Admin uploads them. The sharing server deletes the jars of a profile that has not been used for 180 days.
- Crash logs, only when the user chooses to send them. Euphoria masks tokens and similar values before sending, and the sharing server deletes logs after 30 days.
- The sharing server deletes a profile 30 days after it stops being shared.

## Disclaimer

Euphoria is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.

## Contact

Please use [GitHub Issues](https://github.com/yqgi/euphoria/issues) for questions and bug reports.

## License

Euphoria is licensed under the [Mozilla Public License 2.0](LICENSE).
