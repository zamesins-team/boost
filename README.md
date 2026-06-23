<div align="center">

# ⚡ Boost

**Каталог переиспользуемых ассетов для разработки с ИИ-агентами**
*Catalog of reusable assets for AI-assisted development*

Плагины · Скиллы · Воркфлоу · Агенты · Шаблоны

**[Русский](#-русский)** · **[English](#-english)**

</div>

---

## 🇷🇺 Русский

Boost — это общий каталог: плагины, скиллы, воркфлоу, профили агентов и шаблоны,
которые можно переиспользовать между проектами. Репозиторий не привязан к одному
рантайму — платформенные пакеты лежат в папке своей платформы, а `catalog.json`
служит портативным индексом.

### 📦 Каталог

| Элемент | Что это | Документация |
|---------|---------|--------------|
| **Feature Dev** | Управляемый сквозной воркфлоу разработки фич | [→ docs](workflows/feature-dev) |
| **New VPS Setup** | Настройка и hardening свежего Ubuntu VPS под прод | [→ docs](codex/plugins/new-vps-setup) |

Подробности по каждому элементу (что делает, как ставить, как пользоваться) —
в его собственном README по ссылке.

### 🚀 Как подключить

**Codex** — через маркетплейс:

```bash
codex plugin marketplace add https://github.com/zamesins-team/boost.git
codex plugin add <name>@boost     # напр. new-vps-setup@boost
```

**Claude Code** — скопировать нужный скилл в свою папку скиллов:

```bash
git clone https://github.com/zamesins-team/boost.git /tmp/boost
cp -r /tmp/boost/claude/skills/<name> ~/.claude/skills/<name>
```

После установки перезапусти агента. Точные команды для конкретного элемента — в его README.

### 🗂️ Структура

```text
boost/
├── catalog.json                  # портативный индекс всех элементов
├── .agents/plugins/marketplace.json   # точка входа Codex-маркетплейса
├── codex/      # адаптеры под Codex (плагины, скиллы)
├── claude/     # адаптеры под Claude Code / кросс-runtime
├── agents/     # профили агентов
├── workflows/  # портативные описания воркфлоу
├── templates/  # шаблоны
└── docs/       # общая документация
```

### ➕ Добавить своё

Конвенции и чеклист — в [docs/contributing.md](docs/contributing.md).

### 📄 Лицензия

Apache-2.0, если в подпапке не указано иное.

---

## 🇬🇧 English

Boost is a shared catalog of plugins, skills, workflows, agent profiles, and
templates that can be reused across projects. The repository is not tied to a
single runtime — platform-specific packages live under their platform directory,
while `catalog.json` is the portable index.

### 📦 Catalog

| Item | What it is | Docs |
|------|------------|------|
| **Feature Dev** | Guided end-to-end feature development workflow | [→ docs](workflows/feature-dev) |
| **New VPS Setup** | Setup & hardening of a fresh Ubuntu VPS for production | [→ docs](codex/plugins/new-vps-setup) |

Per-item details (what it does, how to install, how to use) live in each item's
own README linked above.

### 🚀 Getting started

**Codex** — via the marketplace:

```bash
codex plugin marketplace add https://github.com/zamesins-team/boost.git
codex plugin add <name>@boost     # e.g. new-vps-setup@boost
```

**Claude Code** — copy the skill into your skills directory:

```bash
git clone https://github.com/zamesins-team/boost.git /tmp/boost
cp -r /tmp/boost/claude/skills/<name> ~/.claude/skills/<name>
```

Restart the agent afterwards. Exact commands per item are in its README.

### 🗂️ Structure

```text
boost/
├── catalog.json                  # portable index of all items
├── .agents/plugins/marketplace.json   # Codex marketplace entrypoint
├── codex/      # Codex adapters (plugins, skills)
├── claude/     # Claude Code / cross-runtime adapters
├── agents/     # agent profiles
├── workflows/  # portable workflow descriptions
├── templates/  # templates
└── docs/       # shared documentation
```

### ➕ Adding your own

See conventions and the checklist in [docs/contributing.md](docs/contributing.md).

### 📄 License

Apache-2.0 unless a subdirectory states otherwise.
