# dotnet-learning-resources

Статический сайт на Eleventy со ссылками на русскоязычные материалы по .NET; публикуется на GitHub Pages. Ветка по умолчанию — `master`.

## Проверки перед pull request
- Node: версия из `.nvmrc` (mise читает его сам).
- Зависимости: `npm ci`. Сборка: `npm run build`. Локально: `npm start`.
- Проверка ссылок: `npm run check-links` (ходит во внешнюю сеть, медленно).

## Правила для агентов
- Изменения только через отдельную ветку и pull request.
- Не сливать pull request, не включать auto-merge, не использовать --admin.
- Не коммитить секреты, токены и .env.
