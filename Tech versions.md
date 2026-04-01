# Версии технологий — Справочник

> **Последнее обновление:** март 2026
> Все версии проверены через Context7 и npm registry

---

## Основные технологии

| Технология | Версия | Сайт | Примечание |
|---|---|---|---|
| **Vue.js** | 3.5.x / 3.6-beta | [vuejs.org](https://vuejs.org) | Ожидается Vapor Mode. Composition API — стандарт |
| **React** | 19.2.0 | [react.dev](https://react.dev) | Server Components стабильны. React 19 — текущий стандарт |
| **TypeScript** | 5.9.3 | [typescriptlang.org](https://www.typescriptlang.org) | Strict mode — стандарт в курсе |
| **Vite** | 8.0.0 | [vite.dev](https://vite.dev) | Интеграция Rolldown (Rust-бандлер). Сборка в 10–30x быстрее |
| **Tailwind CSS** | 4.2.2 | [tailwindcss.com](https://tailwindcss.com) | CSS-first конфиг. tailwind.config.js больше не нужен |
| **SCSS (Dart Sass)** | 1.86.x | [sass-lang.com](https://sass-lang.com) | Node Sass deprecated. Только Dart Sass |

## Мета-фреймворки

| Технология | Версия | Сайт | Примечание |
|---|---|---|---|
| **Next.js** | 16.1.x | [nextjs.org](https://nextjs.org) | App Router — стандарт. Server Actions стабильны |
| **Nuxt** | 4.1.3 | [nuxt.com](https://nuxt.com) | Nuxt 4 стабильный. Серверный движок Nitro 3 |

## Роутинг

| Технология | Версия | Сайт | Примечание |
|---|---|---|---|
| **Vue Router** | 5.0.4 | [router.vuejs.org](https://router.vuejs.org) | File-based routing встроен в ядро. Data Loaders — экспериментально |
| **React Router** | 7.9.4 | [reactrouter.com](https://reactrouter.com) | Объединён с Remix. Multi-strategy routing |

## Управление состоянием

| Технология         | Версия | Сайт                                                 | Примечание                                              |
| ------------------ | ------ | ---------------------------------------------------- | ------------------------------------------------------- |
| **Pinia**          | 3.x    | [pinia.vuejs.org](https://pinia.vuejs.org)           | Поддержка Vue 2 убрана. Оптимизирован под Vue 3         |
| **Zustand**        | 5.0.12 | [zustand.docs.pmnd.rs](https://zustand.docs.pmnd.rs) | Лёгкое управление состоянием React. Middleware, persist |
| **TanStack Query** | 5.90.3 | [tanstack.com/query](https://tanstack.com/query)     | React Query + Vue Query. Кеширование, пагинация         |

## Инструменты разработки

| Технология | Версия | Сайт | Примечание |
|---|---|---|---|
| **ESLint** | 9.x | [eslint.org](https://eslint.org) | Flat config (eslint.config.js) — стандарт |
| **Prettier** | 3.x | [prettier.io](https://prettier.io) | Используется с eslint-config-prettier |
| **Vitest** | 3.x | [vitest.dev](https://vitest.dev) | Нативный тест-раннер Vite. Альтернатива Jest |
| **Git** | — | [git-scm.com](https://git-scm.com) | Система контроля версий |
| **GitLab** | — | [gitlab.com](https://gitlab.com) | Хостинг репозиториев, CI/CD |

---

## Ключевые изменения для курса

### Vite 8 — интеграция Rolldown
Самое крупное архитектурное изменение. Теперь используется один Rust-based бандлер (Rolldown) — вместо esbuild + Rollup. Скорость сборки выросла в 10–30 раз. Полная совместимость с Rollup Plugin API.

### Tailwind CSS 4 — CSS-first конфигурация
`tailwind.config.js` больше не нужен. Конфигурация прямо в CSS-файле:
```css
@import "tailwindcss";
@theme {
  --color-primary: #1565C0;
}
```
Vite-плагин: `@tailwindcss/vite`

### Next.js 16 — Server Components
React Server Components полностью стабильны. Server Actions — стандартный подход для работы с формами и мутациями.

### Nuxt 4 — стабильный релиз
Nuxt 4 вышел стабильно. Серверный движок Nitro 3. Гибридный рендеринг через `routeRules` (SSR/SSG/ISR).

### Vue Router 5 — File-based routing из коробки
`unplugin-vue-router` встроен в основной пакет. Data Loaders доступны в экспериментальном режиме.

### React Router 7 — объединение с Remix
React Router и Remix объединились. Multi-strategy routing: SPA, SSR или статическая генерация.

### ESLint 9 — Flat config
Старый формат `.eslintrc` deprecated. Используется новый `eslint.config.js` (flat config).
