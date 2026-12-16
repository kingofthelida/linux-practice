# Learning Progress — Python Backend

## Общая информация

- **Цель:** Junior Python Backend Developer.
- **Формат:** гибридное обучение (курсы + наставничество ChatGPT).
- **Язык материалов:** русский и английский.
- **Окружение:** Windows 11 + WSL2 Ubuntu + VS Code.
- **Основной язык:** Python.
- **GitHub:** https://github.com/kingofthelida/linux-practice

## Текущий статус

- **Активный этап:** Этап 1 — инструменты разработчика и Linux.
- **Пройдено:** базовые команды Linux, права доступа, пользователи, процессы, управление фоновыми задачами, SSH и SSH-аутентификация GitHub.
- **Следующий шаг:** Python virtual environments (venv), затем продолжить Git (ветки, pull/merge) и перейти к систематическому Python Core.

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
- [ ] Систематическое изучение Python Core.
- [ ] Виртуальные окружения (venv).

## Текущие проекты

### linux-practice

Репозиторий для изучения Linux, Bash, Git и основ Python.

GitHub: https://github.com/kingofthelida/linux-practice

## Последняя контрольная точка

**Дата:** 16.12.2026

Завершена практика по управлению процессами Linux: top, ps, grep, фоновые задачи, jobs, fg, bg, Ctrl+C, Ctrl+Z и kill. Настроен SSH-доступ к GitHub с ключом ed25519. Git remote переключён на SSH; ssh-аутентификация и git push проверены успешно.

## Следующий шаг

Изучить Python virtual environments: создать venv в проекте, активировать и деактивировать его, установить пакет через pip и разобраться, зачем зависимости изолируют для каждого проекта.

## Правила ведения прогресса

- Отмечать тему как завершённую только после практической проверки.
- Записывать ошибки и сложные моменты.
- Обновлять этот файл после каждого значимого занятия.
- При переходе в новый чат использовать ROADMAP.md и PROGRESS.md для восстановления контекста.
