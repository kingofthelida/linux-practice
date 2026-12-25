# Learning Progress — Python Backend

## Общая информация

- **Цель:** Junior Python Backend Developer.
- **Формат:** гибридное обучение (курсы + наставничество ChatGPT).
- **Язык материалов:** русский и английский.
- **Окружение:** Windows 11 + WSL2 Ubuntu + VS Code.
- **Основной язык:** Python.
- **GitHub:** https://github.com/kingofthelida/linux-practice

## Текущий статус

- **Активный этап:** Этап 2 — Python Core.
- **Пройдено:** базовые команды Linux, права доступа, пользователи, процессы, управление фоновыми задачами, SSH, Git/GitHub, виртуальные окружения Python, переменные и базовые типы данных, input(), print(), f-строки и преобразование типов.
- **Следующий шаг:** арифметические операторы и работа с выражениями в Python, затем условия и циклы.

## Установленное окружение

- [x] WSL2.
- [x] Ubuntu.
- [x] VS Code + WSL Extension.
- [x] Python 3.14.4.
- [x] pip 25.1.1.
- [x] Git 2.53.0.
- [x] GitHub-репозиторий.
- [x] Настроена идентификация Git.
- [x] Remote origin настроен на SSH.
- [x] Сгенерирована пара SSH-ключей ed25519.
- [x] Публичный SSH-ключ добавлен в GitHub.
- [x] Успешная проверка SSH: ssh -T git@github.com.
- [x] Успешный git push по SSH.

## Изученные темы

### Linux и Bash

- [x] pwd, ls, cd.
- [x] mkdir, touch, cat.
- [x] head, find, grep.
- [x] echo, перенаправление > и >>.
- [x] wc.
- [x] Файловые права: r, w, x.
- [x] chmod +x и chmod 755.
- [x] Shebang и прямой запуск Python-файла.
- [x] whoami, id.
- [x] sudo и root.
- [x] ps и ps aux.
- [x] top — просмотр загрузки CPU и памяти.
- [x] Конвейеры (|) и фильтрация через grep.
- [x] Фоновые задачи: &, jobs, fg, bg.
- [x] Приостановка через Ctrl+Z и прерывание через Ctrl+C.
- [x] Завершение процесса через kill PID и kill %job.

### SSH

- [x] Проверка SSH-клиента через ssh -V.
- [x] Генерация ключей ed25519.
- [x] Разница между приватным и публичным ключом.
- [x] Добавление публичного ключа в GitHub.
- [x] Проверка подключения ssh -T git@github.com.
- [x] Переключение Git remote с HTTPS на SSH.
- [x] Проверка git push через SSH.

### Git и GitHub

- [x] git init.
- [x] git status.
- [x] git add.
- [x] git commit.
- [x] git log.
- [x] git remote.
- [x] git push.
- [ ] Ветки и merge.
- [ ] Конфликты слияния.
- [ ] git pull и работа с удалёнными изменениями.

### Python

- [x] Создан первый Python-файл.
- [x] input(), print().
- [x] f-строки.
- [x] Переменные и базовые типы: str, int, float, bool.
- [x] type() для проверки типа.
- [x] input() и print().
- [x] f-строки.
- [x] Преобразование типов: int(), float(), str().
- [x] Создание и активация venv.
- [x] Установка и импорт requests через pip внутри venv.
- [x] .gitignore для .venv/, __pycache__/, *.py[cod] и .env.
- [ ] Арифметические операторы и выражения.
- [ ] Систематическое изучение Python Core.

## Текущие проекты

### linux-practice

Репозиторий для изучения Linux, Bash, Git и основ Python.

GitHub: https://github.com/kingofthelida/linux-practice

## Последняя контрольная точка

**Дата:** 26.12.2026

Завершены настройка Python virtual environment и первые упражнения Python Core. Создана и активирована `.venv`, проверены пути `python` и `pip`, установлен `requests` и проверен импорт. Добавлен `.gitignore`, исключающий виртуальное окружение и служебные файлы Python; изменения отправлены на GitHub. В Python изучены переменные, типы `str`, `int`, `float`, `bool`, функция `type()`, `input()`, `print()`, f-строки и преобразование типов. Написаны `variables.py` и `user_info.py`.

## Следующий шаг

Изучить арифметические операторы и выражения Python, затем перейти к условиям.

## Правила ведения прогресса

- Отмечать тему как завершённую только после практической проверки.
- Записывать ошибки и сложные моменты.
- Обновлять этот файл после каждого значимого занятия.
- При переходе в новый чат использовать ROADMAP.md и PROGRESS.md для восстановления контекста.
