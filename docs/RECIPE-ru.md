# Как писать рецепты

Рецепт — это TOML-файл `recipes/<имя>.toml`, `<имя>` совпадает с `pkg.name`.
meta проходит четыре стадии и потом переносит файлы в систему:

```
deps  →  pre  →  clone  →  build  →  post  →  meta переносит $DESTDIR → /
```

## Правила

1. **Писать только в `$DESTDIR`, никогда напрямую в `/`.** Всё, что лежит в
   `$DESTDIR`, meta обходит, считает sha256 и ставит. Файлы вне его (кроме
   `$USER_HOME`, см. дотсы) база не знает и после удаления они останутся.
2. **`$DESTDIR/etc/*` защищён.** Если файл уже есть и отличается, твой ляжет как
   `<файл>.meow-new`, оригинал не тронется (как у meow). Слияние — `meow etc-update`;
   `/etc/os-release` и `/etc/fastfetch/` не перезаписываются никогда.
3. **Исходники — через `[clone]`, а не командами в `pre`.** `repo` + `ref`
   (тег, ветка или коммит) записываются в базу; пустой `ref` = ветка по умолчанию.
4. **Сервисы не запускать в `post`.** Чтобы включить runit-сервис, положи симлинк
   в стейджинг: `ln -s /etc/sv/foo "$DESTDIR/var/service/foo"` — runsvdir подхватит
   его после установки.
5. **Зависимости — в `[deps]`.** `build` ставятся до `pre`, `run` ставятся и
   записываются в `run_depends`. Оба сначала ищут рецепт meta, потом идут в
   `meow install --dep` (репозитории Void). Так поставленные пакеты помечаются как
   auto-зависимости: их убирает `meta remove --autoremove` или `meow remove --orphans`.

## Переменные

| Переменная | Что |
|---|---|
| `$DESTDIR` | стейджинг, всегда существует |
| `$SRCDIR`, `$BUILDDIR` | клонированные исходники (cwd для `build`/`post`) |
| `$META_TMP` | временный каталог сборки (cwd для `pre`) |
| `$PKG`, `$VER` | имя и версия рецепта |
| `$USER_HOME` | дом юзера, запустившего `doas meta …` (не `/root`) |

Стадии выполняются `sh -ec`: упавшая команда останавливает стадию и сборку.
Стадия — список отдельных команд:

```toml
[build]
commands = [
  "meson setup build --prefix=/usr",
  "meson compile -C build",
]
```

## Пример: пакет

```toml
[pkg]
version = "1.4.0"
description = "sl — паровоз"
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

## Пример: дотсы (конфиги, обои)

`type = "dots"` — просто метка; особенного ничего, кроме того что дотсы обычно
возят конфиги. Файлы кладём в стейджинг, симлинки в дом юзера делаем в `post`
через `$USER_HOME`:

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

Важно: `meta remove` делегирует `meow remove`, а тот удаляет файлы из базы пакета
(то, что было в `$DESTDIR`). Симлинки, созданные прямо в `$USER_HOME`, не
отслеживаются — удаляй руками.

## Версии

`version` — версия того, что даёт рецепт (не git-тег). Формат: `1.2.3`,
`1.2.3_1` (ревизия после `_`). `meta upgrade` сравнивает её с
`/var/db/meta/installed.json` и пересобирает, если новее.

## Проверить рецепт

```sh
meta --root /tmp/test-root install -y <имя>   # alt-root, хост не тронут
meta --root /tmp/test-root list
meta install --keep <имя>                     # оставить /tmp/meta-<имя>-* посмотреть
```

Список файлов после сборки: `cat /tmp/test-root/var/db/meow/<имя>.json`.

## Перед PR

- `meta show <имя>` парсится (meta проверяет лишние поля и name = имя файла)
- ставится в `--root` тестовом корне
- ничего не пишется вне `$DESTDIR` (кроме ссылок в `$USER_HOME` для дотсов)
- description в одну строку, license и homepage заполнены
