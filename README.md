# Rustbot

Requires cargo-shuttle 0.51.0
Later versions may be incompatible with the runtime.

## Inviting the bot

Some permissions are required:
- Send Messages: base command functionality
- Manage Roles: for `?rustify` command
- Manage Messages: for `?cleanup` command
- Add Reactions: for `?rustify` command feedback
Furthermore, the `applications.commands` OAuth2 scope is required for slash commands.


Adjust the `client_id` in the URL for your own hosted instances of the bot.

## Hosting the bot

The bot requires `Server Members Intent` enabled in the `Applications > $YOUR_BOTS_NAME > Bot`
settings of Discord's [developer portal](https://discord.com/developers/applications).

The bot uses shuttle.rs to run, so you'll have to run the bot using `cargo shuttle run --release`.

The `Secrets.dev.toml.template` contains an example of the necessary `Secrets.dev.toml` file for local development.

## Credits

This codebase has its roots in [rust-lang/discord-mods-bot](https://github.com/rust-lang/discord-mods-bot/), the Discord bot running on the official Rust server.
