# Changelog / История изменений

All notable changes to Noble Career UI Fix are documented here.  
В этом файле фиксируются значимые изменения Noble Career UI Fix.

Version labels use the `MAJOR.MINOR.PATCH` format with optional prerelease identifiers. Dates use `YYYY-MM-DD`.  
Версии указываются в формате `MAJOR.MINOR.PATCH` с необязательным идентификатором предварительного релиза. Даты — `ГГГГ-ММ-ДД`.

## [Unreleased] / [В разработке]

- No further code changes recorded.
- Перед публичным релизом: зафиксировать точные версии игры и MCCC, проверить пакет релиза и желательно получить результаты независимого тестирования.
- Before public release: record the exact game and MCCC versions, verify the release package, and ideally obtain independent test results.

## [1.0.0-rc.1] — 2026-12-10

Release candidate based on the successful alpha test. No additional code changes are recorded for this milestone.  
Кандидат на релиз на основе успешного тестирования альфа-версии. Дополнительные изменения кода для этого этапа не зафиксированы.

### Verified / Проверено

- All nine follow-up in-game checks passed: card expansion/collapse, vertical scrolling, resizing, switching between spouses, switching to Sims without noble titles, other tested career types, save/reload, MCCC compatibility and mod removal.
- Confirmed the fix retained the Surgeon career and the noble title together in the Career panel on the test configuration.
- Documentation prepared in English and Russian.

- Пройдены все девять дополнительных игровых проверок: сворачивание и раскрытие карточек, вертикальная прокрутка, изменение высоты панели, переключение между супругами, переключение на персонажей без титулов, проверенные другие типы карьер, сохранение и загрузка, совместимость с MCCC и удаление мода.
- Подтверждено одновременное отображение карьеры хирурга и дворянского титула в тестовой конфигурации.
- Подготовлена документация на английском и русском языках.

### Known limitations / Известные ограничения

- Tested on one reported game configuration; exact game and MCCC versions were not recorded. Other UI overrides and future game patches may conflict.
- Проверено на одной игровой конфигурации; точные версии игры и MCCC не зафиксированы. Возможны конфликты с другими переопределениями интерфейса и будущими обновлениями игры.

## [0.1.0-alpha] — 2026-12-10

### Fixed / Исправлено

- Regular career cards shifting outside the visible Career panel when a noble title is acquired through marriage.
- Replaced automatic career-card layout with a single-column grid by passing `new GridLayout(false, true, 1)` to `InitializeScrollList()` in `SimInfoCareerPanelMain.Initialize()`.
- Initial in-game verification succeeded with a level 9 Doctor (Surgeon) and a noble title through marriage. The displayed promotion-task progress remained 2/5.

- Исправлено смещение карточки обычной профессии за пределы панели карьеры при получении дворянского титула через брак.
- Автоматическая компоновка карточек заменена одноколоночной: в вызов `InitializeScrollList()` метода `SimInfoCareerPanelMain.Initialize()` передан аргумент `new GridLayout(false, true, 1)`.
- Первый игровой тест успешно пройден на персонаже с карьерой врача 9-го уровня (хирург) и титулом через брак. Отображаемый прогресс задания для повышения сохранился на уровне 2/5.

## [0.0.1] — 2026-12-10

Internal research milestone; no playable release.  
Внутренний исследовательский этап; игровая версия не выпускалась.

### Research / Исследование

- Reproduced the broken Career panel and established its connection with a spouse's noble career.
- Extracted and investigated the Career panel's Scaleform GFx resource and its ActionScript classes.
- Identified the virtual noble-title card, career data feed, panel controller and grid-layout initialization as relevant components.
- Selected a localized UI-layout change rather than removing the title or modifying career data.

- Воспроизведена ошибка панели карьеры и установлена её связь с карьерой аристократа у супруга.
- Извлечён и исследован ресурс Scaleform GFx панели карьеры и его классы ActionScript.
- Определены ключевые компоненты: карточка виртуального дворянского титула, источник данных карьер, контроллер панели и инициализация сетки.
- Выбран локальный способ исправления компоновки без удаления титула или изменения карьерных данных.
