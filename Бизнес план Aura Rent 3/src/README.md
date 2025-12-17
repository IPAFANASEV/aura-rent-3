# Aura Rent - Бизнес План

Веб-приложение бизнес-плана компании **Aura Rent** — аренда премиум-техники для туристов (GoPro, Ray-Ban Meta, JBL, SUP-борды) в Крыму.

## 🚀 Технологии

- **React 18** + **TypeScript**
- **Vite** - быстрая сборка
- **Tailwind CSS 4** - современные стили
- **Recharts** - интерактивные графики
- **Lucide React** - иконки

## 📦 Деплой на Vercel

### Шаг 1: Загрузка на GitHub

1. Зайдите на [github.com](https://github.com) и войдите в аккаунт
2. Нажмите **"New repository"** (зеленая кнопка)
3. Название: `aura-rent`
4. Выберите **Public** или **Private**
5. **НЕ создавайте** README, .gitignore, license
6. Нажмите **"Create repository"**

### Шаг 2: Загрузка файлов

На странице нового репозитория:

1. Нажмите **"uploading an existing file"** (в синей подсказке)
2. Перетащите ВСЕ файлы проекта (кроме node_modules, если есть)
3. Убедитесь что загружены:
   - ✅ `package.json`
   - ✅ `vite.config.ts`
   - ✅ `vercel.json`
   - ✅ `tsconfig.json`
   - ✅ `tsconfig.node.json`
   - ✅ `postcss.config.js`
   - ✅ `index.html`
   - ✅ папка `src/`
   - ✅ папка `components/`
   - ✅ папка `styles/`
4. Нажмите **"Commit changes"**

### Шаг 3: Подключение Vercel

1. Зайдите на [vercel.com](https://vercel.com)
2. Нажмите **"Add New..."** → **"Project"**
3. Выберите **"Import Git Repository"**
4. Найдите репозиторий `aura-rent` и нажмите **"Import"**
5. **Настройки проекта:**
   - Framework Preset: **Vite**
   - Build Command: `npm run build` (должно быть по умолчанию)
   - Output Directory: `dist` (должно быть по умолчанию)
   - Install Command: `npm install` (должно быть по умолчанию)
6. Нажмите **"Deploy"**

### Шаг 4: Ожидание

- Vercel автоматически установит зависимости
- Соберет проект
- Опубликует сайт
- Время: **2-5 минут**

После успешного деплоя вы получите ссылку вида: `https://aura-rent.vercel.app`

## 🔧 Локальная разработка

```bash
# Установка зависимостей
npm install

# Запуск dev-сервера
npm run dev

# Сборка для продакшена
npm run build

# Превью продакшен-сборки
npm run preview
```

## 📁 Структура проекта

```
/
├── src/
│   └── main.tsx          # Точка входа
├── components/
│   ├── Hero.tsx          # Главный экран
│   ├── ExecutiveSummary.tsx
│   ├── MarketAnalysis.tsx
│   ├── ProductRange.tsx
│   ├── FinancialModel.tsx
│   ├── Operations.tsx
│   ├── Risks.tsx
│   ├── Scaling.tsx
│   └── Conclusions.tsx
├── styles/
│   └── globals.css       # Глобальные стили
├── App.tsx               # Главный компонент
├── index.html            # HTML шаблон
├── package.json          # Зависимости
├── vite.config.ts        # Конфигурация Vite
├── vercel.json           # Конфигурация Vercel
└── tsconfig.json         # TypeScript конфиг
```

## 🎨 Особенности

- ✅ Полностью адаптивный дизайн
- ✅ Интерактивные финансовые графики
- ✅ Современный градиентный стиль
- ✅ Брендинг "AURA" по бокам
- ✅ Оптимизирован для производства

## 📊 Бизнес-показатели

- **Стартовый капитал:** 500 000 ₽
- **Окупаемость:** 4 месяца
- **Годовая выручка:** 2 300 000 ₽
- **Чистая прибыль:** 1 500 000 ₽

## 📄 Лицензия

© 2026 Aura Rent. Все права защищены.
