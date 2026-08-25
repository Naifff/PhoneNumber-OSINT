# PhoneNumber-OSINT → Java: анализ и план миграции

## 1. Что представляет собой проект сейчас

Один файл `phonenumber_osint.py` (~250 строк), две зависимости (`colorama`, `phonenumbers`),
интерактивное меню в терминале с 7 пунктами:

| # | Функция | Что реально делает |
|---|---------|--------------------|
| 1 | Basic info | `phonenumbers.parse` + `geocoder` + `timezone` |
| 2 | ISP | `carrier.name_for_number` |
| 3 | Extract numbers | `PhoneNumberMatcher` по файлу или по тексту, дозапись в `.txt` |
| 4 | Validator | `is_valid_number` |
| 5 | Update | `rm -rf` + `git clone` через `os.system` |
| 6 | WhatsApp group | `os.system("https://...")` — не работает как команда |
| 7 | Exit | то же самое |

То есть весь «OSINT» — это офлайн-метаданные из библиотеки libphonenumber
(страна, оператор на момент выдачи номера, таймзона, валидность). Сетевых запросов нет.

## 2. Состояние кода — критично

- **Файл не запускается вообще.** В строку `import phonenumbers` вклеен телефонный
  номер: `import phonenumbers 1-574-514-0672` → `SyntaxError` на старте.
  Тот же мусор вклеен в пункты меню (коммит `2449035` «Add phone number to menu options»).
  Проверено: `python3 -c "import ast; ast.parse(...)"` падает.
- Файл `0401979040` в корне — это шаблон `SECURITY.md` с незаполненными
  плейсхолдерами GitHub, переименованный в телефонный номер.
- `try/except ModuleNotFoundError` вокруг импорта бессмыслен — синтаксическая ошибка
  возникает до выполнения.
- Голые `except:` глотают всё, включая `KeyboardInterrupt`.
- Рекурсия вместо цикла: `loop()` вызывает себя при каждой ошибке ввода → рост стека.
- Пункт 3: файл открывается и не закрывается; `.txt` открывается заново на **каждый**
  найденный номер; сообщение «File has been saved» печатается внутри цикла;
  проверка `if "+" not in country_code[0]` падает с `IndexError` на пустом вводе;
  `len(str(extracting)) == 0` никогда не истинно, если совпадений не было
  (`extracting` остаётся `""` — на самом деле условие «работает» случайно,
  но при непустом результате логика проверки страны уже сломана).
- `os.system("clear")` — Windows не поддерживается; вызовы `os.system` с URL —
  просто «command not found».
- Пункт 5 «Update» делает `rm -rf $HOME/PhoneNumber-OSINT` — удаление директории
  пользователя без подтверждения. В Java-версии этого пункта быть не должно.
- Нет тестов, нет CI, нет пиннинга версий (`requirements.txt` без версий),
  нет лицензионного заголовка в коде, вся конфигурация захардкожена.

## 3. Что изменилось в технологиях за ~4 года

**Python-сторона (что стало неактуальным):**
- `colorama` для цветов больше не нужен как костыль: Windows 10+ сам понимает ANSI,
  а в экосистеме давно стандарт — `rich`/`textual`.
- Голый `input()`-цикл вытеснен `typer`/`click` + `rich`; интерактивное меню в 2026-м
  считается антипаттерном для CLI — ждут флаги и pipe-friendly вывод (`--json`).
- `os.system` вытеснен `subprocess`; самообновление через `git clone` — `pipx`/`uv`.
- `requirements.txt` без версий → `pyproject.toml` + lock-файл (`uv`, `poetry`).

**Java-сторона (что появилось и делает переписывание осмысленным):**
- **Java 21 LTS** (и 25 LTS уже вышла): records, sealed interfaces, pattern matching
  для `switch`, text blocks, virtual threads. Меню на `switch` по sealed-типу читается
  в разы лучше цепочки `elif`.
- **libphonenumber** — Java здесь *первоисточник*: Python-порт всегда отстаёт.
  Geocoder/carrier/timezone доступны как отдельные артефакты.
- **picocli** — де-факто стандарт CLI на JVM: субкоманды, автодополнение, `--help`,
  и он же умеет интерактивный режим.
- **GraalVM native-image** — можно собрать один бинарник без JVM,
  старт ~20 мс. Это закрывает главный аргумент «Java тяжёлая для CLI-тулзы».
- **jbang / Maven wrapper** — запуск без установленного Maven.
- **JUnit 5 + AssertJ**, **GitHub Actions** с matrix-сборкой — то, чего в проекте нет совсем.
- SLF4J 2 / Logback вместо `print`.
- Jackson для `--json`-вывода, чтобы тулза встраивалась в пайплайны.

## 4. Целевая архитектура

```
phonenumber-osint/
├── pom.xml                    (Java 21, maven-wrapper)
├── src/main/java/io/github/osint/phone/
│   ├── Main.java                      picocli entrypoint
│   ├── cli/
│   │   ├── LookupCommand.java         замена пунктов 1,2,4 (--json | --pretty)
│   │   ├── ExtractCommand.java        замена пункта 3 (файл/stdin → stdout/файл)
│   │   └── InteractiveCommand.java    опциональное меню для совместимости с UX
│   ├── core/
│   │   ├── PhoneLookupService.java    единственное место, где живёт libphonenumber
│   │   ├── NumberExtractor.java       PhoneNumberMatcher + стрим по файлу
│   │   └── model/PhoneReport.java     record(raw, e164, valid, region, carrier, timeZones, type)
│   └── output/
│       ├── JsonRenderer.java          Jackson
│       └── TextRenderer.java          ANSI, отключается по --no-color / NO_COLOR
└── src/test/java/...                  JUnit 5
```

Ключевые решения:
- **Ядро без ввода-вывода.** `PhoneLookupService` принимает строку и регион, возвращает
  `PhoneReport` — тестируется без терминала. В Python вся логика была вперемешку с `print`.
- **CLI-first, меню — опция.** `phone-osint lookup +2349052863644 --json`
  вместо семи пунктов. `interactive` остаётся, чтобы не терять старую аудиторию (Termux).
- **Пункты 5 и 6 не переносятся.** Самообновление через `rm -rf` — это дефект
  безопасности, а не фича; ссылка на WhatsApp-группу и GitHub автора уезжает в README.
- Батч-режим: `phone-osint lookup --file numbers.txt` через virtual threads —
  geocoder-lookup'ы независимы.

## 5. План работ по этапам

| Этап | Объём | Содержание |
|------|-------|-----------|
| 0. Зафиксировать поведение | 0.5 дн | Починить Python-файл ровно настолько, чтобы снять эталонный вывод по набору тестовых номеров (RU, NG, US, невалидный, короткий). Это golden-файлы для Java-тестов. |
| 1. Скелет Maven | 0.5 дн | `pom.xml`, Java 21, maven-wrapper, зависимости: libphonenumber, geocoder, carrier, prefixmapper, picocli, Jackson, JUnit 5. `.gitignore` для `target/`. |
| 2. Ядро | 1 дн | `PhoneReport` (record), `PhoneLookupService`, `NumberExtractor`. Юнит-тесты против golden-файлов из этапа 0. |
| 3. CLI | 1 дн | picocli: `lookup`, `extract`, `interactive`. Рендереры text/json. Корректные exit-коды (0 — ок, 1 — невалидный номер, 2 — ошибка ввода). |
| 4. Интерактивный режим | 0.5 дн | Меню на `switch` по sealed `MenuAction`, цикл (`while`, не рекурсия), обработка Ctrl-D/Ctrl-C. |
| 5. CI + дистрибуция | 1 дн | GitHub Actions: build + test на JDK 21/25. `maven-shade-plugin` → fat jar. Профиль GraalVM native-image для Linux/macOS/Windows, артефакты в Release. |
| 6. Документация и чистка | 0.5 дн | Переписать README (установка через jar/native/jbang, Termux — `pkg install openjdk-21`), настоящий `SECURITY.md` вместо файла `0401979040`, дисклеймер вынести в `--help`. Удалить `phonenumber_osint.py` или оставить в `legacy/` с пометкой. |

Итого ≈ 5 человеко-дней.

## 6. Риски и открытые вопросы

- **Termux.** Главная аудитория проекта — Android/Termux. JVM там есть
  (`pkg install openjdk-21`), но это ~200 МБ против нескольких МБ у Python.
  GraalVM native-image под aarch64-Android собирается нетривиально.
  Это самый весомый контраргумент к миграции — стоит решить до этапа 1.
- **Юридическая рамка.** Тулза позиционируется как OSINT по чужим номерам.
  Дисклеймер «for educational purposes» ничего не значит; в README стоит явно
  написать, что данные — офлайн-метаданные libphonenumber (страна/оператор/таймзона),
  а не поиск владельца, чтобы не создавать ложных ожиданий.
- **Вклеенный номер `1-574-514-0672`** по всему коду и файл `0401979040`
  выглядят как чужие персональные данные, попавшие в репозиторий. Их надо убрать
  из рабочего дерева при миграции (история — отдельный вопрос к владельцу репозитория).
- Данные carrier — это оператор на момент *выдачи* номера; после MNP (переносимости)
  они врут. В выводе это стоит пометить явно.

## 7. Альтернатива, которую стоит взвесить

Если цель — «сделать проект живым», а не «сделать его на Java»: тот же объём работ
(≈5 дней) на Python 3.12 + `typer` + `rich` + `pyproject.toml` + тесты + CI
даёт рабочий инструмент, сохраняет Termux-аудиторию и не требует JVM.
Java выигрывает, если планируется встраивание в JVM-сервисы, батч-обработка
больших объёмов или распространение одним бинарником через GraalVM.
