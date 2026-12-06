# Cairn (заметки)

**Cairn** — бесплатное приложение для управления знаниями и создания заметок с приоритетом локального хранения, написанное на Python с использованием PyQt6. Доступно для Windows, macOS и Linux. Ориентировано на написание в формате Markdown, двунаправленные ссылки, визуализацию графа знаний, рендеринг математических формул и встроенного AI-ассистента. Все заметки хранятся в виде обычных файлов `.md`, организованных в «хранилища» (vault), и не зависят от проприетарной базы данных, что обеспечивает полный контроль пользователя над данными и возможность синхронизации через Git или любые другие инструменты.

> **Языки:** [Русский](#cairn-заметки) · [English](#cairn-notes) · [Español](#cairn-notas)
>
> **Разделы:** [Обзор](#обзор) · [Возможности](#возможности) · [Архитектура](#техническая-архитектура) · [Ограничения](#ограничения) · [Лицензия](#лицензия) · [См. также](#см-также)

## Обзор

Cairn позиционируется как быстрая база знаний в тёмно-зелёных тонах для рабочих процессов, связанных с Markdown. Хранилище представляет собой обычную папку с Markdown-файлами и изображениями, которую можно открыть в любом другом редакторе. Скрытая папка `.cairn/` используется только для служебных данных, таких как история версий.

Ключевое отличие от многих аналогичных инструментов — интеграция AI-ассистента, который может работать как с облачными провайдерами (OpenAI, Anthropic, Gemini, Groq, OpenRouter), так и с локальными моделями через Ollama или LM Studio, что позволяет использовать его полностью офлайн и без отправки данных вовне. Ассистент поддерживает потоковые ответы, действия с выделенным текстом и функцию поиска по заметкам с цитированием источников.

## Возможности

### Написание и редактирование

Редактор Markdown поддерживает подсветку синтаксиса, живой предпросмотр и режимы разделённого экрана. Реализована поддержка математических формул (включая матрицы, `aligned`, `cases`) через встроенный KaTeX, диаграмм Mermaid, callout-блоков в стиле Obsidian, списков задач, таблиц и сносок. Ссылки `[[Wiki links]]` поддерживают псевдонимы и переходы к заголовкам, а также автодополнение при вводе. Вставка изображений из буфера обмена происходит напрямую. Поддерживаются YAML frontmatter и автоматическое продолжение списков.

### AI-ассистент

Боковая панель AI-ассистента (вызов по `Ctrl L`) поддерживает потоковые ответы с индикатором размышления и эффектом печатной машинки. Помимо свободных вопросов, доступны быстрые действия с выделенным текстом или всей заметкой: продолжить, улучшить, исправить грамматику, сократить, резюмировать, составить план, перевести и другие. Функция поиска по заметкам выполняет локальный поиск по хранилищу (через SQLite FTS5) и отправляет найденные фрагменты как контекст, а ответы содержат кликабельные ссылки `[[...]]` на источники. Ответы можно вставлять, заменять, добавлять, копировать или сохранять как новую заметку.

### База знаний и навигация

Глобальный и локальный граф связей (с регулировкой глубины) позволяет визуализировать структуру заметок, включая призрачные узлы для ещё не созданных ссылок. Панель обратных ссылок показывает контекст упоминаний, включая нессылочные упоминания. Полнотекстовый поиск работает мгновенно благодаря SQLite FTS5. Также доступны палитра команд (`Ctrl P`), ежедневные заметки и шаблоны с переменными `{{date}}`, `{{time}}`, `{{title}}`.

### История и файловые операции

Для каждой заметки автоматически создаются снимки версий (в папке `.cairn/history/`) с возможностью просмотра различий и восстановления. При переименовании заметки ссылки в других файлах обновляются автоматически. Приложение отслеживает внешние изменения файлов и перезагружает их. Поддерживаются дублирование, перемещение, удаление в системную корзину и множественный выбор.

## Техническая архитектура

Проект разделён на уровни с чётким отделением логики от интерфейса. Ядро (`cairn/index.py`, `search.py`, `history.py`, `mdhtml.py`) не зависит от Qt и содержит реализации индексации ссылок, поиска, версионирования и рендеринга Markdown. Слой интерфейса построен на PyQt6, а для полноценного предпросмотра математики и диаграмм используется `PyQt6-WebEngine` с автоматическим откатом к базовому предпросмотру при отсутствии или сбое. Графовый движок использует NumPy для силовой раскладки.

Приложение распространяется как исходный код (запуск через `python main.py`) и может быть собрано в автономный исполняемый файл с помощью PyInstaller (`build.py`). Для разработки предусмотрены модульные тесты (`python -m unittest discover -s tests`), не требующие графического интерфейса. GitHub Actions собирает проект на Windows, macOS и Linux.

## Ограничения

Среди известных ограничений: переименование папки не обновляет ссылки, использующие путь (например, `[[folder/Note]]`); изменения темы и движка предпросмотра применяются после перезапуска; без WebEngine невозможен рендеринг математики и Mermaid; поиск для AI-контекста основан на ключевых словах (FTS5), а не на семантических эмбеддингах.

## Лицензия

Проект распространяется под лицензией MIT. Исходный код доступен на GitHub: [github.com/megaworld12345/Cairn](https://github.com/megaworld12345/Cairn).

## См. также

- [Cairn — English version](#cairn-notes)
- [Cairn — versión en español](#cairn-notas)
- [Официальный репозиторий](https://github.com/megaworld12345/Cairn)
- [PyQt6](https://pypi.org/project/PyQt6/)
- [KaTeX](https://katex.org/)
- [Mermaid](https://mermaid.js.org/)
- [SQLite FTS5](https://www.sqlite.org/fts5.html)

---

# Cairn (notes)

**Cairn** is a free, local-first knowledge management and note-taking application written in Python with PyQt6, available for Windows, macOS, and Linux. It focuses on Markdown writing, bidirectional linking, graph visualization, math rendering, and a built-in AI assistant. Notes are stored as plain `.md` files in user-selected folders ("vaults"), avoiding proprietary databases and ensuring full data ownership and compatibility with Git or any other sync tool.

> **Languages:** [Русский](#cairn-заметки) · [English](#cairn-notes) · [Español](#cairn-notas)
>
> **Sections:** [Overview](#overview) · [Features](#features) · [Architecture](#technical-architecture) · [Limitations](#limitations) · [License](#license) · [See also](#see-also)

## Overview

Cairn is positioned as a fast, dark-and-green knowledge base for Markdown workflows. The vault is simply a folder of Markdown files and images that can be opened in any other editor. A hidden `.cairn/` directory stores only internal data such as version history.

A key differentiator is the integrated AI assistant, which supports both cloud providers (OpenAI, Anthropic, Gemini, Groq, OpenRouter) and local models via Ollama or LM Studio, enabling fully offline operation with no data leaving the machine. The assistant offers streaming responses, selection-based quick actions, and a "Search my notes" feature that cites sources.

## Features

### Writing and editing

The Markdown editor includes syntax highlighting, live preview, and split-screen modes. It supports math (including matrices, `aligned`, `cases`) via bundled KaTeX, Mermaid diagrams, Obsidian-style callouts, task lists, tables, and footnotes. `[[Wiki links]]` support aliases and heading anchors with autocomplete. Images can be pasted directly from the clipboard. YAML frontmatter and auto-continuing lists are supported.

### AI assistant

The AI panel (`Ctrl L`) streams answers with a thinking indicator and a typewriter effect. Beyond free-form questions, quick actions operate on the selection or the whole note: continue, improve, fix grammar, shorten, summarize, outline, translate, and more. The "Search my notes" feature performs local retrieval via SQLite FTS5 and sends the best excerpts as context; answers include clickable `[[links]]` to the cited notes. Answers can be inserted, replaced, appended, copied, or saved as a new note.

### Knowledge base and navigation

A global and local graph view (with a depth slider) visualizes the note network, including ghost nodes for unresolved links. The backlinks panel shows mention context, including unlinked mentions. Full-text search is instant via SQLite FTS5. A command palette (`Ctrl P`), daily notes, and templates with `{{date}}`, `{{time}}`, and `{{title}}` variables are also included.

### History and file management

Automatic version snapshots are stored in `.cairn/history/` for each note, with diff viewing and restore. Renaming a note automatically updates links in other files. Cairn detects external file changes and reloads them. Duplicate, move, delete to system trash, and multi-select are supported.

## Technical Architecture

The project separates core logic from the UI. The core (`cairn/index.py`, `search.py`, `history.py`, `mdhtml.py`) is Qt-independent and implements link indexing, search, versioning, and Markdown rendering. The UI layer uses PyQt6, with `PyQt6-WebEngine` providing full math and diagram preview (falling back to basic preview if unavailable or crashing). The graph engine uses NumPy for force-directed layout.

Cairn runs from source (`python main.py`) and can be packaged as a standalone executable via PyInstaller (`build.py`). Unit tests (`python -m unittest discover -s tests`) run without a GUI. A GitHub Actions workflow builds on Windows, macOS, and Linux.

## Limitations

Known limitations: renaming a folder does not rewrite path-style links like `[[folder/Note]]`; theme and preview engine changes require a restart; without WebEngine, math and Mermaid cannot be rendered; AI retrieval is keyword-based (FTS5), not semantic.

## License

MIT License. Source code: [github.com/megaworld12345/Cairn](https://github.com/megaworld12345/Cairn).

## See also

- [Cairn — русская версия](#cairn-заметки)
- [Cairn — versión en español](#cairn-notas)
- [Official repository](https://github.com/megaworld12345/Cairn)
- [PyQt6](https://pypi.org/project/PyQt6/)
- [KaTeX](https://katex.org/)
- [Mermaid](https://mermaid.js.org/)
- [SQLite FTS5](https://www.sqlite.org/fts5.html)

---

# Cairn (notas)

**Cairn** es una aplicación gratuita de gestión del conocimiento y toma de notas con enfoque local-first, escrita en Python con PyQt6 y disponible para Windows, macOS y Linux. Se centra en la escritura en Markdown, enlaces bidireccionales, visualización de grafos, renderizado de fórmulas matemáticas y un asistente de IA integrado. Las notas se almacenan como archivos `.md` simples en carpetas seleccionadas por el usuario («bóvedas»), sin bases de datos propietarias, lo que garantiza el control total de los datos y la compatibilidad con Git o cualquier otra herramienta de sincronización.

> **Idiomas:** [Русский](#cairn-заметки) · [English](#cairn-notes) · [Español](#cairn-notas)
>
> **Secciones:** [Descripción general](#descripción-general) · [Funcionalidades](#funcionalidades) · [Arquitectura](#arquitectura-técnica) · [Limitaciones](#limitaciones) · [Licencia](#licencia) · [Véase también](#véase-también)

## Descripción general

Cairn se presenta como una base de conocimiento rápida en tonos verde oscuro para flujos de trabajo con Markdown. La bóveda es simplemente una carpeta de archivos Markdown e imágenes que puede abrirse en cualquier otro editor. Un directorio oculto `.cairn/` almacena únicamente datos internos como el historial de versiones.

Un diferenciador clave es el asistente de IA integrado, que admite tanto proveedores en la nube (OpenAI, Anthropic, Gemini, Groq, OpenRouter) como modelos locales a través de Ollama o LM Studio, lo que permite un funcionamiento totalmente sin conexión sin que los datos salgan del equipo. El asistente ofrece respuestas en streaming, acciones rápidas sobre la selección y una función de búsqueda en las notas que cita las fuentes.

## Funcionalidades

### Escritura y edición

El editor Markdown incluye resaltado de sintaxis, vista previa en vivo y modos de pantalla dividida. Admite matemáticas (incluidas matrices, `aligned`, `cases`) mediante KaTeX integrado, diagramas Mermaid, bloques de llamada al estilo Obsidian, listas de tareas, tablas y notas al pie. Los `[[enlaces wiki]]` admiten alias y anclas de encabezado con autocompletado. Las imágenes pueden pegarse directamente desde el portapapeles. Se admiten YAML frontmatter y la continuación automática de listas.

### Asistente de IA

El panel de IA (`Ctrl L`) transmite respuestas con un indicador de pensamiento y efecto de máquina de escribir. Además de preguntas libres, las acciones rápidas operan sobre la selección o la nota completa: continuar, mejorar, corregir gramática, acortar, resumir, esquematizar, traducir y más. La función de búsqueda en las notas realiza recuperación local mediante SQLite FTS5 y envía los mejores fragmentos como contexto; las respuestas incluyen `[[enlaces]]` clicables a las notas citadas. Las respuestas pueden insertarse, reemplazarse, añadirse, copiarse o guardarse como una nueva nota.

### Base de conocimiento y navegación

Una vista de grafo global y local (con control de profundidad) visualiza la red de notas, incluidos nodos fantasma para enlaces no resueltos. El panel de retroenlaces muestra el contexto de las menciones, incluidas las no enlazadas. La búsqueda de texto completo es instantánea mediante SQLite FTS5. También se incluyen una paleta de comandos (`Ctrl P`), notas diarias y plantillas con variables `{{date}}`, `{{time}}` y `{{title}}`.

### Historial y gestión de archivos

Se almacenan instantáneas automáticas de versiones en `.cairn/history/` para cada nota, con vista de diferencias y restauración. Al renombrar una nota, los enlaces en otros archivos se actualizan automáticamente. Cairn detecta cambios externos en los archivos y los recarga. Se admiten duplicar, mover, eliminar a la papelera del sistema y selección múltiple.

## Arquitectura técnica

El proyecto separa la lógica central de la interfaz. El núcleo (`cairn/index.py`, `search.py`, `history.py`, `mdhtml.py`) es independiente de Qt e implementa indexación de enlaces, búsqueda, versionado y renderizado de Markdown. La capa de interfaz utiliza PyQt6, con `PyQt6-WebEngine` para la vista previa completa de matemáticas y diagramas (con retroceso a la vista previa básica si no está disponible o falla). El motor de grafos utiliza NumPy para el diseño dirigido por fuerzas.

Cairn se ejecuta desde el código fuente (`python main.py`) y puede empaquetarse como ejecutable autónomo mediante PyInstaller (`build.py`). Las pruebas unitarias (`python -m unittest discover -s tests`) se ejecutan sin interfaz gráfica. Un flujo de trabajo de GitHub Actions compila en Windows, macOS y Linux.

## Limitaciones

Limitaciones conocidas: renombrar una carpeta no reescribe enlaces con ruta como `[[folder/Note]]`; los cambios de tema y motor de vista previa requieren reinicio; sin WebEngine no se pueden renderizar matemáticas ni Mermaid; la recuperación para la IA se basa en palabras clave (FTS5), no es semántica.

## Licencia

Licencia MIT. Código fuente: [github.com/megaworld12345/Cairn](https://github.com/megaworld12345/Cairn).

## Véase también

- [Cairn — версия на русском](#cairn-заметки)
- [Cairn — English version](#cairn-notes)
- [Repositorio oficial](https://github.com/megaworld12345/Cairn)
- [PyQt6](https://pypi.org/project/PyQt6/)
- [KaTeX](https://katex.org/)
- [Mermaid](https://mermaid.js.org/)
- [SQLite FTS5](https://www.sqlite.org/fts5.html)