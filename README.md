# ТЗ на статью по топу: SEO-скилл для Claude и Codex

Изучает живую выдачу Яндекса и Google по запросу и готовит ТЗ для автора: структура, вопросы, частотность и чего нет у конкурентов.

```sh
npx skills add costeels/seo-content-brief-skill
```

Данные берутся из [PR-CY](https://pr-cy.ru/pages/mcp/): Вебмастер, Search Console, Вордстат, живая выдача и аудит сайта по одному ключу. Работает в Claude Code, Codex, Cursor, OpenCode и других агентах со скиллами.

## Что спросить

- Сделай ТЗ на статью по запросу «как выбрать матрас»
- Разбери топ по запросу
- Что добавить в нашу статью, чтобы обойти конкурентов?

## Что получите

- Что на самом деле хочет человек с таким запросом и какой тип страницы нужен.
- Структура с подзаголовками и вопросами.
- Чего нет у конкурентов и что может дать именно ваш сайт.
- Если страница под запрос уже есть, получится ТЗ на её доработку, а не вторая такая же.

## Как подключить

1. Поставьте скилл командой выше.
2. Подключите MCP-сервер PR-CY, как описано ниже.
3. Напишите агенту задачу обычными словами.

Скопируйте API-ключ в [настройках PR-CY](https://a.pr-cy.ru/settings/api/) и сохраните его в переменной окружения:

```sh
export PR_CY_API_KEY="ваш_ключ"
```

Codex:

```sh
codex mcp add pr-cy --url https://mcp-server.pr-cy.ru/mcp/ --bearer-token-env-var PR_CY_API_KEY
```

Claude Code:

```sh
claude mcp add --transport http pr-cy https://mcp-server.pr-cy.ru/mcp/ --header "Authorization: Bearer $PR_CY_API_KEY"
```

Настройки для других агентов и условия доступа по тарифам — на [странице MCP-сервера](https://pr-cy.ru/pages/mcp/).

## Что нужно

Проект в PR-CY не обязателен, хватит API-ключа.

Проверки выдачи, Вордстата и страниц расходуют лимиты аккаунта PR-CY. Скиллы только читают данные и ничего не меняют в проекте.

## Другие скиллы

- [claude-seo-yandex](https://github.com/costeels/claude-seo-yandex): аудит под Яндекс, точки роста, изменения на сайте
- [yandex-wordstat-skill](https://github.com/costeels/yandex-wordstat-skill): частотность, сезонность и группы запросов
- [yandex-vs-google-skill](https://github.com/costeels/yandex-vs-google-skill): где сайт есть в одном поисковике и нет в другом
- [seo-traffic-drop-skill](https://github.com/costeels/seo-traffic-drop-skill): почему упал трафик из Яндекса или Google
- [seo-impact-skill](https://github.com/costeels/seo-impact-skill): помогла ли правка title, H1 или текста
- [seo-weekly-report](https://github.com/costeels/seo-weekly-report): SEO-отчёт за неделю в Telegram

Сделали свой скилл на этом сервере? Пришлите ссылку в Issues. Список инструментов есть в [документации](https://github.com/costeels/pr-cy-mcp-docs).

## Лицензия

MIT. Проект сделала команда PR-CY. С Anthropic, OpenAI, Яндексом и Google он не связан.
