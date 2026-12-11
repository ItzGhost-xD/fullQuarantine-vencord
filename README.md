# FullQuarantine

A Vencord user plugin that hides every message from users you choose, on your client only. Nothing changes for anyone else.

Right-click a user's name or avatar and pick **Quarantine user**. Pick **Remove from quarantine** to undo it. The list is stored locally.

## Install

You need a Vencord source checkout (see the [Vencord docs](https://docs.vencord.dev/installing/custom-plugins/)).

1. Quit Discord.
2. Copy `index.tsx` into `Vencord/src/userplugins/fullQuarantine/index.tsx`.
3. In the Vencord folder run `pnpm build`, then `pnpm inject` and pick your Discord install.
4. Reopen Discord and enable **FullQuarantine** under Settings → Vencord → Plugins.

The browser extension version of Vencord can't load custom plugins.

## License

GPL-3.0-or-later, same as Vencord.
