# Добавление ассетов / Adding assets

## 🇷🇺 Русский

### Конвенции путей

- Codex-плагины: `codex/plugins/<name>/`
- Codex standalone-скиллы: `codex/skills/<name>/`
- Claude Code / кросс-runtime скиллы: `claude/skills/<name>/`
- Прочие платформенные адаптеры: `<platform>/<asset-type>/<name>/`
- Портативные описания воркфлоу: `workflows/<name>/`
- Шаблоны: `templates/<name>/`

### Чеклист

1. Разложи файлы по конвенции выше.
2. Добавь в каждый плагин/скилл **свой README** (что делает, как ставить, как пользоваться).
3. Зарегистрируй элемент в `catalog.json` (один элемент, в `adapters` — все платформы).
4. Если это Codex-плагин — добавь его ещё и в `.agents/plugins/marketplace.json`.
5. Открой Pull Request.

---

## 🇬🇧 English

### Path conventions

- Codex plugins: `codex/plugins/<name>/`
- Codex standalone skills: `codex/skills/<name>/`
- Claude Code / cross-runtime skills: `claude/skills/<name>/`
- Other platform adapters: `<platform>/<asset-type>/<name>/`
- Portable workflow descriptions: `workflows/<name>/`
- Templates: `templates/<name>/`

### Checklist

1. Lay out files per the conventions above.
2. Give each plugin/skill its **own README** (what it does, how to install, how to use).
3. Register the item in `catalog.json` (one item, all platforms under `adapters`).
4. If it is a Codex plugin, also add it to `.agents/plugins/marketplace.json`.
5. Open a Pull Request.
