# Максим Куземський — персональний сайт

Статичний сайт з одного файлу `index.html`, без збірки.

## Деплой на Vercel

**Через GitHub**
1. Створи репозиторій і залий туди цю папку:
   ```bash
   git init
   git add .
   git commit -m "Personal site"
   git branch -M main
   git remote add origin https://github.com/Kuzemskyi-Maksym/<назва-репо>.git
   git push -u origin main
   ```
2. vercel.com → **Add New → Project** → обери репозиторій.
3. Framework Preset: **Other**, Build Command і Output Directory залиш порожніми → **Deploy**.

**Через CLI**
```bash
npm i -g vercel
vercel        # прев'ю
vercel --prod # продакшн
```

## Що допрацювати
- Контакти (email, Telegram, LinkedIn) — розкоментуй рядки в секції `#contacts`.
- Нові проєкти — скопіюй блок `<article class="card">` у секції `#projects`.
