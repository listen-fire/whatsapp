# listen-fire module for WhatsApp

You connect a listen-fire program to WhatsApp through this module. This repository is where the module lives: its code is in `modules/whatsapp`.

Once the modules list has an entry for WhatsApp, you add it to a listen-fire project by name.

```
listen-fire add @lf/whatsapp
```

Until the list has its entry, you add it by its address:

```
listen-fire add ghcr.io/listen-fire/whatsapp@0.15.0
```

`add` finds the module in [the modules list](https://github.com/listen-fire/modules), which records where each module is published and the checksum of every release. You add a release the list does not record yet by its address, as above.

The module may send requests to `graph.facebook.com`. This is `lf.reaches` in `modules/whatsapp/package.json`.

The module is published as a WebAssembly file to GitHub's container registry, at `ghcr.io/listen-fire/whatsapp`. This is `publishTo` in `modules/whatsapp/package.json`. To see what a publish would do before anything is published, build the module with `corepack pnpm build:component` in its folder, then run this from the root folder:

```
listen-fire modules publish modules/whatsapp --dry-run --to ghcr.io/listen-fire/whatsapp
```

The dry run prints the module's name and version, the adapter protocol it needs, the hosts it may send requests to, and the size and checksum of its file. It publishes nothing.

The module is also an npm package, for software that loads modules in Node, such as listen-fire's hosted platform. The npm package is `@listen-fire/whatsapp`.

A release becomes addable by name when its line is in the modules list. [CONTRIBUTING.md](CONTRIBUTING.md) says how, and how to fix the module.
