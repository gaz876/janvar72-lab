# Журнал тестов (UTC)

Дата: 2026-12-06. Источник: GitHub Actions, журналы и состояние workflow. Все тесты относятся к автоматизации на Windows, не к проверке работы двигателя.

| Запуск | Результат | Подтверждённое наблюдение |
|---|---|---|
| [GUI #1](https://github.com/gaz876/janvar72-lab/actions/runs/47589002714) | FAIL | Первоначальный тест завершился ошибкой. |
| [GUI #2](https://github.com/gaz876/janvar72-lab/actions/runs/47589120138) | FAIL | Windows Server 2025, Interactive=True, Session=2; Add-Type не поддерживает CompilerOptions в Windows PowerShell. |
| [GUI #3](https://github.com/gaz876/janvar72-lab/actions/runs/47589240171) | PASS | Автоматический push-запуск после исправления компиляции. |
| [GUI #4](https://github.com/gaz876/janvar72-lab/actions/runs/47589309059) | PASS | x86 GUI, HWND, имя окна через UI Automation. |
| [CTP #1](https://github.com/gaz876/janvar72-lab/actions/runs/47590555636) | FAIL | Secret доступен; загрузка Release asset HTTP 404. |
| [CTP #2](https://github.com/gaz876/janvar72-lab/actions/runs/47591035717) | PASS | ZIP найден и проверен; CTP запущен, окно TApplication. |
| [CTP #3](https://github.com/gaz876/janvar72-lab/actions/runs/47591236009) | PASS | Видимое TMForm ChipTuningPRO ver.3.21, TToolBar и TStatusBar. |
| [CTP #5](https://github.com/gaz876/janvar72-lab/actions/runs/47591493790) | FAIL | Повреждён YAML в выражении выбора меню, jobs отсутствуют. |
| [CTP #6](https://github.com/gaz876/janvar72-lab/actions/runs/47591528169) | FAIL | CTP работает; скрипт искал исходное имя ММК вместо mmk-siemens.bin. |
| [CTP #7](https://github.com/gaz876/janvar72-lab/actions/runs/47591678592) | FAIL | Диалог Open найден; UIA не нашёл поле имени файла. |
| [CTP #8](https://github.com/gaz876/janvar72-lab/actions/runs/47591784637) | PASS (ограниченный) | Имена обоих BIN появились в заголовке, хеши не изменились; диалоги выбора ПО оставались открытыми. Не считать карты загруженными. |
| [CTP #9](https://github.com/gaz876/janvar72-lab/actions/runs/47592040276) | FAIL (частичный успех) | 22 карты прочитаны; ESA: выбрана j7esa_v0.4.9, диалог закрыт, TTreeView видим, хеш неизменен. MMK: пункт do существует, но не распознан фильтром. ACP=1252. |

| [CTP #10](https://github.com/gaz876/janvar72-lab/actions/runs/47592706640) | FAIL | CTP запущен; компиляция Win32-помощника прервана CS0266 (int → uint в условном выражении). Исправлено в 6b0bff9. |

| [CTP #11](https://github.com/gaz876/janvar72-lab/actions/runs/47592762270) | PASS | ММК: 478/478 узлов; ESA: 506/506; непустые подписи всех узлов, 0 ошибок чтения, 0 подписей с вопросительными знаками, оба BIN неизменны. |

| [CTP #12](https://github.com/gaz876/janvar72-lab/actions/runs/47593045395) | CANCELLED (8 min) | CP1251: 476/503 подписей с кириллицей, оба дерева без ошибок. По одному кандидату пускового УОЗ в каждой прошивке. ММК: виден TEditChart; ESA: зависание после поиска кандидата, до завершения UI-проверки. Числа не извлечены. |

| [CTP #13](https://github.com/gaz876/janvar72-lab/actions/runs/47595766745) | FAIL (частичный успех) | ММК: выбор пускового УОЗ и TEditChart PASS. ESA: SelectItem timeout Win32=1460 после 4 с; видимый #32770. Оба дерева прочитаны, хеши до выбора совпадают. Текст модального сообщения не установлен. |

| [CTP #14](https://github.com/gaz876/janvar72-lab/actions/runs/47596080914) | FAIL (частичный успех) | ММК: пусковой УОЗ открыт. ESA: пусковой УОЗ и тарировка ДТВ, SelectItem Win32=1460, модальный диалог классифицирован как access_violation. Все проверенные BIN неизменны. |

## Последняя подтверждённая точка

Коммит автоматизации: 6b0bff9e853dd93d40b0f955f22abe8d6a7360d8, CTP #11 PASS. Оба дерева полностью обойдены. ANSI-подписи с байтами >=128: ММК 476, ESA 503; CP1251 декодирование ещё проверяется.

Пункт MMK: Map[3]: do. Пункт ESA: Map[18]: j7esa_v0.4.9. Индексы справочные, не зашивать их в код.

Не подтверждены: числовые значения через CTP, семантика декодированных подписей, соответствие всех карт фактическим версиям ПО, контрольные суммы изменённых прошивок, работоспособность RAM/HSP на автомобиле.

## Шаблон последующих записей

Дата UTC, коммит, run/job URL, цель, PASS/FAIL, фактически проверенные критерии, причина сбоя, изменения оригиналов, следующий шаг. Не заменять результаты предположениями.
