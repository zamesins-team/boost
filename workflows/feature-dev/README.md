<div align="center">

# Feature Dev

**Управляемый сквозной воркфлоу разработки фич**

<sub>Guided end-to-end feature development workflow</sub>

</div>

---

Ведёт агента через осознанную разработку: понять систему до правок, снять
неоднозначности до дизайна, выбрать архитектуру до реализации, проверить результат
до итога.

<sub>Moves the agent deliberately: understand before editing, resolve ambiguity before
design, choose an architecture before implementing, review before summarizing.</sub>

### Шаги · Steps

1. сформулировать запрос конкретно · restate the request concretely
2. изучить репозиторий и конвенции · inspect the repo & conventions
3. задать уточняющие вопросы · ask material clarifying questions
4. предложить варианты архитектуры · propose architecture options
5. реализовать после одобрения · implement after approval
6. ревью качества, тестов, регрессий · review quality, tests, regressions
7. подвести итог изменений · summarize the changes

### Установка · Install

```bash
codex plugin marketplace add https://github.com/zamesins-team/boost.git
codex plugin add feature-dev@boost
```

```text
Use $feature-dev to build a feature in this project.
```

<sub>Опциональные кастомные агенты Codex — в [agents/codex/](../../agents/codex) · Optional Codex agents live in [agents/codex/](../../agents/codex)</sub>

---

<div align="center"><sub>

License: **Apache-2.0** · Адаптировано из Anthropic <code>feature-dev</code> / Adapted from Anthropic's <code>feature-dev</code>

</sub></div>
