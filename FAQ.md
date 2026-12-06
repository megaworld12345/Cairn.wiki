# Cairn: часто задаваемые вопросы (FAQ)

Служебная страница проекта [Cairn](https://github.com/megaworld12345/Cairn). Дополняет основную статью: [Русский](#cairn-заметки) · [English](#cairn-notes) · [Español](#cairn-notas).

> **Разделы:** [Установка](#установка) · [Хранилище и данные](#хранилище-и-данные) · [Редактор](#редактор) · [AI-ассистент](#ai-ассистент) · [Приватность](#приватность) · [Проблемы](#типичные-проблемы) · [Разработка](#разработка)
>
> **Другие страницы:** [Основная статья](Cairn.md) · [Сравнение с Obsidian](Cairn-vs-Obsidian.md) · [Расширение возможностей](Cairn-extending.md)

## Установка

**Нужен ли установщик?** Нет. Cairn запускается из исходников: `git clone`, `python -m venv .venv`, `pip install -r requirements.txt`, `python main.py`. Опционально собирается в автономный бинарник через `build.py` (PyInstaller), результат попадает в `dist/`.

**Какая версия Python?** 3.10 и выше.

**Почему математика показывается как обычный текст?** Полноценный предпросмотр требует `PyQt6-WebEngine`. Установите его (`pip install PyQt6-WebEngine`), перезапустите Cairn и дождитесь сообщения в строке состояния о готовности предпросмотра. Альтернатива — Settings → Preview engine → `web`.

**Можно ли запустить на Wayland?** Да, но при проблемах с окнами попробуйте `QT_QPA_PLATFORM=xcb python main.py`.

## Хранилище и данные

**Где хранятся заметки?** В папке-хранилище, которую вы выбрали при первом запуске. По умолчанию Cairn создаёт `~/Cairn Vault`. Всё, кроме `.cairn/`, — обычные `.md` и изображения.

**Что лежит в `.cairn/`?** Только служебное: история версий (`history/`), индекс поиска и служебные файлы. Эту папку можно удалить — заметки не пострадают, но пропадёт история версий и потребуется переиндексация.

**Как синхронизировать между устройствами?** Любым способом, который умеет работать с папками: Git, Syncthing, Dropbox, iCloud, Nextcloud. Учтите, что `.cairn/` лучше исключить из синхронизации (или синхронизировать осторожно) — история версий привязана к локальным путям.

**Как перенести хранилище?** Скопируйте папку целиком (включая `.cairn/`, если нужна история), затем откройте её через Switch vault (`Ctrl O`).

**Что будет, если удалить заметку?** По умолчанию — в системную корзину (настраивается в Settings → General). Снимки версий остаются в `.cairn/history/` до очистки.

**Можно ли открыть vault в Obsidian?** Да, формат совместим: Markdown, `[[Wiki links]]`, callouts, frontmatter. Обратная совместимость тоже работает, но «продвинутые» возможности Obsidian (Dataview, Canvas) Cairn не понимает.

## Редактор

**Поддерживаются ли вложенные списки?** Да, Tab / Shift+Tab для отступа, Enter автоматически продолжает список.

**Как вставить изображение?** Скопируйте в буфер и вставьте — Cairn положит файл в `attachments/` (папка настраивается) и вставит Markdown-ссылку.

**Есть ли автодополнение ссылок?** Да, при вводе `[[` появляется список заметок; `[[Note|alias]]` и `[[Note#heading]]` поддерживаются. Ctrl+клик переходит по ссылке, клик по неразрешённой ссылке создаёт заметку.

**Как создать шаблон?** Положите `.md` в папку шаблонов (настраивается в Settings → Files & notes) и используйте переменные `{{date}}`, `{{time}}`, `{{title}}`.

**Где ежедневные заметки?** По умолчанию в `Journal/`, открываются через `Ctrl D`, папка настраивается.

## AI-ассистент

**Какие провайдеры поддерживаются?** OpenAI, Anthropic, Gemini, Groq, OpenRouter, а также любые OpenAI-совместимые серверы и локальные модели через Ollama / LM Studio.

**Как настроить?** Settings → AI assistant: выберите провайдера, вставьте ключ, нажмите Test connection. Для локальных моделей ключ не нужен.

**Что значит «Search my notes»?** Локальный поиск по хранилищу (SQLite FTS5), лучшие фрагменты уходят как контекст к модели; ответ содержит кликабельные `[[ссылки]]` на источники. Это не семантический поиск, а ключевой.

**Можно ли цитировать ответ в заметку?** Да: Insert, Replace, Append, Copy или Save as new note. Ответы могут содержать LaTeX, матрицы и Mermaid — они отрендерятся после вставки.

**Почему ответ обрывается?** Проверьте лимит токенов у провайдера и параметр «answer length» в настройках. Кнопка Stop останавливает генерацию, Regenerate — перезапускает.

## Приватность

**Куда уходят мои данные?** Только туда, куда вы явно отправляете запрос. При облачном провайдере уходит вопрос плюс включённый контекст (текущая заметка, выделение, найденные фрагменты). Переключатели над полем ввода управляют этим. Ничего не отправляется, пока вы не спросите.

**Где хранится API-ключ?** В настройках приложения на этом компьютере, без шифрования. Альтернатива — переменные окружения (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY` и т. п.), тогда ключ можно не вводить в интерфейсе.

**Работает ли Cairn офлайн?** Полностью, если использовать локальную модель (Ollama / LM Studio) или не использовать AI вовсе. Рендеринг KaTeX и Mermaid работает офлайн из `vendor/`.

## Типичные проблемы

**Где логи?** `~/.cairn/cairn.log` (Windows: `C:\Users\<you>\.cairn\cairn.log`).

**Крашнулся полноценный предпросмотр.** Cairn при следующем запуске переключится на базовый и сообщит об этом. На Windows часто помогает перенос проекта в путь без не-ASCII символов.

**Как сбросить настройки?** Удалите ветку `Cairn` в реестре (`HKEY_CURRENT_USER\Software\Cairn`) или соответствующий файл `QSettings` в вашей ОС.

**Переименовал папку — ссылки сломались.** Известное ограничение: обновляются только ссылки вида `[[Note]]`, а path-style `[[folder/Note]]` — нет.

**Тема не применилась.** Смена темы и движка предпросмотра применяется после перезапуска (или к заметкам, открытым позже).

## Разработка

**Как запустить тесты?** `python -m unittest discover -s tests` — без GUI.

**Где скриншоты?** `python tools/screenshot.py dark` (или `light`) рендерит основные экраны в `./shots`.

**Как собрать бинарник?** `pip install -r requirements-dev.txt`, затем `python build.py`; результат в `dist/`.

**Есть ли CI?** Да, `.github/workflows/build.yml` прогоняет тесты и собирает на Windows, macOS и Linux.

**Куда слать PR?** См. `CONTRIBUTING.md` и `CODE_OF_CONDUCT.md` в репозитории. Лицензия MIT.

---

# Cairn: Frequently Asked Questions (FAQ)

Service page for the [Cairn](https://github.com/megaworld12345/Cairn) project. Supplements the main article: [Русский](#cairn-заметки) · [English](#cairn-notes) · [Español](#cairn-notas).

> **Sections:** [Installation](#installation) · [Vault and data](#vault-and-data) · [Editor](#editor) · [AI assistant](#ai-assistant) · [Privacy](#privacy) · [Troubleshooting](#troubleshooting) · [Development](#development)
>
> **Other pages:** [Main article](Cairn.md) · [Comparison with Obsidian](Cairn-vs-Obsidian.md) · [Extending Cairn](Cairn-extending.md)

## Installation

**Is there an installer?** No. Cairn runs from source: `git clone`, `python -m venv .venv`, `pip install -r requirements.txt`, `python main.py`. Optionally package a standalone binary via `build.py` (PyInstaller) into `dist/`.

**Which Python version?** 3.10 or newer.

**Why is math shown as plain text?** Full preview requires `PyQt6-WebEngine`. Install it (`pip install PyQt6-WebEngine`), restart Cairn, and wait for the status-bar message that preview is ready. Alternatively set Settings → Preview engine → `web`.

**Does it run on Wayland?** Yes, but if you hit windowing issues try `QT_QPA_PLATFORM=xcb python main.py`.

## Vault and data

**Where are notes stored?** In the vault folder you chose at first launch. By default Cairn creates `~/Cairn Vault`. Everything except `.cairn/` is plain `.md` and image files.

**What is inside `.cairn/`?** Only internal data: version history (`history/`), the search index, and service files. You can delete it — notes survive, but history and the index are lost and must be rebuilt.

**How do I sync across devices?** Any folder-based tool works: Git, Syncthing, Dropbox, iCloud, Nextcloud. Prefer excluding `.cairn/` from sync (or syncing it carefully) — version history is tied to local paths.

**How do I move a vault?** Copy the whole folder (including `.cairn/` if you want history), then open it via Switch vault (`Ctrl O`).

**What happens when I delete a note?** By default it goes to the system trash (configurable in Settings → General). Snapshots remain in `.cairn/history/` until cleared.

**Can I open a vault in Obsidian?** Yes, the format is compatible: Markdown, `[[Wiki links]]`, callouts, frontmatter. The reverse works too, but Obsidian-specific features (Dataview, Canvas) are not understood by Cairn.

## Editor

**Are nested lists supported?** Yes — Tab / Shift+Tab for indent, Enter continues the list automatically.

**How do I insert an image?** Copy it to the clipboard and paste — Cairn saves it into `attachments/` (configurable) and inserts a Markdown link.

**Is there link autocomplete?** Yes, typing `[[` shows a picker; `[[Note|alias]]` and `[[Note#heading]]` are supported. Ctrl+click follows a link, clicking an unresolved link creates the note.

**How do I create a template?** Put an `.md` file into the templates folder (Settings → Files & notes) and use `{{date}}`, `{{time}}`, `{{title}}`.

**Where are daily notes?** By default in `Journal/`, opened via `Ctrl D`; the folder is configurable.

## AI assistant

**Which providers are supported?** OpenAI, Anthropic, Gemini, Groq, OpenRouter, any OpenAI-compatible server, and local models via Ollama / LM Studio.

**How do I configure it?** Settings → AI assistant: pick a provider, paste the key, press Test connection. Local models need no key.

**What is "Search my notes"?** Local retrieval over the vault (SQLite FTS5); the best excerpts are sent as context, and the answer cites them as clickable `[[links]]`. It is keyword-based, not semantic.

**Can I quote an answer into a note?** Yes: Insert, Replace, Append, Copy, or Save as new note. Answers may contain LaTeX, matrices, and Mermaid, which render once inserted.

**Why is the answer cut off?** Check the provider's token limit and the "answer length" setting. Stop cancels generation; Regenerate restarts it.

## Privacy

**Where does my data go?** Only where you explicitly send a request. With a hosted provider, the request plus the context you enabled (current note, selection, retrieved excerpts) is sent to that provider. The switches above the input control this. Nothing is sent until you ask.

**Where is the API key stored?** In the app settings on this computer, unencrypted. Alternatively use environment variables (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, etc.) and leave the field empty.

**Does Cairn work offline?** Fully, if you use a local model (Ollama / LM Studio) or no AI at all. KaTeX and Mermaid rendering works offline from `vendor/`.

## Troubleshooting

**Where are the logs?** `~/.cairn/cairn.log` (Windows: `C:\Users\<you>\.cairn\cairn.log`).

**The full preview crashed.** Cairn switches to the basic preview on the next start and tells you so. On Windows, moving the project to a path without non-ASCII characters often helps.

**How do I reset settings?** Delete the `Cairn` key in the registry (`HKEY_CURRENT_USER\Software\Cairn`) or the equivalent `QSettings` file on your OS.

**I renamed a folder and links broke.** Known limitation: only `[[Note]]` links are rewritten, path-style `[[folder/Note]]` links are not.

**Theme did not apply.** Theme and preview engine changes take effect after a restart (or for notes opened afterwards).

## Development

**How do I run tests?** `python -m unittest discover -s tests` — no GUI needed.

**Where are screenshots?** `python tools/screenshot.py dark` (or `light`) renders the main views into `./shots`.

**How do I build a binary?** `pip install -r requirements-dev.txt`, then `python build.py`; output in `dist/`.

**Is there CI?** Yes, `.github/workflows/build.yml` runs tests and builds on Windows, macOS, and Linux.

**Where do I send PRs?** See `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` in the repository. MIT licensed.

---

# Cairn: preguntas frecuentes (FAQ)

Página de servicio del proyecto [Cairn](https://github.com/megaworld12345/Cairn). Complementa el artículo principal: [Русский](#cairn-заметки) · [English](#cairn-notes) · [Español](#cairn-notas).

> **Secciones:** [Instalación](#instalación) · [Bóveda y datos](#bóveda-y-datos) · [Editor](#editor) · [Asistente de IA](#asistente-de-ia) · [Privacidad](#privacidad) · [Solución de problemas](#solución-de-problemas) · [Desarrollo](#desarrollo)
>
> **Otras páginas:** [Artículo principal](Cairn.md) · [Comparación con Obsidian](Cairn-vs-Obsidian.md) · [Ampliar Cairn](Cairn-extending.md)

## Instalación

**¿Hay instalador?** No. Cairn se ejecuta desde el código fuente: `git clone`, `python -m venv .venv`, `pip install -r requirements.txt`, `python main.py`. Opcionalmente se empaqueta como binario autónomo con `build.py` (PyInstaller) en `dist/`.

**¿Qué versión de Python?** 3.10 o superior.

**¿Por qué las matemáticas se ven como texto plano?** La vista previa completa requiere `PyQt6-WebEngine`. Instálelo (`pip install PyQt6-WebEngine`), reinicie Cairn y espere el mensaje en la barra de estado. Alternativa: Settings → Preview engine → `web`.

**¿Funciona en Wayland?** Sí, pero si hay problemas de ventanas pruebe `QT_QPA_PLATFORM=xcb python main.py`.

## Bóveda y datos

**¿Dónde se guardan las notas?** En la carpeta-bóveda elegida en el primer inicio. Por defecto Cairn crea `~/Cairn Vault`. Todo excepto `.cairn/` son archivos `.md` e imágenes normales.

**¿Qué hay dentro de `.cairn/`?** Solo datos internos: historial de versiones (`history/`), índice de búsqueda y archivos de servicio. Puede borrarse: las notas sobreviven, pero se pierden el historial y el índice, que habrá que reconstruir.

**¿Cómo sincronizo entre dispositivos?** Cualquier herramienta basada en carpetas: Git, Syncthing, Dropbox, iCloud, Nextcloud. Conviene excluir `.cairn/` de la sincronización (o sincronizarlo con cuidado): el historial está ligado a rutas locales.

**¿Cómo muevo una bóveda?** Copie la carpeta completa (incluido `.cairn/` si quiere el historial) y ábrala con Switch vault (`Ctrl O`).

**¿Qué pasa al borrar una nota?** Por defecto va a la papelera del sistema (configurable en Settings → General). Las instantáneas permanecen en `.cairn/history/` hasta que se limpien.

**¿Puedo abrir una bóveda en Obsidian?** Sí, el formato es compatible: Markdown, `[[enlaces wiki]]`, callouts, frontmatter. Lo inverso también funciona, pero las funciones propias de Obsidian (Dataview, Canvas) no las entiende Cairn.

## Editor

**¿Se admiten listas anidadas?** Sí: Tab / Shift+Tab para sangría, Enter continúa la lista automáticamente.

**¿Cómo inserto una imagen?** Cópiela al portapapeles y péguela: Cairn la guarda en `attachments/` (configurable) e inserta un enlace Markdown.

**¿Hay autocompletado de enlaces?** Sí, al escribir `[[` aparece un selector; se admiten `[[Note|alias]]` y `[[Note#heading]]`. Ctrl+clic sigue un enlace, clic en un enlace no resuelto crea la nota.

**¿Cómo creo una plantilla?** Coloque un `.md` en la carpeta de plantillas (Settings → Files & notes) y use `{{date}}`, `{{time}}`, `{{title}}`.

**¿Dónde están las notas diarias?** Por defecto en `Journal/`, se abren con `Ctrl D`; la carpeta es configurable.

## Asistente de IA

**¿Qué proveedores admite?** OpenAI, Anthropic, Gemini, Groq, OpenRouter, cualquier servidor compatible con OpenAI y modelos locales vía Ollama / LM Studio.

**¿Cómo se configura?** Settings → AI assistant: elija proveedor, pegue la clave y pulse Test connection. Los modelos locales no necesitan clave.

**¿Qué es "Search my notes"?** Recuperación local sobre la bóveda (SQLite FTS5); los mejores fragmentos se envían como contexto y la respuesta los cita como `[[enlaces]]` clicables. Es por palabras clave, no semántica.

**¿Puedo citar una respuesta en una nota?** Sí: Insert, Replace, Append, Copy o Save as new note. Las respuestas pueden contener LaTeX, matrices y Mermaid, que se renderizan al insertarse.

**¿Por qué se corta la respuesta?** Revise el límite de tokens del proveedor y el ajuste "answer length". Stop cancela la generación; Regenerate la reinicia.

## Privacidad

**¿A dónde van mis datos?** Solo a donde usted envíe explícitamente una petición. Con un proveedor en la nube, se envía la petición más el contexto habilitado (nota actual, selección, fragmentos recuperados). Los interruptores sobre el campo de entrada lo controlan. No se envía nada hasta que usted pregunte.

**¿Dónde se guarda la clave API?** En los ajustes de la aplicación en este equipo, sin cifrar. Alternativamente use variables de entorno (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, etc.) y deje el campo vacío.

**¿Cairn funciona sin conexión?** Totalmente, si usa un modelo local (Ollama / LM Studio) o no usa IA. El renderizado de KaTeX y Mermaid funciona sin conexión desde `vendor/`.

## Solución de problemas

**¿Dónde están los registros?** `~/.cairn/cairn.log` (Windows: `C:\Users\<you>\.cairn\cairn.log`).

**La vista previa completa falló.** Cairn cambiará a la vista previa básica en el siguiente inicio y lo avisará. En Windows suele ayudar mover el proyecto a una ruta sin caracteres no ASCII.

**¿Cómo restablezco los ajustes?** Borre la clave `Cairn` del registro (`HKEY_CURRENT_USER\Software\Cairn`) o el archivo `QSettings` equivalente en su sistema.

**Renombré una carpeta y se rompieron los enlaces.** Limitación conocida: solo se reescriben los enlaces `[[Note]]`, no los de estilo ruta `[[folder/Note]]`.

**El tema no se aplicó.** Los cambios de tema y motor de vista previa se aplican tras reiniciar (o a las notas abiertas después).

## Desarrollo

**¿Cómo ejecuto las pruebas?** `python -m unittest discover -s tests` — sin GUI.

**¿Dónde están las capturas?** `python tools/screenshot.py dark` (o `light`) genera las vistas principales en `./shots`.

**¿Cómo compilo un binario?** `pip install -r requirements-dev.txt`, luego `python build.py`; salida en `dist/`.

**¿Hay CI?** Sí, `.github/workflows/build.yml` ejecuta pruebas y compila en Windows, macOS y Linux.

**¿Dónde envío PRs?** Consulte `CONTRIBUTING.md` y `CODE_OF_CONDUCT.md` en el repositorio. Licencia MIT.