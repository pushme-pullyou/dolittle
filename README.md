# Dolittle 🩺

**The core of the [Pushme-Pullyou](https://pushme-pullyou.github.io/) family:** its shared rules and plans now, and its shared code later.

The family is a set of tools for exploring GitHub, each one a single HTML file and each named after an animal in Hugh Lofting's Doctor Dolittle books. Dolittle is the Doctor: the one who isn't an animal, and whose house they all live in.

## The family

| Repo | What it is |
| --- | --- |
| [tootoo](https://github.com/pushme-pullyou/tootoo) | **TooToo** shows one repo as a browsable site |
| [gubgub](https://github.com/pushme-pullyou/gubgub) | **GubGub** shows one user or organization, with every repo and file a click away |
| DabDab | Planned: will explore many accounts |
| **dolittle** (this repo) | The core: rules, plans and, later, shared code |
| [pushme-pullyou.github.io](https://github.com/pushme-pullyou/pushme-pullyou.github.io) | The family's front door, with the story of every animal |

Each tool keeps its own source, tests and releases in its own repo.

## Shared rules

* **One HTML file** per tool. It works from GitHub Pages and from a double-click
* **Vanilla HTML, CSS and JavaScript.** No frameworks, no installs, no server
* **Code a beginner can read**
* **Settings live in a block** near the top of the file, and an update carries them over unchanged
* **Numbered releases,** such as r9, that never change once they are published
* **Sites pull, nothing pushes.** Each copy says when a newer release is out, and its owner decides when to take it

## What comes next

GubGub uses copies of 16 of TooToo's files, and its tests say when the copies differ. The plan is to move the files that both tools share to Dolittle, so that there is one copy to look after. See the [agenda](0-dolittle-agenda.md) and the [journal](0-dolittle-journal.md).

## Changelog

### 2026-12-16

* Removed the first TooToo workshop: its source, tests, tools and the retired `promote` / `sync` / `publish` steps. TooToo has had its own repo since 2026-11-23. The old files are in this repo's history, up to commit `e89d79f`
* Rewrote this README and the notes for AI agents

### 2026-10-31

* Workshop named **Dolittle** (repo `dolittle`), after the Doctor; the release pipeline
  is cast as **Pushme-Pullyou**, the two-headed animal that talks to and hears from
  GitHub. The `0-tootoo-*` agenda/journal/reference files became `0-dolittle-*`.
* Workshop born: `tootoo-dev/` moved out of the combined TooToo repo into this
  standalone repo, per the plan in the org README. Paths updated (production now
  written to the sibling `pushme-pullyou-tootoo` repo); the combined repo is archived
  as `tootoo-2026-10` with the full earlier history, prompts and snapshots.
