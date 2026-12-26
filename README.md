# meta-base

Recipe repository for [meta](https://github.com/meowllluz/meta) — the recipe layer of
Meow Linux. Base recipes: things Void does not ship.

```
recipes/<name>.toml      one recipe per package
<name> must match pkg.name
```

Point meta at it in `/etc/meow/pm.conf` (comes preconfigured on Meow Linux):

```
META_REPOS=https://github.com/meowllluz/meta-base
```

then:

```
meta sync
meta search <query>
meta show <name>
meta install <name>
```

## Adding a recipe

Read [docs/RECIPE.md](docs/RECIPE.md) and copy [recipes/_template.toml](recipes/_template.toml).
Open a PR or keep your own repository — `META_REPOS` takes any number of git repos,
and a local `meta sync` will pull it.

## About

One person's project. Most of the text is written by an AI agent. GPL-2.0.

*by AI agent
