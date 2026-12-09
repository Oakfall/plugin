<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="Oakfall Plugin -- Long-form modules. In Obsidian's own look."/></picture>
</p>

<p align="center">
  <a href="docs/spec.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-vault-spec.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-vault-spec-light.svg"/><img src="./brand/readme/nav-vault-spec.svg" alt="Vault Spec"/></picture></a>&nbsp;
  <a href="docs/architecture.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-architecture.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-architecture-light.svg"/><img src="./brand/readme/nav-architecture.svg" alt="Architecture"/></picture></a>&nbsp;
  <a href="ROADMAP.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-roadmap.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-roadmap-light.svg"/><img src="./brand/readme/nav-roadmap.svg" alt="Roadmap"/></picture></a>&nbsp;
  <a href="docs/PHASES.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-phase-ledger.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-phase-ledger-light.svg"/><img src="./brand/readme/nav-phase-ledger.svg" alt="Phase Ledger"/></picture></a>
</p>

<p align="center">
  <a href="#modules"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-binder-snapshots-corkboard.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-binder-snapshots-corkboard-light.svg"/><img src="./brand/readme/card-binder-snapshots-corkboard.svg" width="48.8%" alt="Binder, Snapshots &amp; Corkboard"/></picture></a>&nbsp;
  <a href="docs/spec.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-vault-spec-compatibility.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-vault-spec-compatibility-light.svg"/><img src="./brand/readme/card-vault-spec-compatibility.svg" width="48.8%" alt="Vault Spec &amp; Compatibility"/></picture></a>
  <br/>
  <a href="docs/architecture.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-architecture-threat-model.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-architecture-threat-model-light.svg"/><img src="./brand/readme/card-architecture-threat-model.svg" width="48.8%" alt="Architecture &amp; Threat Model"/></picture></a>&nbsp;
  <a href="docs/PHASES.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-programs-hosts-phases.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-programs-hosts-phases-light.svg"/><img src="./brand/readme/card-programs-hosts-phases.svg" width="48.8%" alt="Programs, Hosts &amp; Phases"/></picture></a>
</p>

---
<!-- markframe:end -->

# Oakfall

**The Obsidian connector for Oakfall.** The binder and the other writing functions, in Obsidian's own look, on a vault the [Oakfall app](https://oakfall.app/) also opens. One plugin, one settings page, every module switchable, and everything stored as Markdown, frontmatter, and git commits you can read with nothing installed. It does not restyle Obsidian.

> Status: pre-release. The [importer](https://github.com/oakfall/scrivener-to-obsidian) is feature complete for v0.1. The plugin core and six modules (Binder, Snapshots, Inspector, Timeline, Map, and Gall lookup) build and pass their tests; nothing is published yet. Watch the repo or open a discussion if you write long-form in Obsidian and want in early.

## What changes when you install it

<!-- markframe:block:plugin-before-after:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/table-plugin-before-after.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/table-plugin-before-after-light.svg"/><img src="./brand/readme/table-plugin-before-after.svg" width="100%" alt="TABLE 1 — WHAT CHANGES WHEN YOU INSTALL THE OAKFALL CONNECTOR IN OBSIDIAN"/></picture>
</p>
<!-- markframe:block:plugin-before-after:end -->

Uninstall it and every one of those is still there in plain form: the order is in the file names, the metadata is in frontmatter, the snapshots are plain copies in a folder or ordinary git commits, your choice.

Oakfall does not sync. iCloud, Dropbox, Obsidian Sync, Syncthing, or a git remote all keep working, and snapshot history travels with the vault to every device. Details in [Sync and history](docs/sync-and-history.md).

## Where things are going

<!-- markframe:block:plugin-phase-table:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/table-plugin-phase-table.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/table-plugin-phase-table-light.svg"/><img src="./brand/readme/table-plugin-phase-table.svg" width="100%" alt="TABLE 2 — DELIVERY STATE FROM DOCS/PHASES.MD · PRE-RELEASE"/></picture>
</p>
<!-- markframe:block:plugin-phase-table:end -->

[Programs](docs/programs.md) names the product lines and what in each is open or paid. [Hosts](docs/hosts.md) draws the line between Oakfall and the program it runs inside. [The roadmap](ROADMAP.md) tells the story by release. [The ledger](docs/PHASES.md) is the delivery state.

## A writing day

- **Before a risky edit**, run *Take snapshot* and name it. One git commit, one file, no terminal.
- **When the edit goes wrong**, open the Snapshots tab. Only this scene's named snapshots are listed. Compare shows the old version on the left and the live text on the right, changes tinted at word level, with a paragraph / sentence / word toggle. Copy a paragraph back, or restore, which snapshots the current state first.
- **When planning**, flip the panel to corkboard and arrange by label: one thread per character or plot line, the chapter's scenes down the axis in manuscript order. Drag a card up to move the scene earlier in the book, sideways to change its label. Switch the axis to story date and the same threads become a timeline.
- **When researching**, the research pane shows the PDFs, images, and notes attached to the scene. Highlight a PDF in Obsidian's viewer and the highlight links back.
- **When submitting**, run compile, pick a manuscript preset, get a docx. The Markdown is untouched.
- **With an AI**, point Claude Code or any agent at the folder. It sees plain Markdown and real git history and can answer "what changed in chapter four since June."

## How it is built

<!-- markframe:block:plugin-architecture:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/diagram-plugin-architecture.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/diagram-plugin-architecture-light.svg"/><img src="./brand/readme/diagram-plugin-architecture.svg" width="100%" alt="MODULAR PLUGIN ARCHITECTURE -- OPTIONAL MODULES / PLUGIN CORE / VAULT SPEC V1"/></picture>
</p>
<!-- markframe:block:plugin-architecture:end -->

<!-- markframe:block:plugin-rules-callout:start -->
<p align="center">
  <a href="docs/architecture.md">
    <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/callout-plugin-rules-callout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/callout-plugin-rules-callout-light.svg"/><img src="./brand/readme/callout-plugin-rules-callout.svg" width="100%" alt="FOUR DESIGN RULES: Files are the product — zero database, zero telemetry, zero shell strings"/></picture>
  </a>
</p>
<!-- markframe:block:plugin-rules-callout:end -->

Four rules hold the whole thing together:

1. **Files are the product.** No database, no cache of record, no binary format. Removing the plugin loses UI, never data.
2. **The spec is the contract.** A short, versioned, human-readable document. The importer writes it, the plugin reads it, any future tool can do the same. Unknown fields are preserved, never deleted.
3. **Modular by design.** The core never imports a module. Modules share data only through the spec, so switching one off strands nothing.
4. **Secure by design.** No network calls, no telemetry, git invoked as an argument list never a shell string, no private Obsidian APIs.

## Modules

| Module | What it gives you | Reads | Writes |
|---|---|---|---|
| Snapshots | Named checkpoints per document, compare, restore | git history | git commits |
| Inspector | Synopsis, label, status, notes, keywords, bookmarks beside the text | frontmatter | frontmatter |
| Binder | Ordered manuscript tree, drag to reorder, folder notes as chapters | folder tree, `order` | file names or `order` |
| Corkboard | Cards from synopses as a grid, as kanban columns by status, or as label threads in manuscript order (Scrivener's arrange-by-label); the threads axis can switch to story date | `synopsis`, `label`, `status`, `date` | `order`, `label`, `status`, `date` |
| Research | PDFs, images, notes attached to the current document | attachments, annotations | `attachments` |
| Map | Any image as a map, flat or in relief on desktop; a pin on a place shows the scenes set there, the lines that name it, and its pinned images | `type: map`, `image`, `relief`, `pins`, setting notes | `pins` |
| Cast | Characters and settings as notes; appearances computed from links and approved name matches, shown across the manuscript | `type: character`, `aliases`, links | nothing |
| Compile | Manuscript presets to docx, pdf, epub, Markdown | manuscript order, preset | files outside the vault |
| Targets | Session and project goals, writing history | word counts, git history | `targets` on the project note |

## What is open, and what is not

Anything that touches your files is open source under Apache-2.0 and always will be: the spec, the importer, the plugin core and its module API, and every module that reads or writes the vault. The binder is the function we want everyone to have; the other modules in this repo are the same kind of thing, functions, not a restyle. Project templates are an open format you can build and share; see [How the plugin looks, and project templates](docs/theming.md). Looks, the desk, and Gall's outfits live in the Oakfall app and are not part of this plugin.

Three things are paid, and none of them can hold your files:

| Paid | How |
|---|---|
| Gall, the assistant | Monthly subscription with hosted models, or a cheaper licence with your own key or a local model |
| Compile presets | Manuscript formats to docx, pdf, epub. One-time licence |
| Relief maps | The world in three dimensions. One-time licence |

Turn a paid module off and nothing in your vault changes. There is no field that only a paid module can read.

## Gall

Gall is the assistant: it lives in the margin, knows the manuscript through the spec and the history store, and stays out of your prose. Ask it what changed since a snapshot, where a character was last seen, or what depends on a passage you are about to cut. Everything it does lands as an ordinary edit or snapshot you can undo. It is off until you turn it on, and it sends your text nowhere you did not point it. Design notes in [Architecture](docs/architecture.md).

## Repositories

- **[oakfall](https://github.com/oakfall/oakfall)**, this repo: the spec, the design, and the Obsidian plugin. Not the desktop app.
- **The Oakfall app** is a separate, private product (Tauri). It opens the same vault and runs these modules through the host interface. Looks and the desk live there; this plugin does not restyle Obsidian.
- **[scrivener-to-obsidian](https://github.com/oakfall/scrivener-to-obsidian)**: the importer that turns a `.scriv` package into a spec-compliant vault and replays every Scrivener snapshot as git history.

## Read more

- [User stories](docs/user-stories.md): who this is for and a day in their writing life.
- [Architecture](docs/architecture.md): core, modules, compatibility promises, threat model.
- [Vault spec](docs/spec.md): the frontmatter fields, layout, snapshot files, and commit format everything agrees on.
- [Sync and history](docs/sync-and-history.md): how it behaves under iCloud, Dropbox, Obsidian Sync, Syncthing, and git.
- [How the plugin looks, and project templates](docs/theming.md): the plugin follows Obsidian; templates are starter projects.
- Site: https://oakfall.app/ (source in [oakfall-site](https://github.com/oakfall/oakfall-site), with the brand kit)

## License and affiliation

Oakfall is an independent project. It is not affiliated with or endorsed by Literature & Latte, the makers of Scrivener, or by Obsidian; those names are trademarks of their respective owners.

Apache License 2.0 for everything in this repository, copyright 0xSpectra LLC and the Oakfall Authors; see [NOTICE](NOTICE). The names and marks are not part of the licence; see [TRADEMARKS.md](TRADEMARKS.md). Gall, compile presets, and relief maps are paid and live outside it; nothing that guards your data ever will be.
