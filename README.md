# Древний Код — сайт-визитка

Одностраничный сайт-визитка канала «Древний Код» (археология, древние находки).

## Структура
- `index.html` — визитка с schema.org-разметкой (Person + WebSite, sameAs на все площадки)

## Публикация на GitHub Pages

1. Создать репозиторий на GitHub: `https://github.com/new` → имя `drevniy-kod` → Public → Create.
2. Залить файлы:
   ```
   git init
   git add index.html
   git commit -m "Сайт-визитка Древний Код"
   git branch -M main
   git remote add origin https://github.com/Dron112/drevniy-kod.git
   git push -u origin main
   ```
3. Включить Pages: Settings → Pages → Source: Deploy from a branch → main / (root) → Save.
4. Сайт будет на `https://dron112.github.io/drevniy-kod/`

## После публикации (через 1–2 недели)
- Проверить индексацию: в Яндексе и Google запрос `site:dron112.github.io/drevniy-kod`
- (Опционально) добавить в Яндекс.Вебмастер и Google Search Console для ускорения индексации

## Обновления
Обновлять только при появлении новой «звёздной» статьи (заменить ссылку в списке) или смене описания канала. Регулярных обновлений не требуется — свежесть даёт Дзен.
