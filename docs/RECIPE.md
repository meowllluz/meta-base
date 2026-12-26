# Writing recipes

A recipe is a TOML file `recipes/<name>.toml`; `<name>` equals `pkg.name`.
meta runs four stages and then moves files into the system:

```
deps  →  pre  →  clone  →  build  →  post  →  meta moves $DESTDIR → /
```

## Rules

1. **Write only into `$DESTDIR`, never directly into `/`.** Everything under
   `$DESTDIR` is walked, hashed and installed by meta. Files written elsewhere
   (except `$USER_HOME`, see dots) are invisible to the database and stay
   behind after removal.
2. **`$DESTDIR/etc/*` is protected.** If the file already exists and differs,
   meta places yours as `<file>.meow-new` instead of overwriting (same as meow).
   `meow etc-update` merges them; `/etc/os-release` and `/etc/fastfetch/` are
   never overwritten.
3. **Fetch sources with `[clone]`, not with commands in `pre`.** `repo` + `ref`
   (tag, branch or commit) are recorded; `ref` empty means the default branch.
4. **No service start in `post`.** To enable a runit service, drop the symlink
   into staging: `ln -s /etc/sv/foo "$DESTDIR/var/service/foo"` — runsvdir picks
   it up after install.
5. **Dependencies belong in `[deps]`.** `build` is installed before `pre`,
   `run` is installed and recorded in `run_depends`. Both try a meta recipe
   first, then `meow install --dep` (Void repos). Packages installed that way are
   marked as auto-dependencies and can be cleaned with `meta remove --autoremove`
   or `meow remove --orphans`.

## Environment

| Var | What |
|---|---|
| `$DESTDIR` | staging root, always exists |
| `$SRCDIR`, `$BUILDDIR` | cloned sources (cwd for `build`/`post`) |
| `$META_TMP` | temp dir of the whole build (cwd for `pre`) |
| `$PKG`, `$VER` | recipe name and version |
| `$USER_HOME` | home of the user who ran `doas meta …` (not `/root`) |

Stages run with `sh -ec`: a failing command stops the stage and the build.
Each stage is a list of separate commands:

```toml
[build]
commands = [
  "meson setup build --prefix=/usr",
  "meson compile -C build",
]
```

## Example: a package

```toml
[pkg]
version = "1.4.0"
description = "sl — the steam locomotive"
license = "MIT"
homepage = "https://github.com/mtoyoda/sl"
type = "pkg"

[deps]
build = ["gcc", "ncurses-devel"]

[clone]
repo = "https://github.com/mtoyoda/sl"
ref = "v1.4.0"

[build]
commands = ["make CPPFLAGS=-I/usr/include/ncurses"]

[post]
commands = ['install -Dm755 sl "$DESTDIR/usr/bin/sl"']
```

## Example: dots (configs and wallpapers)

`type = "dots"` is only a label: nothing is special except that dots usually
ship config files. Files go to staging, links into the user's home are made in
`post` with `$USER_HOME`:

```toml
[pkg]
version = "0.1.0"
description = "meow dotfiles"
type = "dots"

[clone]
repo = "https://github.com/meowllluz/meow-dots"
ref = "main"

[post]
commands = [
  'install -Dm644 zsh/zshrc "$DESTDIR/etc/meow/dots/zsh/zshrc"',
  'mkdir -p "$USER_HOME/.config/zsh" && ln -sfn /etc/meow/dots/zsh/zshrc "$USER_HOME/.config/zsh/.zshrc"',
]
```

Note: `meta remove` delegates to `meow remove`, which deletes files recorded in
the package database (i.e. what was in `$DESTDIR`). Symlinks created directly
in `$USER_HOME` are not tracked — remove them by hand.

## Versions

`version` is the version of what the recipe produces (not the git tag).
Formats: `1.2.3`, `1.2.3_1` (revision after `_`). `meta upgrade` compares it
with `/var/db/meta/installed.json` and rebuilds if newer.

## Testing a recipe

```sh
meta --root /tmp/test-root install -y <name>   # alt-root, host untouched
meta --root /tmp/test-root list
meta install --keep <name>                     # keep /tmp/meta-<name>-* for a look
```

Check the file list after a build: `cat /tmp/test-root/var/db/meow/<name>.json`.

## Before sending a PR

- `meta show <name>` parses (meta validates unknown fields and name = file name)
- installs in a `--root` test root
- no writes outside `$DESTDIR` (except `$USER_HOME` links for dots)
- description is one line, license and homepage are filled
