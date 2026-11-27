# AGENTS.md

Инструкции для агента по этому репозиторию.

## Окружение (прочитать первым)

- **Docker НЕ локальный.** Docker Desktop на Windows не используется (остановлен/сломан).
- Docker работает **внутри VM VirtualBox**:
  - VM: host `kali` = `192.168.1.51`, `Kali GNU/Linux Rolling 2026.1` (VirtualBox guest, группа `vboxsf`).
  - Docker на VM: `docker.io` 28.5.2 (+ buildx, containerd), служба `docker` активна.
  - Пользователь `kali` входит в группу `docker`; `sudo` требует пароль (NOPASSWD не настроен).
- SSH-доступ: `ssh kali@kali`, ключ `C:\Users\lega\.ssh\opencode_vm`.
- Локальные детали и доступы: `DEPLOY.local.md` (в `.gitignore`, не коммитится).

## Как выполнять docker-команды

Docker-команды запускать **на VM через SSH**. Пример (через Git bash, чтобы PowerShell 5.1
не портил кавычки в аргументах нативных программ):

```powershell
& "C:\Program Files\Git\usr\bin\bash.exe" -lc "ssh -i /c/Users/lega/.ssh/opencode_vm kali@kali 'docker ps'"
```

Правила кавычек при вызове:
- внешняя PowerShell-строка — в **двойных** кавычках;
- удалённая команда — в **одинарных**; не встраивать внутрь двойные кавычки;
- избегать `|` внутри аргументов (`grep -e A -e B` вместо `grep "A|B"`).

## Что это за проект

Репозиторий `legavaz/docker-1c-server` (публичный): сервер 1С:Предприятие 8.3.27.2342 в Docker
с подключением информационных баз к PostgreSQL.

| Путь | Что это |
|---|---|
| `1c-server/` | Dockerfile, entrypoint, `run.sh`, `docker-compose.yml`, SQL-скрипты для PostgreSQL |

Проверка кода 1С (BSL) — отдельный репозиторий `legavaz/1c-bsl-check`
(движок BSL, HTTP-сервис с журналом и `/ui`, MCP-инструмент).

