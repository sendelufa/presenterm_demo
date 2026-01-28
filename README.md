# presenterm

Инструмент для показа слайдов прямо в терминале из обычного Markdown.
Поддерживает темы, переходы, экспорт в PDF/HTML и рендеринг кода/диаграмм,
поэтому достаточно хранить презентацию в репозитории и запускать одной командой.

## Быстрый запуск
- Обычное воспроизведение: `presenterm p.md`
- Автовыполнение блоков `+exec_replace` (генерация кода/результатов на лету): `presenterm -X p.md`
- Запуск с пользовательским конфигом (пример — `config.yaml` в корне): `presenterm -c config.yaml -X p.md`
- Генерация PDF `presenterm --export-pdf -X p.md`

> Замените `p.md` на путь к своей презентации. Флаг `-p` включает «режим докладчика», если нужна панель управления.

## Зависимости для примеров в `p.md`
- Mermaid-диаграммы (`mermaid +render`): требуется установленный `@mermaid-js/mermaid-cli` (утилита `mmdc`). [Установить](https://github.com/mermaid-js/mermaid-cli)
- Формулы LaTeX и Typst (`latex +render` и `typst +render`): нужен `typst`; для LaTeX дополнительно требуется `pandoc`, который переводит LaTeX в Typst перед рендерингом.[Установить LaTeX](https://www.latex-project.org/get/) | [Установить typst](https://typst.app/)
- QR-код из shell-блока (`qrencode -t utf8i | lolcat -f`): установите `qrencode`; `lolcat` опционален для цветного вывода.

## Конфигурация
Файл `config.yaml` задает тему, протокол вывода изображений, параметры переходов и масштабирование рендера (например, `typst.ppi`, `mermaid.scale`). Запускайте с ключом `-c config.yaml`, чтобы применять эти значения ко всем презентациям.

## Полезные ссылки
- Документация: https://github.com/mfontanini/presenterm
- Видео с демонстрацией написания этой презентации: https://youtu.be/-JUd4Kc8fto
