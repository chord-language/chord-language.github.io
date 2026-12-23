---
title: Using Packages
description: Set up a Chord project and install third-party packages with tabs.
sidebar:
  order: 1
---

Chord includes `tabs` (Tablature), a package manager for installing third-party modules into your Chord projects. Unlike `pip` from Python, `tabs` uses a per-project `.tabs/` folder, meaning no `.venv` or equivalent is needed. In `v0.1`, `tabs` installs from Git-based repositories without needing a central registry.

:::tip[Tip]
Add `.tabs/` to your `.gitignore`! This prevents third-party dependency code from being committed to your repo and keeps copyleft dependencies separate. Keep `tabs.json` and `tabs.lock` in your repo for easy restoring and updating of packages.

```plaintext
// .gitignore
.tabs/
```
:::

The metaphor for `tabs` is tablature, a form of sheet music used to share songs. Like real tablature, `tabs` allows users to share their Chord code, similarly to a musician sharing a song with other people.

For this guide, "library", "dependency", "module", and "package" all mean the same thing.

## Starting a Project

There are two ways to start your own Chord project:
1. Use the `chord-language/chord-template` GitHub Template
2. Initialize an existing folder offline with `tabs init`

To use the template, go to the [GitHub Repo](https://github.com/chord-language/chord-template) and click the `Use this template` button, then fill out the new repository information on GitHub, clone it, and you're good to go!

To initialize an existing folder, you can run the following commands locally. Make sure `chord`, `tabs`, and `git` are installed and on your `PATH`!

```bash
mkdir my-game
cd my-game
tabs init
```

`tabs init` creates a `tabs.json` file. Make sure to add `.tabs/` to `.gitignore` once you install any dependencies.

## Installing a Package

:::caution[Third Party Modules]
Installing third-party modules can be **risky**, as they are not maintained or vetted by the Chord maintainers. The module in this guide is created by `Priestytheplushie`, a Chord maintainer, but all other modules you install are not vetted or verified. **Read the source code** before running `tabs add`.
:::

Now you can install a package into your Chord project to use in your own work. We will use the `terminal-utils` package by `Priestytheplushie`, which provides terminal utilities and an ANSI style builder.

To install a package, you'll use the `tabs add` command. The `tabs install` command is for restoring packages from `tabs.lock`, not for adding new packages!

`tabs` uses `git`, and as such, it supports tags (similar to releases for a package). In this guide, we'll install `v0.1.0` of the `terminal-utils` package.

:::tip[Tip]
If you want the **latest commit** on a package's default branch instead of pinning a specific version, you can leave off `@v0.1.0`:

```bash
tabs add Priestytheplushie/terminal-utils
```
:::

Run the following command to install the `terminal-utils` package on tag `v0.1.0`:

```bash
tabs add Priestytheplushie/terminal-utils@v0.1.0
```

`tabs` automatically sanitizes GitHub repository names, converting hyphens to underscores to ensure the name is a valid Chord identifier, such as `terminal_utils`. `tabs` also **pins** the exact commit SHA inside `tabs.lock`.

If two packages share a repo name (collision), pass the `--as` flag, which behaves similarly to aliasing with `as`:

```bash
tabs add someone/utils --as my_utils
```

Your `tabs` package is now installed! You can now import `terminal_utils` from anywhere in this specific Chord project.

Unlike Python, packages are installed per-project into `.tabs/` rather than globally.

## Importing Installed Packages

Now that your package is installed, you can `import` it into your Chord project. You have two ways to import Chord packages (see [Visibility and Modules](/tour/visibility/)):

### Classic Imports
This behaves similarly to the `stdlib`. When you write `import "terminal_utils";`, you import the module under the `terminal_utils` namespace, and you can then use the `terminal_utils.` prefix to call functions, methods, `note`s, and `chord`s from the module.

### Named (`from`) Imports
For more fine-grained control, you can use named imports. This lets you pull specific symbols from the package and use them directly without needing a prefix, keeping your code concise.

Below is an example of using named imports:

```chord title="main.chr"
import { red, green, bold, bar } from "terminal_utils";

func main() {
	println(red("Crit " + bold("50") + " dmg!"));
	println("HP:", green(bar(7, 10, 12, "#", "-")));
}
```

## Restoring, Updating & Removing

`tabs` helps you keep your packages consistent and up to date. Use `tabs install` to install the exact versions from `tabs.lock`, which binds a specific commit SHA hash to each package. This is useful when you clone a project and need to restore the exact dependency versions it uses.

The `tabs update` command pulls the latest commits for **unpinned packages**. Any package you installed using a `@tag` is pinned and will not be affected by `update`. You'll need to run `tabs add` again with a new tag (or no tag) if you want to change a pinned version.

The `tabs remove <name>` command deletes the package from all **3** places:
- `.tabs/` folder
- `tabs.json`
- `tabs.lock`

This means it will no longer be available inside your project.

The `tabs list` command lists installed packages, their refs, and their short commit hashes.

Try managing your project's packages using these commands:

```bash
tabs install
tabs update
tabs list
tabs remove terminal_utils
```

And that's the basics of using the `tabs` package manager! Note that `tabs` is still in active development, so there may be changes and improvements in the future. Now you can build a project using `terminal-utils`. Check out the package's [README.md](https://github.com/Priestytheplushie/terminal-utils) for details on its API.