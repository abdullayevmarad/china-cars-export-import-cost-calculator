# Развёртывание / Deployment — RC3

## 1. GitHub (публичный код и демонстрация)
GitHub Pages предназначен для демонстрации проекта, не для коммерческого хостинга. В режиме demo нет кнопок заказа, отправки расчёта на почту, WhatsApp или платёжных функций. Основной коммерческий калькулятор размещается на myroncars.com. См. https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features.

1. Проверьте лицензию Apache-2.0: сохранение NOTICE и авторства предусмотрено, обязательное отображение логотипа в форках — нет. Если это условие обязательно, не публикуйте Apache до юридического согласования. Проверьте также публичность коммерческих тарифов. Данные не содержат исходные частные Excel или имя партнёра.
2. Войдите в GitHub нужной учётной записью, проверьте username. Email не равен username. Создайте пустой Public repository https://github.com/new, slug `china-cars-export-import-cost-calculator`. Не добавляйте автоматически README, LICENSE или .gitignore.
3. Распакуйте архив. В терминале перейдите в папку, где лежат package.json и README.md. Используйте URL из Quick setup своего репозитория вместо `<USERNAME>`:

```sh
git init -b main
git add .
git commit -m "Publish Myron Cars calculator RC3"
git remote add origin https://github.com/<USERNAME>/china-cars-export-import-cost-calculator.git
git push -u origin main
```

GitHub Desktop также подходит: File → Add Local Repository (если нужно, сначала создать локальный Git repository), Commit to main, Publish repository, снять Keep this code private. Убедитесь, что `.github/workflows/pages.yml` и `.github/workflows/ci.yml` попали в репозиторий. При веб-загрузке скрытые файлы могут потеряться, поэтому рекомендуется Git CLI или Desktop. Никогда не загружайте секреты, персональные данные клиентов или исходные внутренние Excel.
4. Settings → Pages → Build and deployment → Source: **GitHub Actions** (не Deploy from a branch). В Actions выберите Publish public project demo → Run workflow → main. При первом push до включения Pages workflow может завершиться ошибкой; запустите повторно после настройки.
5. После зелёного статуса откройте URL из Settings → Pages. Для обычного репозитория это `https://<USERNAME>.github.io/china-cars-export-import-cost-calculator/`. Имя подставится автоматически из configure-pages. Проверьте работу формы, деталей, FX, экспорта и ссылок. Сборка формирует 14 HTML страниц, sitemap, JSON-LD и машиночитаемые данные. Если включён PRIMARY_SITE_URL, sitemap на демо намеренно не создаётся (индексируется основной сайт).
6. About → Website: реальный URL демонстрации или основного калькулятора, если тот уже опубликован. Добавьте description и topics из SEO-GEO.ru.md. Releases → Draft a new release → tag `v1.0.0-rc.3` → target main → This is a pre-release. Не называйте его стабильной версией.

## 2. Основной коммерческий сайт
Рекомендованный, пока не существующий адрес: `https://myroncars.com/import-calculator/`. Вы можете выбрать другой URL; тогда пересоберите с реальным URL.

```sh
npm test
npm run build
SITE_URL=https://myroncars.com/import-calculator/ SITE_MODE=commercial npm run build:site
```

Windows PowerShell: `$env:SITE_URL='https://myroncars.com/import-calculator/'; $env:SITE_MODE='commercial'; npm run build:site`.

Загрузите содержимое `dist/` (или готового website ZIP) в публичный каталог под `/import-calculator/`. Для Laravel предпочтительно отдельный статический каталог в `public/import-calculator/`; проверьте правила веб-сервера и route fallback. Не заменяйте существующий сайт. Настройте индексирование каталога через index.html, HTTPS и HTTP 200. Не публикуйте рабочий каталог исходников на основном сайте. Сохраните текущие языковые URL и SEO сайта. Архив рассчитан на выбранный URL; если меняется путь, пересоберите.

Проверьте все 14 страниц, `/import-calculator/sitemap.xml`, `/import-calculator/llms.txt` и JSON. У сайта уже может быть robots.txt: НЕ заменяйте его файлом из архива. Добавьте строку Sitemap и проверьте правила Googlebot/OAI-SearchBot на корневом `/robots.txt`. Подкаталожный robots.txt не управляет краулерами.

Только когда основной адрес реально возвращает 200 и доступен поисковикам, в GitHub → Settings → Secrets and variables → Actions → Variables → New repository variable создайте `PRIMARY_SITE_URL` со значением реального URL калькулятора (с завершающим `/`). Запустите Pages workflow снова. Demo получит canonical на соответствующие страницы основного сайта. Не отправляйте в Search Console sitemap демо после этого. `llms.txt` на корне основного сайта можно дополнить ссылкой на каталог; не заменять существующие правила.

## 3. REST API / MCP
GitHub Pages не запускает серверные программы. Для API на собственном сервере используйте Node 22 (`npm start`) или Docker:

```sh
docker build -t myron-calculator .
docker run --rm -p 127.0.0.1:8080:8080 myron-calculator
```

Настройте HTTPS reverse proxy (например, API на отдельном поддомене), мониторинг, edge rate limit и при необходимости CORS allowlist. Встроенный лимит 120 запросов/минуту/IP локальный, не распределённый; за proxy нужна отдельная настройка. OpenAPI указывает локальный тестовый URL; после развёртывания укажите реальный `servers` URL, проверьте /health, /api/v1/routes, /api/v1/compare. Не заявляйте публичный API до проверки реального HTTPS URL. Не храните контакты клиентов в запросах API; отправка email в коммерческой версии только по явному действию пользователя. Интеграция CRM отдельно, с согласием.

Локальный MCP: `node mcp.js`, конфигурация клиента `{"mcpServers":{"myroncars":{"command":"node","args":["/absolute/path/to/mcp.js"]}}}`. Встроенного remote MCP HTTP транспорта нет. Для публичного доступа нужен отдельный совместимый сервер и тесты целевых клиентов.

## 4. Обновления
Обновите `data/routes.json` актуальными ставками, включёнными расходами, датой и validUntil, проверьте налоги и затем `npm test && npm run build`. Зафиксируйте версию в package.json, policy.json, OpenAPI и CITATION, добавьте CHANGELOG, push. GitHub Pages пересоберётся. Основной сайт обновляйте через свой деплой `dist/`. Не заменяйте неизвестные расходы нулём. Публикация RC3 не заменяет коммерческую проверку брокером. Исторический FX snapshot не является живым курсом; сеть и CORS нужно проверить из ЕС и Китая.
