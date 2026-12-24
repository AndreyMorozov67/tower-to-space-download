# Башня в космос — тестовая версия 0.2

- **[Скачать для Windows](https://github.com/AndreyMorozov67/tower-to-space-download/releases/latest/download/TowerToSpace-Windows-0.2.zip)** (78 МБ)
- **[Скачать для Mac](https://github.com/AndreyMorozov67/tower-to-space-download/releases/latest/download/TowerToSpace-macOS-0.2.zip)** (91 МБ) — на Mac игру ещё не проверяли, возможны ошибки

Unity скачивать не нужно. Чтобы играть вместе, сначала запусти Steam.

## Windows
1. Распакуй архив целиком: правой кнопкой → «Извлечь всё».
2. Запусти `TowerToSpace.exe`. Файлы из папки не вытаскивай.
3. Если Windows покажет синее окно: «Подробнее» → «Выполнить в любом случае». У игры пока нет цифровой подписи.

## Mac (macOS 12 и новее, Intel и Apple Silicon)
1. Распакуй архив и перенеси «Tower to Space.app» в «Программы».
2. Игра не подписана у Apple, поэтому один раз открой «Терминал» и выполни две команды:

```
xattr -cr "/Applications/Tower to Space.app"
codesign --force --deep --sign - "/Applications/Tower to Space.app"
```

Дальше игра открывается как обычная программа.
