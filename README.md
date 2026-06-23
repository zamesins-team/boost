<div align="center">

# Boost

**Переиспользуемые ассеты для разработки с ИИ-агентами**

<sub>Reusable assets for AI-assisted development</sub>

<sub>plugins · skills · workflows · agents · templates</sub>

</div>

<br>

<div align="center"><sub>Один каталог, не привязанный к рантайму. Платформенные пакеты — в папке своей платформы, <code>catalog.json</code> — портативный индекс.</sub></div>

---

### Каталог · Catalog

| Элемент | Описание | Docs |
|---------|----------|:----:|
| **Feature&nbsp;Dev** | Сквозной воркфлоу разработки фич<br><sub>Guided end-to-end feature development</sub> | [→](workflows/feature-dev) |
| **New&nbsp;VPS&nbsp;Setup** | Настройка и hardening Ubuntu&nbsp;VPS под прод<br><sub>Ubuntu VPS setup &amp; hardening for production</sub> | [→](codex/plugins/new-vps-setup) |

<sub>Что делает, как ставить, как пользоваться — в README элемента по ссылке · See each item's own README for details.</sub>

### Установка · Install

**Codex**
```bash
codex plugin marketplace add https://github.com/zamesins-team/boost.git
codex plugin add <name>@boost          # напр. new-vps-setup@boost
```

**Claude Code**
```bash
git clone https://github.com/zamesins-team/boost.git /tmp/boost
cp -r /tmp/boost/claude/skills/<name> ~/.claude/skills/<name>
```

<sub>Перезапусти агента после установки · Restart the agent afterwards.</sub>

### Структура · Structure

```text
boost/
├── catalog.json          ·  индекс всех элементов / index of items
├── codex/                ·  адаптеры Codex / Codex adapters
├── claude/               ·  адаптеры Claude Code / Claude adapters
├── agents/ · workflows/ · templates/ · docs/
└── .agents/plugins/marketplace.json   ·  вход Codex-маркетплейса
```

---

<div align="center"><sub>

Добавить ассет · Contributing → **[docs/contributing.md](docs/contributing.md)**  ·  Лицензия / License: **Apache-2.0** (если в подпапке не указано иное)

</sub></div>
