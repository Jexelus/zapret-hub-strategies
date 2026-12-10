# zapret-hub strategies

Набор пресетов для приложения [zapret-hub](https://github.com/Jexelus/zapret-hub).
Приложение загружает его через вкладку **Strategies**: URL по умолчанию уже
указывает на этот репозиторий, кнопка **Load** клонирует или обновляет набор в
пользовательском кэше.

## Формат

Каждый файл в `strategies/` — манифест `key = value`:

```
id = flowseal-general-alt
name = Flowseal ALT
description = Profile set from Flowseal's general (ALT).bat
args = --lua-init=@<LUA>/blobs.lua ... --filter-tcp=443 --hostlist=<LISTS>/list-general.txt ...
```

Обязателен только `args`. Плейсхолдеры `<LUA>`, `<LISTS>` и `<BIN>` раскрываются
приложением в пути движка. Строка, заканчивающаяся `\`, продолжается на
следующей.

## Источник

Пресеты адаптированы из
[Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube)
(MIT), commit `7c8937de28e0cf6534e565f2ee3820450018e7f0` (2026-12-03).
Лицензия — в файле `LICENSE`, подробности адаптации — в `SOURCE.md`.
