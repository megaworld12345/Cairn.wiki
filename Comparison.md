# Cairn и Obsidian: сравнение

Сравнительная страница проекта [Cairn](https://github.com/megaworld12345/Cairn). Дополняет основную статью.

> **Языки:** [Русский](#cairn-и-obsidian-сравнение) · [English](#cairn-vs-obsidian-comparison) · [Español](#cairn-y-obsidian-comparación)
>
> **Разделы:** [Кратко](#кратко) · [Философия](#философия) · [Функции](#функции) · [AI](#ai-ассистент) · [Данные](#данные-и-формат) · [Производительность](#производительность) · [Когда что выбрать](#когда-что-выбрать) · [Таблица](#сводная-таблица)
>
> **Другие страницы:** [Основная статья](Cairn.md) · [FAQ](Cairn-FAQ.md) · [Расширение возможностей](Cairn-extending.md)

## Кратко

**Cairn** и **Obsidian** — оба работают с папкой Markdown-файлов, оба поддерживают `[[Wiki links]]`, граф связей и локальное хранение. Различия — в языке реализации, лицензии, подходе к AI и в том, насколько глубоко каждый инструмент «приватизирует» данные.

Obsidian — зрелый коммерческий продукт (бесплатен для личного использования, но не open source), с огромной экосистемой плагинов. Cairn — молодой open-source проект на Python/PyQt6 (MIT), с фокусом на простоту, встроенный AI и минимальный набор функций без плагинов.

## Философия

**Cairn** — «маленький инструмент, который делает главное». Никаких плагинов: всё, что нужно, встроено (редактор, граф, AI, история версий). Кодовая база на Python, читаемая и модифицируемая одним человеком.

**Obsidian** — «платформа». Ядро намеренно минимально, всё остальное — через плагины (Dataview, Templater, Excalidraw, Kanban и тысячи других). Закрытый исходный код, но открытый формат данных.

## Функции

| Возможность | Cairn | Obsidian |
|---|---|---|
| Markdown-редактор | Да, с подсветкой и живым предпросмотром | Да, с WYSIWYG-режимом |
| `[[Wiki links]]` | Да, с алиасами и якорями | Да, с алиасами и якорями |
| Граф связей | Да, глобальный и локальный | Да, глобальный и локальный |
| Обратные ссылки | Да, включая нессылочные упоминания | Да, включая нессылочные упоминания |
| Математика (KaTeX) | Да, встроен | Да, встроен |
| Mermaid | Да, встроен | Да, встроен |
| Callouts | Да, Obsidian-стиль | Да, родной стиль |
| Плагины | Нет (намеренно) | Да, огромная экосистема |
| Темы | Да, тёмная/светлая + 6 акцентов | Да, тысячи тем |
| История версий | Да, встроена (`.cairn/history/`) | Через плагин или File Recovery |
| Мобильные приложения | Нет | Да (iOS, Android) |
| Синхронизация | Любая (Git, Syncthing, облако) | Obsidian Sync (платно) или любая |
| Публикация | Нет | Obsidian Publish (платно) |
| Полнотекстовый поиск | Да, SQLite FTS5 | Да |
| Палитра команд | Да, `Ctrl P` | Да, `Ctrl P` |
| Шаблоны | Да, встроены | Через плагин Templater |

## AI-ассистент

**Cairn** — AI встроен как первоклассная функция. Поддерживаются OpenAI, Anthropic, Gemini, Groq, OpenRouter и локальные модели через Ollama / LM Studio. Есть потоковые ответы, быстрые действия с выделением, «Search my notes» с цитированием источников.

**Obsidian** — AI только через сторонние плагины (например, Smart Connections, Text Generator). Качество зависит от плагина, единого опыта нет, локальные модели настраиваются сложнее.

## Данные и формат

**Cairn** — обычная папка с `.md` и изображениями. Всё, кроме `.cairn/`, — чистый Markdown. Vault можно открыть в Obsidian, VS Code, любом редакторе.

**Obsidian** — тоже обычная папка с `.md`. Формат совместим с Cairn в базовых функциях, но плагины Obsidian добавляют свои расширения (Dataview-запросы, Canvas), которые Cairn не понимает.

Оба инструмента не блокируют данные, но Obsidian-специфичные функции (плагины, Canvas, Properties в новом формате) при переносе в Cairn потеряют смысл.

## Производительность

**Cairn** — Python + PyQt6, лёгкий старт, небольшой объём. На больших vault (десятки тысяч заметок) поиск работает быстро за счёт SQLite FTS5, но интерфейс на Python может быть медленнее на очень больших графах.

**Obsidian** — Electron (Chromium + Node.js), тяжелее по памяти и размеру, но хорошо оптимизирован для больших vault и имеет мобильные версии.

## Когда что выбрать

**Выбирайте Cairn, если:**
- важен open source (MIT) и возможность читать/менять код;
- нужен встроенный AI, в том числе локальный, «из коробки»;
- не нужны плагины и мобильные приложения;
- нравится минимализм и тёмно-зелёная эстетика;
- вы готовы запускать из исходников или собирать бинарник самостоятельно.

**Выбирайте Obsidian, если:**
- нужна экосистема плагинов (Dataview, Templater, Excalidraw, Kanban);
- нужны мобильные приложения;
- нужны публикация (Publish) и официальная синхронизация (Sync);
- важна зрелость продукта и большое сообщество;
- вы готовы к закрытому исходному коду.

**Можно использовать оба** — на одной папке. Базовые `.md`, `[[ссылки]]` и callouts совместимы; `.cairn/` можно исключить из синхронизации, а Obsidian-специфичные файлы (`.obsidian/`, Canvas) Cairn просто проигнорирует.

## Сводная таблица

| Критерий | Cairn | Obsidian |
|---|---|---|
| Лицензия | MIT (open source) | Проприетарная (бесплатна для личного использования) |
| Язык | Python + PyQt6 | TypeScript + Electron |
| Платформы | Windows, macOS, Linux | Windows, macOS, Linux, iOS, Android |
| Плагины | Нет | Да, тысячи |
| AI | Встроен, включая локальные модели | Через плагины |
| История версий | Встроена | Плагин / File Recovery |
| Синхронизация | Любая | Obsidian Sync или любая |
| Публикация | Нет | Obsidian Publish |
| Данные | Папка `.md` | Папка `.md` |
| Совместимость | Базовая с Obsidian | Базовая с Cairn |
| Зрелость | Молодой проект | Зрелый продукт |
| Размер/память | Лёгкий | Тяжелее (Electron) |

---

# Cairn vs Obsidian: comparison

Comparison page for the [Cairn](https://github.com/megaworld12345/Cairn) project. Supplements the main article.

> **Languages:** [Русский](#cairn-и-obsidian-сравнение) · [English](#cairn-vs-obsidian-comparison) · [Español](#cairn-y-obsidian-comparación)
>
> **Sections:** [In short](#in-short) · [Philosophy](#philosophy) · [Features](#features) · [AI](#ai-assistant) · [Data](#data-and-format) · [Performance](#performance) · [When to choose](#when-to-choose) · [Table](#summary-table)
>
> **Other pages:** [Main article](Cairn.md) · [FAQ](Cairn-FAQ.md) · [Extending Cairn](Cairn-extending.md)

## In short

**Cairn** and **Obsidian** both work on a folder of Markdown files, both support `[[Wiki links]]`, a graph view, and local storage. The differences are in implementation language, license, approach to AI, and how deeply each tool "proprietarizes" your data.

Obsidian is a mature commercial product (free for personal use, but not open source) with a huge plugin ecosystem. Cairn is a young open-source project in Python/PyQt6 (MIT), focused on simplicity, built-in AI, and a minimal feature set with no plugins.

## Philosophy

**Cairn** — "a small tool that does the essentials." No plugins: everything needed is built in (editor, graph, AI, version history). The Python codebase is readable and modifiable by one person.

**Obsidian** — "a platform." The core is deliberately minimal; everything else comes via plugins (Dataview, Templater, Excalidraw, Kanban, and thousands more). Closed source, but open data format.

## Features

| Capability | Cairn | Obsidian |
|---|---|---|
| Markdown editor | Yes, with highlighting and live preview | Yes, with WYSIWYG mode |
| `[[Wiki links]]` | Yes, aliases and headings | Yes, aliases and headings |
| Graph view | Yes, global and local | Yes, global and local |
| Backlinks | Yes, including unlinked mentions | Yes, including unlinked mentions |
| Math (KaTeX) | Yes, bundled | Yes, bundled |
| Mermaid | Yes, bundled | Yes, bundled |
| Callouts | Yes, Obsidian-style | Yes, native |
| Plugins | No (by design) | Yes, huge ecosystem |
| Themes | Yes, dark/light + 6 accents | Yes, thousands of themes |
| Version history | Yes, built in (`.cairn/history/`) | Via plugin or File Recovery |
| Mobile apps | No | Yes (iOS, Android) |
| Sync | Any (Git, Syncthing, cloud) | Obsidian Sync (paid) or any |
| Publishing | No | Obsidian Publish (paid) |
| Full-text search | Yes, SQLite FTS5 | Yes |
| Command palette | Yes, `Ctrl P` | Yes, `Ctrl P` |
| Templates | Yes, built in | Via Templater plugin |

## AI assistant

**Cairn** — AI is built in as a first-class feature. Supports OpenAI, Anthropic, Gemini, Groq, OpenRouter, and local models via Ollama / LM Studio. Streaming answers, selection quick actions, and "Search my notes" with source citations.

**Obsidian** — AI only via third-party plugins (e.g., Smart Connections, Text Generator). Quality depends on the plugin, there is no unified experience, and local models are harder to configure.

## Data and format

**Cairn** — a plain folder of `.md` and images. Everything except `.cairn/` is clean Markdown. A vault can be opened in Obsidian, VS Code, any editor.

**Obsidian** — also a plain folder of `.md`. The format is compatible with Cairn for basic features, but Obsidian plugins add their own extensions (Dataview queries, Canvas) that Cairn does not understand.

Neither tool locks your data in, but Obsidian-specific features (plugins, Canvas, the new Properties format) lose their meaning when moved to Cairn.

## Performance

**Cairn** — Python + PyQt6, light startup, small footprint. On large vaults (tens of thousands of notes) search is fast thanks to SQLite FTS5, but a Python UI can be slower on very large graphs.

**Obsidian** — Electron (Chromium + Node.js), heavier in memory and size, but well optimized for large vaults and has mobile versions.

## When to choose

**Choose Cairn if:**
- open source (MIT) and the ability to read/modify code matter;
- you want built-in AI, including local models, out of the box;
- you do not need plugins or mobile apps;
- you like minimalism and the dark-and-green aesthetic;
- you are comfortable running from source or building a binary yourself.

**Choose Obsidian if:**
- you need a plugin ecosystem (Dataview, Templater, Excalidraw, Kanban);
- you need mobile apps;
- you need publishing (Publish) and official sync (Sync);
- product maturity and a large community matter;
- you accept closed source.

**You can use both** — on the same folder. Basic `.md`, `[[links]]`, and callouts are compatible; exclude `.cairn/` from sync, and Cairn will simply ignore Obsidian-specific files (`.obsidian/`, Canvas).

## Summary table

| Criterion | Cairn | Obsidian |
|---|---|---|
| License | MIT (open source) | Proprietary (free for personal use) |
| Language | Python + PyQt6 | TypeScript + Electron |
| Platforms | Windows, macOS, Linux | Windows, macOS, Linux, iOS, Android |
| Plugins | No | Yes, thousands |
| AI | Built in, including local models | Via plugins |
| Version history | Built in | Plugin / File Recovery |
| Sync | Any | Obsidian Sync or any |
| Publishing | No | Obsidian Publish |
| Data | `.md` folder | `.md` folder |
| Compatibility | Basic with Obsidian | Basic with Cairn |
| Maturity | Young project | Mature product |
| Size/memory | Light | Heavier (Electron) |

---

# Cairn y Obsidian: comparación

Página comparativa del proyecto [Cairn](https://github.com/megaworld12345/Cairn). Complementa el artículo principal.

> **Idiomas:** [Русский](#cairn-и-obsidian-сравнение) · [English](#cairn-vs-obsidian-comparison) · [Español](#cairn-y-obsidian-comparación)
>
> **Secciones:** [En breve](#en-breve) · [Filosofía](#filosofía) · [Funciones](#funciones) · [IA](#asistente-de-ia) · [Datos](#datos-y-formato) · [Rendimiento](#rendimiento) · [Cuándo elegir](#cuándo-elegir) · [Tabla](#tabla-resumen)
>
> **Otras páginas:** [Artículo principal](Cairn.md) · [FAQ](Cairn-FAQ.md) · [Ampliar Cairn](Cairn-extending.md)

## En breve

**Cairn** y **Obsidian** trabajan ambos sobre una carpeta de archivos Markdown, ambos admiten `[[enlaces wiki]]`, vista de grafo y almacenamiento local. Las diferencias están en el lenguaje de implementación, la licencia, el enfoque de la IA y en cuánto "privatiza" cada herramienta tus datos.

Obsidian es un producto comercial maduro (gratuito para uso personal, pero no open source) con un enorme ecosistema de plugins. Cairn es un proyecto joven open source en Python/PyQt6 (MIT), centrado en la simplicidad, la IA integrada y un conjunto mínimo de funciones sin plugins.

## Filosofía

**Cairn** — "una herramienta pequeña que hace lo esencial". Sin plugins: todo lo necesario está integrado (editor, grafo, IA, historial de versiones). El código en Python es legible y modificable por una sola persona.

**Obsidian** — "una plataforma". El núcleo es deliberadamente mínimo; todo lo demás llega vía plugins (Dataview, Templater, Excalidraw, Kanban y miles más). Código cerrado, pero formato de datos abierto.

## Funciones

| Capacidad | Cairn | Obsidian |
|---|---|---|
| Editor Markdown | Sí, con resaltado y vista previa en vivo | Sí, con modo WYSIWYG |
| `[[Enlaces wiki]]` | Sí, alias y encabezados | Sí, alias y encabezados |
| Vista de grafo | Sí, global y local | Sí, global y local |
| Retroenlaces | Sí, incluidas menciones no enlazadas | Sí, incluidas menciones no enlazadas |
| Matemáticas (KaTeX) | Sí, integrado | Sí, integrado |
| Mermaid | Sí, integrado | Sí, integrado |
| Callouts | Sí, estilo Obsidian | Sí, nativo |
| Plugins | No (por diseño) | Sí, enorme ecosistema |
| Temas | Sí, oscuro/claro + 6 acentos | Sí, miles de temas |
| Historial de versiones | Sí, integrado (`.cairn/history/`) | Vía plugin o File Recovery |
| Apps móviles | No | Sí (iOS, Android) |
| Sincronización | Cualquiera (Git, Syncthing, nube) | Obsidian Sync (pago) o cualquiera |
| Publicación | No | Obsidian Publish (pago) |
| Búsqueda de texto completo | Sí, SQLite FTS5 | Sí |
| Paleta de comandos | Sí, `Ctrl P` | Sí, `Ctrl P` |
| Plantillas | Sí, integradas | Vía plugin Templater |

## Asistente de IA

**Cairn** — la IA está integrada como función de primer nivel. Admite OpenAI, Anthropic, Gemini, Groq, OpenRouter y modelos locales vía Ollama / LM Studio. Respuestas en streaming, acciones rápidas sobre la selección y "Search my notes" con citas de fuentes.

**Obsidian** — IA solo mediante plugins de terceros (p. ej., Smart Connections, Text Generator). La calidad depende del plugin, no hay experiencia unificada y los modelos locales son más difíciles de configurar.

## Datos y formato

**Cairn** — una carpeta simple de `.md` e imágenes. Todo excepto `.cairn/` es Markdown limpio. Una bóveda puede abrirse en Obsidian, VS Code, cualquier editor.

**Obsidian** — también una carpeta simple de `.md`. El formato es compatible con Cairn en funciones básicas, pero los plugins de Obsidian añaden sus propias extensiones (consultas Dataview, Canvas) que Cairn no entiende.

Ninguna herramienta bloquea tus datos, pero las funciones específicas de Obsidian (plugins, Canvas, el nuevo formato Properties) pierden sentido al pasar a Cairn.

## Rendimiento

**Cairn** — Python + PyQt6, arranque ligero, poca huella. En bóvedas grandes (decenas de miles de notas) la búsqueda es rápida gracias a SQLite FTS5, pero una interfaz en Python puede ser más lenta en grafos muy grandes.

**Obsidian** — Electron (Chromium + Node.js), más pesado en memoria y tamaño, pero bien optimizado para bóvedas grandes y con versiones móviles.

## Cuándo elegir

**Elija Cairn si:**
- importa el open source (MIT) y poder leer/modificar el código;
- quiere IA integrada, incluidos modelos locales, desde el primer momento;
- no necesita plugins ni apps móviles;
- le gusta el minimalismo y la estética verde oscuro;
- está dispuesto a ejecutarlo desde el código fuente o compilar un binario.

**Elija Obsidian si:**
- necesita un ecosistema de plugins (Dataview, Templater, Excalidraw, Kanban);
- necesita apps móviles;
- necesita publicación (Publish) y sincronización oficial (Sync);
- importan la madurez del producto y una gran comunidad;
- acepta el código cerrado.

**Puede usar ambos** — sobre la misma carpeta. Los `.md` básicos, los `[[enlaces]]` y los callouts son compatibles; excluya `.cairn/` de la sincronización y Cairn ignorará los archivos específicos de Obsidian (`.obsidian/`, Canvas).

## Tabla resumen

| Criterio | Cairn | Obsidian |
|---|---|---|
| Licencia | MIT (open source) | Propietaria (gratuita para uso personal) |
| Lenguaje | Python + PyQt6 | TypeScript + Electron |
| Plataformas | Windows, macOS, Linux | Windows, macOS, Linux, iOS, Android |
| Plugins | No | Sí, miles |
| IA | Integrada, incluidos modelos locales | Vía plugins |
| Historial de versiones | Integrado | Plugin / File Recovery |
| Sincronización | Cualquiera | Obsidian Sync o cualquiera |
| Publicación | No | Obsidian Publish |
| Datos | Carpeta `.md` | Carpeta `.md` |
| Compatibilidad | Básica con Obsidian | Básica con Cairn |
| Madurez | Proyecto joven | Producto maduro |
| Tamaño/memoria | Ligero | Más pesado (Electron) |