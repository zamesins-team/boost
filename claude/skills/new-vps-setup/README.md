# 🛡️ New VPS Setup — Claude Code skill

> Пошаговая настройка и hardening свежего Ubuntu VPS под прод — для тех, кто делает это впервые.
> Step-by-step setup & hardening of a fresh Ubuntu VPS for production — beginner-friendly.

## 🇷🇺 Русский

Доводит чистый Ubuntu VPS до боевого состояния так, чтобы дальше он **обслуживал себя сам**:
безопасные дефолты, автообновления, бэкапы с проверкой восстановления. Опыт администрирования не нужен.

**Что делает:** отдельный sudo-пользователь (без NOPASSWD), вход по SSH-ключу с отключением
пароля, fail2ban, UFW, автообновления безопасности, опционально Docker и nginx + HTTPS
(Let's Encrypt), автобэкапы restic в offsite с обязательным учебным восстановлением,
мониторинг и регламент обслуживания.

**Сервер:** Ubuntu 22.04 / 24.04 LTS. **Локальная машина — любая** (Linux / macOS / Windows).

### Установка

```bash
git clone https://github.com/zamesins-team/boost.git /tmp/boost
cp -r /tmp/boost/claude/skills/new-vps-setup ~/.claude/skills/new-vps-setup
# или кросс-runtime путь (Codex / Copilot / Gemini):
cp -r /tmp/boost/claude/skills/new-vps-setup ~/.agents/skills/new-vps-setup
```

Перезапусти сессию агента и попроси: «Помоги настроить новый Ubuntu VPS под продакшн».
Полная инструкция — в [`SKILL.md`](SKILL.md) и [`references/backups.md`](references/backups.md).

> Для Codex есть готовый плагин: `codex plugin add new-vps-setup@boost` (см. [codex/plugins/new-vps-setup](../../../codex/plugins/new-vps-setup)).

### ⚠️ Важно

Скилл выполняет команды, которые могут **отрезать SSH** (hardening). Заранее убедись, что у
провайдера есть консоль/VNC, и сначала потренируйся на «одноразовом» VPS.

---

## 🇬🇧 English

Turns a fresh Ubuntu VPS into a production-ready server that **maintains itself**: safe defaults,
automatic updates, backups with a restore drill. No sysadmin experience required.

**What it does:** a non-root sudo user (no NOPASSWD), SSH key login with password auth disabled,
fail2ban, UFW, automatic security updates, optional Docker and nginx + HTTPS (Let's Encrypt),
automated restic offsite backups with a mandatory restore drill, monitoring, and a maintenance routine.

**Server:** Ubuntu 22.04 / 24.04 LTS. **Local machine:** any (Linux / macOS / Windows).

### Install

```bash
git clone https://github.com/zamesins-team/boost.git /tmp/boost
cp -r /tmp/boost/claude/skills/new-vps-setup ~/.claude/skills/new-vps-setup
# or the cross-runtime path (Codex / Copilot / Gemini):
cp -r /tmp/boost/claude/skills/new-vps-setup ~/.agents/skills/new-vps-setup
```

Restart the agent session and ask it to set up your VPS. Full walkthrough is in
[`SKILL.md`](SKILL.md) and [`references/backups.md`](references/backups.md).

> For Codex there is a ready plugin: `codex plugin add new-vps-setup@boost` (see [codex/plugins/new-vps-setup](../../../codex/plugins/new-vps-setup)).

### ⚠️ Heads-up

This skill runs hardening commands that can **lock you out of SSH**. Make sure your provider's
console/VNC is available first, and try it on a throwaway VPS before a real one.

---

License: MIT · Derived from the `ubuntu-server-admin` skill · Source: https://github.com/igor-batrakov/new-vps-setup
