# A-Star Phoenix - Production Deploy

Оптимизированная версия лендинга A-Star Phoenix для деплоя на Vercel.

## 🚀 Быстрый деплой на Vercel

### Вариант 1: Через Vercel CLI

```bash
# 1. Установить Vercel CLI (если ещё не установлен)
npm install -g vercel

# 2. Перейти в папку проекта
cd f:\onestore\a-star-phoenix-deploy

# 3. Запустить деплой
vercel

# Следовать инструкциям:
# - Set up and deploy? Yes
# - Which scope? Выбрать свой аккаунт
# - Link to existing project? No
# - Project name? a-star-phoenix (или своё)
# - Directory? ./ (текущая)
# - Override build settings? No

# 4. Для продакшн деплоя
vercel --prod
```

### Вариант 2: Через Vercel Dashboard (рекомендуется)

1. Зайти на [vercel.com](https://vercel.com)
2. Нажать **"Add New" → "Project"**
3. Выбрать **"Import Git Repository"** или **"Import from Local"**
4. Если через Git:
   - Пушнуть код в GitHub/GitLab
   - Выбрать репозиторий
   - Vercel автоматически определит Vite
5. Если локально:
   - Загрузить папку `a-star-phoenix-deploy`
6. Настройки (обычно автоопределяются):
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
   - **Install Command**: `npm install`
7. Нажать **"Deploy"**

## 📦 Структура проекта

```
a-star-phoenix-deploy/
├── src/              # Исходный код
│   ├── components/   # React компоненты
│   ├── App.tsx       # Главный компонент
│   ├── main.tsx      # Entry point
│   └── index.css     # Стили
├── public/           # Статические файлы
├── index.html        # HTML шаблон
├── package.json      # Зависимости
├── vite.config.ts    # Конфигурация Vite
├── tsconfig.json     # TypeScript config
├── vercel.json       # Vercel configuration
└── README.md         # Эта инструкция
```

## ⚙️ Конфигурация Vercel

Файл `vercel.json` уже настроен:

- Build: `npm run build`
- Output: `dist/`
- Framework: Vite (автоопределяется)

## 🔧 Локальная проверка перед деплоем

```bash
# 1. Установить зависимости
npm install

# 2. Запустить dev-сервер
npm run dev

# 3. Собрать production build
npm run build

# 4. Preview production build локально
npm run preview
```

## 🌐 После деплоя

Vercel автоматически:

- ✅ Сгенерирует уникальный URL (например: `a-star-phoenix.vercel.app`)
- ✅ Настроит HTTPS
- ✅ Подключит CDN для быстрой загрузки
- ✅ Создаст preview для каждого пуша (если через Git)

## 📝 Обновление сайта

### Через Git (автоматический деплой):

```bash
git add .
git commit -m "Update"
git push
```

Vercel автоматически задеплоит изменения.

### Через Vercel CLI:

```bash
vercel --prod
```

## 🎨 Финальные улучшения

Проект включает:

- ✅ Sticky header с активной навигацией
- ✅ Оптимизированный Hero с realistic dialog
- ✅ Все секции с AAA-полишем
- ✅ Responsive дизайн (375px - 1440px+)
- ✅ Production-ready build

## 🔗 Полезные ссылки

- [Vercel Docs](https://vercel.com/docs)
- [Vite Docs](https://vitejs.dev)
- [Deploy guide](https://vercel.com/docs/deployments/overview)

## 📊 Production Checklist

- [x] Build проходит успешно (`npm run build`)
- [x] vercel.json настроен
- [x] Dependencies установлены корректно
- [x] Responsive design проверен
- [ ] Custom domain настроен (опционально)
- [ ] Analytics подключен (опционально)

---

**Готово к деплою! 🚀**

Выберите удобный способ деплоя выше и следуйте инструкциям.
