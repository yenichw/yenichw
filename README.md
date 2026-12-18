<div align="center">

# yenichw

**здесь могла быть ваша реклама**

[![htmx](https://img.shields.io/badge/htmx-1.9.12-ff6b6b?style=flat-square&logo=html5)](https://htmx.org)
[![files](https://img.shields.io/badge/files-2-brightgreen?style=flat-square)]()
[![backend](https://img.shields.io/badge/backend-0-blue?style=flat-square)]()
[![stars](https://img.shields.io/github/stars/yenichw/yenichw?style=flat-square&color=yellow)](https://github.com/yenichw/yenichw/stargazers)

*сайт-портфолио, который одновременно является учебником htmx и IDE*

</div>

---

## что это вообще

Персональный сайт на **htmx** без единого файла-фрагмента и без бэкенда. Весь сайт — **два HTML-файла**:

| файл | что делает |
|---|---|
| `index.html` | сам сайт: секции как `<template>`, роутер на `htmx.process()`, перелистывание скроллом |
| `editor.html` | IDE: правишь код → `⚡ apply` → `localStorage` → сайт перерисовывает себя |

Никаких сборщиков, никаких `node_modules`, никакого сервера. Открыл `index.html` — работает.

## фишки

- **SPA на htmx без сервера** — секции это `<template id="frag-*">`, навигация через `htmx.process()`. Каждый файл `index.html` — это ещё и комментарий-учебник: что, где и как.
- **Перелистывание скроллом** — докрутил до дна секции → страница переворачивается (`rotateX`) на следующую. Работает и назад.
- **Живой редактор** — `editor.html` это полноценная IDE: подсветка синтаксиса, edit-mode, apply пишет оверрайд в `localStorage['site-src-v4']`, bootstrap в конце `index.html` перерисовывает документ.
- **Рекурсия** — редактор открывается поверх сайта, а в его превью сайт снова можно «взломать». Редактор в редакторе, бесконечно.
- **Хрома-палитра** — акцентный цвет сайта переливается по всему спектру через CSS `@property --hue`. Ремиксабельность как визуальная метафора.
- **404-проекты** — честно. `ТОП 3 ПИЗДАТЫХ ПРОЕКТА(НЕ ГОРЖУСЬ)`.

## как сделать сайт своим

1. Открой `editor.html`
2. Жми `✎ edit`, перепиши что угодно — тексты, цвета, структуру
3. `⚡ apply` → сайт перерисуется твоей версией
4. Правки живут в `localStorage` — только в твоём браузере, сервер не трогается

Сброс: `localStorage.removeItem('site-src-v4')` в консоли.

## деплой

GitHub Pages, статика, ноль конфигурации:

```
Settings → Pages → Deploy from branch → main / (root)
```

## стек

`HTML + CSS + vanilla JS` · `htmx 1.9.12 (inline)` · `Google Fonts` · `GitHub REST API`

<div align="center">

*сделано с любовью и минимумом уважения к своему портфолио*

</div>
