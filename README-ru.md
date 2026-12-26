# meta-base

Репозиторий рецептов для [meta](https://github.com/meowllluz/meta) — слоя рецептов
Meow Linux. Базовые рецепты: то, чего нет в Void.

```
recipes/<имя>.toml      один рецепт — один пакет
<имя> совпадает с pkg.name
```

Подключается в `/etc/meow/pm.conf` (на Meow Linux уже прописано):

```
META_REPOS=https://github.com/meowllluz/meta-base
```

дальше:

```
meta sync
meta search <запрос>
meta show <имя>
meta install <имя>
```

## Как добавить рецепт

Прочитай [docs/RECIPE-ru.md](docs/RECIPE-ru.md) и скопируй [recipes/_template.toml](recipes/_template.toml).
Можно прислать PR или держать свой репозиторий: `META_REPOS` принимает сколько угодно
git-репозиториев, `meta sync` их подтянет.

## О проекте

Проект одного человека. Большую часть текста пишет ИИ-агент. GPL-2.0.

*by AI agent
