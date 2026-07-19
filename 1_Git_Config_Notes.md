# Git Configuration Notes

## What is `git config`?

Git uses configuration to store settings such as your name, email,
editor, aliases, and default branch.

## Configuration Levels

  Level    Scope                Location           Priority
  -------- -------------------- ------------------ ----------
  System   Entire machine       `/etc/gitconfig`   Lowest
  Global   Current user         `~/.gitconfig`     Medium
  Local    Current repository   `.git/config`      Highest

**Precedence:** Local \> Global \> System

## Common Commands

``` bash
git config --global user.name "Pratik"
git config --global user.email "me@example.com"
git config --local user.email "work@company.com"
git config --list
git config --list --show-origin
git config --global --edit
git config --global --unset user.email
```

## Local vs Global

Use **global** for your default identity.

Use **local** when a repository needs different settings.

Example:

    ~/work/companyA/service1

``` bash
cd ~/work/companyA/service1
git config --local user.email "pratik@companyA.com"
```

    ~/work/companyB/backend

``` bash
cd ~/work/companyB/backend
git config --local user.email "pratik@companyB.com"
```

Git automatically reads `.git/config` for the current repository before
falling back to your global configuration.

## `--add`

Normally, setting a key replaces its value:

``` bash
git config --global user.name "Pratik"
git config --global user.name "John"
```

Final value: `John`

Using `--add` stores multiple values:

``` bash
git config --global --add safe.directory /repo1
git config --global --add safe.directory /repo2
```

Retrieve all values:

``` bash
git config --get-all safe.directory
```

Avoid using `--add` with `user.name` or `user.email` unless you
intentionally want multiple values.

## Useful Configuration Keys

-   `user.name`
-   `user.email`
-   `core.editor`
-   `init.defaultBranch`
-   `color.ui`
-   `core.autocrlf`
-   `push.default`
-   `alias.*`

## Debugging

``` bash
git config --list --show-origin
```

Shows each configuration value and the file it came from.

## Cheat Sheet

  ----------------------------------------------------------------------------------------
  Command                                              Purpose
  ---------------------------------------------------- -----------------------------------
  `git config --list`                                  List active settings

  `git config --list --show-origin`                    Show settings with source file

  `git config user.name`                               Read a value

  `git config --global user.name "Name"`               Set global value

  `git config --local user.email "work@company.com"`   Set repository-specific value

  `git config --global --unset user.email`             Remove a value

  `git config --get-all <key>`                         Show all values for a key
  ----------------------------------------------------------------------------------------
