# Правила репозитория `upassist-cloud/upassist-js`

Официальный публичный TypeScript/JavaScript SDK для Upassist.

## Важно

- Репозиторий **публичный** — строго запрещены любые внутренние URL, токены и секреты.
- Генерируемые части клиента обновляются из `upassist-cloud/sdks`.
- Перед коммитом и PR обязательно проверять сборку и типы:
  ```bash
  npm ci && npm run build
  ```

## Скиллы и хуки

- `.agents/skills/upassist-git-pr/SKILL.md`, `upassist-review-checklist`.
- `.claude/hooks/pre-tool-guard.sh`.
