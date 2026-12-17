# @webship.co/workspace-hosting

<!-- links:start -->
**Links:** [npm](https://www.npmjs.com/package/@webship.co/workspace-hosting) · [GitHub](https://github.com/webship/workspace-hosting) · [Issues](https://github.com/webship/workspace-hosting/issues) · [Releases](https://github.com/webship/workspace-hosting/releases) · [Webship Workspace](https://webship.co/docs/webship-workspace/1.0.x)
<!-- links:end -->

The hosting family's shared base for [Webship Workspace](https://github.com/webship/workspace)
plugins. A hosting plugin (`@webship.co/workspace-upsun`, `-cpanel`, `-digitalocean`, `-aws`, `-azure`,
`-acquia`, `-godaddy`) is one call plus its provider:

```ts
import { registerHosting } from '@webship.co/workspace-hosting';
export function register(api: PluginApi) { registerHosting(api, provider); }
```

`registerHosting` gives the provider its row menu (linked / unlinked, with the link step), the
live-site chip, the environments modal and the list inside the menu, the get-database-and-files
flow (environment, database / files, switching the code, the safety export, confirmation; run as a
screen session), the branch-and-data command block, every tool verb as a screen session on the
project, the `/<id>-site/<ws>/<project>` jump, and the New-folder section. The `HostingProvider`
says what differs between hosts: how a project is detected as linked, the CLI and its token, how
environments and their URLs are listed, which tool verbs the per-workspace command carries, the
pull flags, the console URL.

The row carries the provider's button and its caption (`linked` / `not linked`); the dropdown's body
is a fragment (`/fragments/p/<provider>/menu/<ws>/<project>`) fetched when the menu opens, so a page
of fifty rows with seven providers carries 350 buttons and not 350 menus. On a dashboard older than
that form (no `row-menu-body` capability) the whole menu is drawn inline, as before.

## Install

```bash
npm install @webship.co/workspace-hosting
```

In a member plugin of the family, as a dependency. A workspace gets it with that plugin: `bash core/scripts/plugins.sh --require <plugin> --with-needs`.

## Languages

The strings this package draws are in `i18n/en.json`, written from the sources by the core's extractor, and translated in `i18n/ar.json`. A plugin that registers through this package gets them on a dashboard that speaks more than English; an older one shows the English text.

After changing a text a person reads, run `WORKSPACE_APP=<core>/core/workspace-app npm run i18n` and add its translation to each catalog: `npm test` fails on a string that is not in the catalogs.

The owner's words: `label:` in a member plugin's settings names its menu button instead of the provider's, one string or one per language (`label: { en: Acme Cloud, ar: … }`), falling back to the provider's name; `ownerLabel()` in `src/i18n.ts`, read on an older dashboard as its English.

## Sponsor

Webship-js, its step packs, Webship Workspace and its plugins are free and open source. If they help your team, please [sponsor Webship](https://webship.co/sponsor). Sponsorship keeps them working with every new release of the platforms they test.
