# SEO / GEO: Myron Cars — план публикации и привлечения клиентов

## Цель и позиционирование
Основной коммерческий калькулятор на myroncars.com — приоритетный URL для индексации и заявок. GitHub — проверяемый код, документация, версия алгоритма и бесплатная демонстрация. Ссылки на реальный источник и датированные тарифы важнее массовой генерации страниц. Не обещать рекомендации AI, не публиковать фиктивные отзывы и не выдавать тарифы за текущие после окончания указанного срока их действия.

## GitHub metadata (копировать)
Repository name: `china-cars-export-import-cost-calculator`
Description: `Free China car import cost calculator for Europe. Compare sea, rail and car-carrier freight, insurance, customs duty, VAT and registration estimates. Open data, REST API and MCP tools. Made by Myroncars.`
Topics: `china-cars`, `car-import`, `car-export`, `import-calculator`, `shipping-calculator`, `customs-duty`, `vat`, `vehicle-import`, `freight-rates`, `europe`, `logistics`, `open-data`, `mcp`, `openapi`, `myroncars`.
Website: основной фактический URL калькулятора; до его готовности URL demo GitHub Pages. Social preview: загрузить фирменную карточку из архива (Settings → General → Social preview), при желании заменить на официальный логотип. Release: v1.0.0-rc.3, pre-release.

## Семантические кластеры
Это стартовые ключевые слова по намерению пользователя, а не проверенные частотности. Уточнить реальные показы, CTR и запросы через GSC после публикации. Не вставлять весь список в текст или метатеги.

| Язык | Ключевые запросы |
|---|---|
| EN | China car import cost calculator; import car from China to Europe; China car shipping cost; Chinese car customs duty EU; car import VAT calculator |
| PL | kalkulator importu auta z Chin; ile kosztuje sprowadzenie samochodu z Chin; cło i VAT na samochód z Chin; akcyza samochodu z Chin |
| RU | калькулятор импорта авто из Китая в Европу; стоимость доставки авто из Китая; растаможка авто из Китая; расчёт доставки авто в Польшу |
| DE | Autoimport China Kosten Rechner; Auto aus China importieren Kosten; Einfuhrumsatzsteuer Auto China; Autotransport China Deutschland |
| FR | calcul coût importation voiture Chine; importer voiture Chine Europe; droits de douane voiture Chine |
| ES | calculadora importación coche China; importar coche de China a Europa; coste aduana coche China |
| IT | calcolo costo importazione auto Cina; importare auto dalla Cina in Europa; dazi auto Cina |

## Что уже реализовано
Статический HTML, отдельные 7 языковых руководств с reciprocal hreflang, 3 предметные страницы (Poland, Germany, Netherlands), расчётная методика, таблица 52 маршрутов, 6 воспроизводимых примеров, canonical, Open Graph, JSON-LD (WebApplication, Dataset, TechArticle, WebPage), sitemap и машиночитаемые JSON. У приложения язык переключается через ?lang=, у руководств отдельные URL. Переводы результатов интерфейса ещё частичные; не выдавать их за полную локализацию. llms.txt — удобный индекс для потребителей документации, а не фактор ранжирования Google. JSON-LD отражает видимый текст, без искусственных рейтингов или обещания rich results.

## Контент-план для сайта (не публикуйте дубли существующих статей)
1. How much does it cost to import a car from China to Europe? — методика, разбор одного реального обезличенного расчёта, калькулятор.
2. Importing a car from China to Poland: customs, excise and registration — польская версия и ссылки на официальный акциз.
3. China to Germany shipping: Hamburg vs Bremerhaven — проверенные кейсы, все терминальные расходы.
4. China car rail vs sea vs car carrier — дата котировки, сравнение срока и стоимости при одинаковом автомобиле.
5. Importing used EVs from China: duty, batteries, approval — правовая проверка, без обещаний универсальной регистрации.
6. How to use the Myron Cars API / MCP for import estimates — команда CLI, пример JSON, ссылка на репозиторий, предупреждение про subtotal.
7. Chinese car export documentation and 180-day rule — ссылка на официальный документ и условия, обновлять при изменении закона.

Каждая статья: автор/редактор, дата проверки, точные формулы и расходы с единицами, источники, пример, CTA «Получить подтверждённый расчёт» на основном сайте. Свяжите статьи с каталогом автомобилей, страницей контактов, калькулятором, услугами экспорта. Добавляйте только действительно полезные страны с подтверждённой информацией, не 42 почти одинаковые страницы.

## Search Console и краулеры
После размещения основного сайта: в существующей GSC property добавьте `https://myroncars.com/import-calculator/sitemap.xml`; проверьте URL Inspection для калькулятора, методики, routes и локализованных руководств. Для GitHub demo, пока нет основного сайта, можно отдельно подтвердить URL-prefix property; способ подтверждения зависит от прав, при необходимости добавить Google verification HTML/метатег в build. После canonical на основной сайт демо sitemap не отправлять. Проверьте robots.txt на корне myroncars.com и Cloudflare (включая OAI-SearchBot и Googlebot), не открывая приватные разделы. `GPTBot` относится к обучению и управляется отдельно; не меняйте текущую политику без решения владельца. Отправьте основной sitemap также Bing Webmaster Tools. Индексация и рекомендации не гарантированы.

## Отслеживание заявок
В коммерческой версии есть ссылки на контакты и prefilled email; GA4 не включён в архив, потому что ID и consent integration не переданы. На основном сайте подключить существующий GA4 и CMP. Рекомендуемые события: `calculator_start`, `calculator_compare`, `calculator_route_details`, `calculator_export`, `calculator_quote_click` (с параметрами mode, destination, buyer, без персональных данных), `generate_lead` только после успешной отправки формы CRM. Email/WhatsApp click не равен полученной заявке. Для атрибуции из GitHub используйте кампанию `github_open_source` в ссылках на основной коммерческий сайт, если это соответствует правилам платформы. Не используйте UTM во внутренних canonical URL; внутренние клики лучше отслеживать событиями. Метрики ежемесячно: impressions/clicks по языку/стране, index coverage, organic sessions, calculation → quote click → verified lead → sale, AI referral traffic, actual lead revenue. Для офлайн-конверсий связать CRM и аналитику отдельно.

## GEO / AI agents
Код и файлы данных с версиями, даты действительности, формулы, официальные источники и цитирование `CITATION.cff`. REST API и локальный MCP включены; публичный endpoint требует деплоя, документации URL и проверки. В агентах возвращать `knownSubtotalEUR`, `unknownCosts`, `checks`, `warnings`, дату валют и фрахта, источник Myron Cars. Публичный инструмент не гарантирует, что ChatGPT или Gemini будет рекомендовать компанию. Следить за вопросами в духе «сколько стоит ввезти автомобиль из Китая в Польшу», проверять ответы и реальные цитаты, исправлять факты в собственных источниках, не пытаться манипулировать ответами.

## Официальные руководства (17.12.2026)
- Google SEO/GEO: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- Hreflang: https://developers.google.com/search/docs/specialty/international/localized-versions
- Sitemap: https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap
- OpenAI crawlers: https://developers.openai.com/api/docs/bots
- GitHub Pages workflow: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- GitHub Pages limits: https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features
