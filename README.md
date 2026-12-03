# Elowa — Subscription Manager · GitHub Pages

Статический сайт на HTML/CSS, без JS, аналитики и внешних шрифтов. Все 10 утвержденных PNG сохранены без изменений.

## Перед публикацией
- Подтвердить контакт поддержки из материалов Codex, имя/юридические данные издателя, дату вступления Privacy Policy в силу, сроки хранения писем поддержки, диагностику Apple, обработку сетевых метаданных FX-провайдерами и фактическую релизную реализацию. При необходимости привлечь юриста. После проверки изменить строку Draft for developer review на Effective date и убрать блок notice в privacyPolicy.html. Согласовать документ с App Privacy и встроенной политикой. Не заявлять Data Not Collected без проверки.
- Проверить соответствие всех скриншотов релизной сборке, особенно Privacy, валюты и интерфейс.
- После подтверждения публичной доступности https://apps.apple.com/app/id6833348757 заменить в index.html элемент span с id="release-status" на ссылку <a class="button" href="https://apps.apple.com/app/id6833348757">Download on the App Store</a>. До релиза оставить статус Coming soon.
- Проверить применимость ограничений GitHub Pages: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits. Сайт информационный, не принимает платежи.

## Локальный просмотр
Распаковать архив и открыть index.html в Safari. Можно также запустить python3 -m http.server 8000 в папке сайта и открыть http://localhost:8000/.

## Публикация
1. Создать отдельный публичный репозиторий elowa на GitHub (не репозиторий приложения).
2. Загрузить все файлы архива в корень ветки main, сохранив assets/ и .nojekyll. При необходимости использовать GitHub Desktop. Не загружать исходники Xcode или внутренние документы Codex.
3. Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Открыть опубликованный адрес, проверить все страницы в инкогнито и HTTPS.
5. В App Store Connect указать фактические адреса (YOUR-USERNAME заменить своим логином):
   - Marketing: https://YOUR-USERNAME.github.io/elowa/
   - Support: https://YOUR-USERNAME.github.io/elowa/support.html
   - Privacy: https://YOUR-USERNAME.github.io/elowa/privacyPolicy.html
6. Указать ссылку на утвержденную Privacy Policy также в приложении.

Источники: 02_Features_and_Monetization.md, 03_Design_System.md, 06_Privacy_and_Data_Handling.md, Documentation/Website_and_Support_Brief.md из Elowa_Marketing_Package.zip; утвержденные изображения из Elowa_Final_AppStore_10_Screenshots.zip. Сайты SubTracker использованы только как образец структуры, текст и код оригинальные.

Инструкция GitHub: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
