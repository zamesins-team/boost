# 🛡️ New VPS Setup — Codex plugin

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
codex plugin marketplace add https://github.com/zamesins-team/boost.git
codex plugin add new-vps-setup@boost
```

Перезапусти Codex и используй:

```text
Use $new-vps-setup to set up and harden a new Ubuntu VPS for production.
```

> Для Claude Code тот же скилл лежит в [`claude/skills/new-vps-setup`](../../../claude/skills/new-vps-setup).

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
codex plugin marketplace add https://github.com/zamesins-team/boost.git
codex plugin add new-vps-setup@boost
```

Restart Codex, then:

```text
Use $new-vps-setup to set up and harden a new Ubuntu VPS for production.
```

> For Claude Code the same skill lives in [`claude/skills/new-vps-setup`](../../../claude/skills/new-vps-setup).

### ⚠️ Heads-up

This skill runs hardening commands that can **lock you out of SSH**. Make sure your provider's
console/VNC is available first, and try it on a throwaway VPS before a real one.

---

License: MIT · Derived from the `ubuntu-server-admin` skill · Source: https://github.com/igor-batrakov/new-vps-setup
