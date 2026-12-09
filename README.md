# WTFA.RU — Data & AI

Информационный сайт о данных, аналитике и AI. Без форм заявок, сбора персональных данных, аналитики и рекламных cookies.

## Структура

```
index.html          — главная: hero, направления, подход, стек, контакты
privacy.html        — cookies и конфиденциальность
404.html            — страница ошибки
robots.txt          — индексация
sitemap.xml         — карта сайта
CNAME               — домен для GitHub Pages (wtfa.ru)
.nojekyll           — отключение Jekyll на GitHub Pages
assets/
  og.png            — OG-картинка 1200×630
  icon-180.png      — apple-touch-icon
  favicon-32.png    — favicon
  favicon-16.png    — favicon
  og-source.html    — исходник OG-картинки
  icon-source.html  — исходник иконки
```

## Принципы

- Нет форм заявок и полей для персональных данных.
- Нет аналитических счётчиков, пикселей и рекламных cookies.
- Нет внешних шрифтов и сторонних запросов: используются системные шрифты.
- Сайт не использует cookies и localStorage: уведомление о cookies показывается при каждом визите и ничего не сохраняет.
- Контакт — ссылка `mailto:info@wtfa.ru`, которая открывает почтовый клиент пользователя.
- Технические логи хостинга могут содержать IP-адрес и user-agent — они используются только для работы и безопасности сайта.

Если позже добавите форму, аналитику или рассылку, понадобятся политика обработки персональных данных, отдельное согласие и уведомление Роскомнадзора.

## Локальный просмотр

```sh
python3 -m http.server 8765
```

Откройте http://127.0.0.1:8765

## Деплой на GitHub Pages

Сайт опубликован из репозитория **`a3bundes/wtfa.github.io`**, ветка `main`, папка `/ (root)`. Домен `wtfa.ru` привязан через файл `CNAME`.

Обновление:

```sh
cd ~/wtfa.github.io
git add -A
git commit -m "Обновление сайта"
git push
```

Через 1–2 минуты изменения появятся на https://wtfa.ru. Если браузер показывает старую версию — `Cmd + Shift + R`.

## Ассеты

OG-картинка и иконка отрендерены из HTML через headless Chrome. Исходники — `assets/og-source.html` и `assets/icon-source.html`. После правок:

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --hide-scrollbars --force-device-scale-factor=1 \
  --window-size=1200,630 --screenshot=assets/og.png \
  "file://$PWD/assets/og-source.html"
```
