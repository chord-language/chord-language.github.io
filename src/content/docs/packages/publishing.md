---
title: Publishing a Package
description: Structure, re-export, version, and publish a Chord package for tabs.
sidebar:
  order: 2
---

Want to make your own Chord library? Any public GitHub repository containing Chord code and a `tabs.json` file can be installed via the `tabs` CLI. In this guide, we will look at how to structure your module so it can be used cleanly as a `tabs` dependency, using `Priestytheplushie/terminal-utils` as our reference layout.

Most structural advice in this guide represents best practices and community conventions rather than strict compiler rules. Following these conventions keeps projects tidy and ensures your package installs without surprises.

## Package Structure

Below is the file structure from the `terminal-utils` package. We recommend creating a `lib.chr` as the single public entry point for your package, while keeping internal helpers organized inside subfolders. Make sure `tabs.json` sits in the **root directory** of your repository so `tabs` can recognize it:

```text
terminal-utils/
├── tabs.json
├── lib.chr
├── consts/
│   ├── colors.chr
│   └── styles.chr
├── ui/
│   ├── screen.chr
│   └── widgets.chr
└── main.chr
```

*(You can also include an optional `main.chr` at the root as an interactive demo for people who clone your repo directly).*

## Setting the Entry Point (`tabs.json`)

Next, configure the package name and entry point in `tabs.json`. When a user imports your module (for example `import "terminal_utils";`), Chord resolves the entry file in this order:

1. The `"entry"` field specified inside `tabs.json` (recommended)
2. `lib.chr`
3. `<package_name>.chr`

Setting it explicitly in `tabs.json` is best practice:

```json title="tabs.json"
{
  "name": "terminal_utils",
  "entry": "lib.chr"
}
```

## Re-Exporting with `audible import`

In Chord, a normal `import` inside a file like `lib.chr` keeps those imported symbols `muted` (private to `lib.chr`). This prevents internal helper functions from cluttering your package's public API.

To make an imported symbol public to anyone who uses your package, prefix the import with `audible`. This is called **re-exporting**:

```chord title="lib.chr"
audible import { red, green, bold } from "./consts/colors.chr";
audible import { Style } from "./consts/styles.chr";
audible import { clear, menu, bar } from "./ui/widgets.chr";
```

Now, anyone who installs your package can use those symbols directly:

```chord
import { red, Style } from "terminal_utils";
```

If your package itself depends on other packages listed in its `tabs.json`, `tabs` will automatically install them when a user runs `tabs add`, ensuring all transitive dependencies are resolved.

## Versioning & Release Integrity

When you publish a package, other developers rely on your code. Ensuring that developers get reproducible, untampered code is essential for keeping projects stable and secure.

### Semantic Versioning

We recommend tagging your releases using Git tags and [Semantic Versioning](https://semver.org/) (`vX.Y.Z`). This allows users to pin their dependencies to a stable version:

- **PATCH** (`v0.1.1` -> `v0.1.2`): Backward-compatible bug fixes and small tweaks.
- **MINOR** (`v0.1.0` -> `v0.2.0`): Backward-compatible new features.
- **MAJOR** (`v1.0.0` -> `v2.0.0`): Breaking changes that require users to update their code. (During early `v0.x.x` development, minor bumps often contain breaking changes).

To publish a version tag:

```bash
git tag v0.1.0
git push origin v0.1.0
```

:::caution[Tag Immutability]
Once a tag is pushed, **never** delete it or move it to a different commit. Moving a tag breaks projects that depend on that version and causes `tabs.lock` checksum mismatches. Always push a new patch release if you need to fix a bug.
:::

### Immutable Releases on GitHub

To protect downstream projects against accidental tag moves or malicious modifications, GitHub supports **Immutable Releases**. This permanently locks a release's tags, assets, and source snapshots once published.

To enable this on GitHub:
1. Go to your repository's **Settings -> General**.
2. Scroll down to the **Releases** section.
3. Check **Enable release immutability**.

Note that this only protects **new** releases published after enabling the setting, and doesn't apply to bare `git tags`, only published releases on GitHub.com. 

### Publishing Checklist

Before sharing your package:

1. **Include a `README.md`:** Show how to install the package using `tabs add <user/repo>@<tag>` and provide a short, copy-pasteable code snippet.
2. **Add a standard license:** Include an OSI-approved `LICENSE` file. For Chord packages, **MIT** or **Apache-2.0** is strongly recommended so other developers can use your library without friction.
3. **Verify locally:** In a fresh directory, test installing your package with `tabs add` to make sure the entry file, re-exports, and dependencies work as expected.

Congratulations! You are now ready to publish your Chord package for the community to use.