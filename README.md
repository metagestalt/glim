# Glim

Welcome! Glim is a collection of coding skills for people who care about
software quality and enjoy sharing what works. Think of it as a shared
workbench: practical guidance gathered from real projects, refined through
use, and kept here for likeminded folks to adopt, adapt, and contribute back.

Whether you are reviewing a change, planning a feature, or tidying up a
codebase, these skills aim to make good habits easy to follow.

## Skills

The catalog is published in [`skills/index.json`](skills/index.json).

- [`general`](skills/general/SKILL.md) — guidelines for any software project:
  code quality, context gathering, human communication, programming, testing,
  documentation, and instruction maintenance.

## Install

How to install the skill into your project, so all project members can benefit
from the same conventions.

After following one of the installation methods below, reference the skill from
your `AGENTS.md` so agents reliably load it, since not every agent harness
follows Markdown links:

```markdown
## General

Read and follow the vendored [`general` agent skill](.agents/skills/general/SKILL.md)
before working in this repository. It is synced from
[`metagestalt/glim`](https://github.com/metagestalt/glim/blob/main/skills/general/SKILL.md).
```

### Use instructions

Use this prompt command with your agent harness to let it install the file for
you:

```text
Pull the `general` agent skill from GitHub `metagestalt/glim` into
`.agents/skills/general/SKILL.md` and link back to the original
source like "<!-- Vendored from ... Keep in sync with upstream. -->".
```

### Use commands

To vendor the skill into your repository manually, run:

```sh
mkdir -p .agents/skills/general
curl -fsSL https://raw.githubusercontent.com/metagestalt/glim/main/skills/general/SKILL.md \
  -o .agents/skills/general/SKILL.md
```

Then add this note right after the YAML front matter in the vendored
`SKILL.md`:

```markdown
<!-- Vendored from https://github.com/metagestalt/glim/blob/main/skills/general/SKILL.md. Keep in sync with upstream. -->
```

Then reference it from your `AGENTS.md` as described above.

### Use the HTTP catalog

Alternatively, load the skill directly from the published HTTP catalog instead
of installing a copy. Add the catalog base URL to the `skills` array in your
`opencode.json` or `opencode.jsonc`:

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["https://raw.githubusercontent.com/metagestalt/glim/main/skills/"]
}
```

When using the HTTP catalog, OpenCode discovers the skill automatically, so no
`AGENTS.md` reference is needed.

## Used by

Projects that use the `general` skill and contributed to it:

- [beaker-backends/mongodb-gridfs-beaker](https://github.com/beaker-backends/mongodb-gridfs-beaker)
- [daq-tools/kotori](https://github.com/daq-tools/kotori)
- [ip-tools/patzilla](https://github.com/ip-tools/patzilla)
- [ip-tools/python-epo-ops-client](https://github.com/ip-tools/python-epo-ops-client)
- [panodata/omniload](https://github.com/panodata/omniload)

The same list is tracked machine-readably in
[`.meta/general/users.yaml`](.meta/general/users.yaml) to simplify later
re-syncs. If your project uses a skill from this repository, add it to the
list and send a patch—we would love to know.

## Contributing

Contributions are welcome! Open an issue or pull request to suggest a new
skill, improve existing guidance, or report a downstream project. Keep
changes focused and explain the problem you are solving.

## License

[MIT](LICENSE)
