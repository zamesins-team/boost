<div align="center">

# New VPS Setup · Claude Code

**Настройка и hardening свежего Ubuntu VPS под прод — для новичка**

<sub>Setup &amp; hardening of a fresh Ubuntu VPS for production — beginner-friendly</sub>

</div>

---

Доводит чистый Ubuntu VPS до боевого состояния так, чтобы дальше он обслуживал себя
сам: безопасные дефолты, автообновления, бэкапы с проверкой восстановления. Опыт
администрирования не нужен.

<sub>Turns a fresh Ubuntu VPS into a production-ready server that maintains itself: safe
defaults, auto-updates, backups with a restore drill. No sysadmin experience needed.</sub>

**Внутри · Inside** — SSH-ключи и отключение пароля, fail2ban, UFW, автообновления
безопасности, опц. Docker и nginx + HTTPS, автобэкапы restic в offsite с учебным
восстановлением, мониторинг, регламент обслуживания.

<sub>SSH keys & no password login, fail2ban, UFW, automatic security updates, optional
Docker & nginx + HTTPS, restic offsite backups with a restore drill, monitoring, upkeep.</sub>

<sub>**Сервер · Server:** Ubuntu 22.04 / 24.04 LTS · **Локальная машина · Local machine:** любая / any (Linux · macOS · Windows)</sub>

### Установка · Install

```bash
git clone https://github.com/zamesins-team/boost.git /tmp/boost
cp -r /tmp/boost/claude/skills/new-vps-setup ~/.claude/skills/new-vps-setup
# кросс-runtime / cross-runtime (Codex · Copilot · Gemini):
cp -r /tmp/boost/claude/skills/new-vps-setup ~/.agents/skills/new-vps-setup
```

Перезапусти агента и попроси настроить сервер. Полный разбор — в [`SKILL.md`](SKILL.md)
и [`references/backups.md`](references/backups.md).

<sub>Restart the agent and ask it to set up your VPS. Full walkthrough in those files.</sub>

<sub>Для Codex есть готовый плагин: `codex plugin add new-vps-setup@boost` — см. [codex/plugins/new-vps-setup](../../../codex/plugins/new-vps-setup).</sub>

### ⚠️ Важно · Heads-up

Скилл выполняет hardening-команды, которые могут **отрезать SSH**. Держи под рукой
консоль/VNC провайдера и сначала прогони на «одноразовом» VPS.

<sub>This skill runs hardening that can **lock you out of SSH**. Keep your provider's
console/VNC handy and try it on a throwaway VPS first.</sub>

---

<div align="center"><sub>

**MIT** · Derived from <code>ubuntu-server-admin</code> · Source: [github.com/igor-batrakov/new-vps-setup](https://github.com/igor-batrakov/new-vps-setup)

</sub></div>
