# PressIt Web

Сайт-лендинг для **PressIt** — Windows-утилиты для эмуляции длительного удержания клавиш и их последовательных нажатий по сценарию.

## Стек

- [Astro](https://astro.build) — статический генератор
- TypeScript
- [TailwindCSS v4](https://tailwindcss.com) — стилизация
- [GSAP](https://gsap.com) — анимации (ScrollTrigger)

## Структура

```
src/
├── components/
│   ├── Hero.astro     — главный блок (заголовок, лого, кнопки)
│   ├── Navbar.astro   — навигация (удалена, файл сохранён)
│   └── Footer.astro   — подвал (ссылки, ©)
├── layouts/
│   └── Layout.astro   — общий шаблон (шрифты, SEO, фавиконки)
├── pages/
│   ├── index.astro    — главная страница
│   ├── policy.astro   — политика конфиденциальности
│   └── terms.astro    — условия пользования
└── styles/
    └── global.css     — глобальные стили, тема Tailwind
public/
├── logo.png           — логотип
├── favicon.ico        — фавиконки
└── ...
```

## Цвета

- Фон: `#f2f2f2`
- Тёмный: `#37474f`
- Акцент: `#546e7a`
- Акцент светлый: `#78909c`

## Команды

```bash
npm run dev      # Запуск dev-сервера (localhost:4321)
npm run build    # Сборка в dist/
npm run preview  # Превью собранного сайта
```
