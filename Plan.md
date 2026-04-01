# FRONTEND DEVELOPER — ПРОФЕССИОНАЛЬНЫЙ КУРС

> **План курса, методология и ресурсы**
> 10–12 месяцев | 3 раза в неделю | Гибридный формат | Трек React или Vue

```
МОДУЛЬ 1: FOUNDATION  →  МОДУЛЬ 2: INTERMEDIATE  →  МОДУЛЬ 3: ADVANCED
```

**Цель:** Профессиональный frontend-разработчик, способный самостоятельно выполнять фриланс-проекты

---

## Содержание

1. [[#1. Общая информация]]
2. [[#2. Методология]]
3. [[#3. Модуль 1 FOUNDATION]]
4. [[#4. Модуль 2 INTERMEDIATE]]
5. [[#5. Модуль 3 ADVANCED]]
6. [[#6. Ресурсы и материалы]]
7. [[#7. Подготовка к фрилансу]]
8. [[#8. Гибридный формат]]
9. [[#9. Важные замечания]]

---

## 1. Общая информация

|                    |                                                         |
| ------------------ | ------------------------------------------------------- |
| **Название курса** | Frontend Developer — от нуля до профессионала           |
| **Длительность**   | 44 недели (~11 месяцев), 132 урока                      |
| **Расписание**     | 3 раза в неделю, по 2–2.5 часа                          |
| **Формат**         | Гибрид — очные занятия + онлайн занятия                 |
| **Язык**           | Узбекский + Русский (технические термины на английском) |
| **Трек-система**   | С Модуля 2: студент выбирает React или Vue              |
| **Цель**           | Самостоятельное выполнение фриланс-проектов             |

### Обзор модулей

| Модуль              | Длительность | Уроки     | Основные технологии                            |
| ------------------- | ------------ | --------- | ---------------------------------------------- |
| **1. Foundation**   | 16 недель    | 48 уроков | HTML, CSS, JavaScript, Git                     |
| **2. Intermediate** | 14 недель    | 42 урока  | Adv. JS, SCSS, Tailwind, TypeScript, React/Vue |
| **3. Advanced**     | 14 недель    | 42 урока  | Next.js/Nuxt.js, SSR/SSG/ISR, SEO, PWA         |

---

## 2. Методология

### 2.1 Подход к обучению

Курс основан на методе **«Project-Based Learning»** (обучение через проекты). По завершении каждого блока студент создаёт реальный проект или его часть. За весь курс студент соберёт минимум 8–10 проектов в портфолио.

- **20% теория + 80% практика:** На каждом занятии 30–40 мин объяснения, остальное — live-coding и самостоятельные упражнения.
- **Spaced Repetition:** Предыдущие темы переиспользуются в следующих уроках. CSS flexbox появится в JS-проекте, JS-паттерны — в проекте на фреймворке.
- **Pair Programming:** Минимум 1 раз в неделю работа в парах. В Модулях 2–3 усиливается культура code review.
- **Code Review:** Каждое ДЗ проходит ревью преподавателя или однокурсника. Через GitLab MR — подготовка к реальному рабочему процессу.
- **Прогрессивная сложность:** Модуль 1 — преподаватель много помогает. Модуль 2 — студент работает более самостоятельно. Модуль 3 — почти полностью самостоятельная работа.
- **Симуляция фриланса:** В конце Модуля 3 студенты работают в условиях, приближённых к реальному фрилансу: ТЗ, дедлайны, коммуникация с заказчиком.

### 2.2 Структура урока (стандарт 2 часа)

| #   | Время     | Активность                                         | Примечание                   |
| --- | --------- | -------------------------------------------------- | ---------------------------- |
| 1   | 0:00–0:10 | Разминка: повторение прошлого урока, вопросы       | Spaced repetition            |
| 2   | 0:10–0:50 | Объяснение новой темы (live-coding)                | Демонстрация преподавателя   |
| 3   | 0:50–1:20 | Практическое задание #1 (самостоятельно / в парах) | Студенты пишут код           |
| 4   | 1:20–1:30 | Перерыв                                            | —                            |
| 5   | 1:30–1:50 | Практическое задание #2 / мини-проект              | Более сложная задача         |
| 6   | 1:50–2:00 | Итоги: выводы, ДЗ, вопросы                         | Объяснение домашнего задания |

### 2.3 Система оценивания

- Домашние задания — **40%** (каждое ДЗ 0–10 баллов)
- Модульные проекты — **35%** (1 крупный проект в конце каждого модуля)
- Финальный проект — **25%** (конец Модуля 3, 2 недели)

**Для получения сертификата:** минимум 85% общего балла + сданный финальный проект.
По завершении каждого модуля может выдаваться отдельный мини-сертификат.

---

## 3. Модуль 1: FOUNDATION

> **Недели 1–16 | 48 уроков | HTML → CSS → JavaScript → Git**

### HTML (Недели 1–3, 9 уроков)

| Неделя | Уроки | Темы                                                                                                                                                                                  | Практика / ДЗ                                |
| ------ | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| **1**  | 1–3   | Как работает веб (HTTP, браузер, DNS). Структура HTML, doctype, head/body. Основные теги: h1–h6, p, a, img, br, hr. Атрибуты (href, src, alt, class, id).                             | ДЗ: Страница «О себе» (только HTML)          |
| **2**  | 4–6   | Списки (ul, ol, li), таблицы (table, tr, td, th). Формы: input, textarea, select, button, form. Типы input: text, email, password, checkbox, radio, date.                             | ДЗ: Форма регистрации                        |
| **3**  | 7–9   | Семантический HTML5: header, nav, main, section, article, aside, footer. Основы accessibility (alt, aria-label, semantic meaning). Мультимедиа: video, audio, iframe. Best practices. | ДЗ: Страница блога (семантичная, accessible) |

### CSS (Недели 4–8, 15 уроков)

| Неделя | Уроки | Темы | Практика / ДЗ |
|--------|-------|------|---------------|
| **4** | 10–12 | Основы CSS: селекторы (element, class, id, комбинированные). Цвета (hex, rgb, hsl), шрифты, text-align. Box model глубоко: margin, padding, border, content-box vs border-box. | ДЗ: Стилизация страницы блога |
| **5** | 13–15 | Display: block, inline, inline-block, none. Position: static, relative, absolute, fixed, sticky. Z-index, overflow. Работа с Chrome DevTools. | ДЗ: Navbar + hero section |
| **6** | 16–18 | Flexbox глубоко: main/cross axis, justify-content, align-items, flex-wrap, gap, flex-grow/shrink. Практические макеты: card grid, навигация, footer. | ДЗ: Страница меню ресторана (flexbox) |
| **7** | 19–21 | CSS Grid: grid-template-columns/rows, fr, gap, grid-area, auto-fill/auto-fit, minmax(). Grid vs Flexbox — когда что использовать. | ДЗ: Макет дашборда (grid + flexbox) |
| **8** | 22–24 | Адаптивный дизайн: media queries, mobile-first, viewport meta. CSS-переменные (custom properties). Transitions, animations, keyframes. Pseudo-elements (::before, ::after), pseudo-classes (:hover, :focus, :nth-child). | **ПРОЕКТ: Адаптивный лендинг** |

### JavaScript (Недели 9–15, 21 урок)

| Неделя | Уроки | Темы                                                                                                                                                                                                                                                                                                                 | Практика / ДЗ                               |
| ------ | ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **9**  | 25–27 | Переменные: var vs let vs const. Типы данных: string, number, boolean, null, undefined. Операторы: арифметические, сравнения, логические. Type coercion, typeof.                                                                                                                                                     | ДЗ: Простой калькулятор (console)           |
| **10** | 28–30 | Условные операторы: if/else, switch, тернарный. Циклы: for, while, do-while, for...of, for...in. Break, continue.                                                                                                                                                                                                    | ДЗ: Игра «Угадай число»                     |
| **11** | 31–33 | Функции: declaration, expression, arrow functions. Параметры, arguments, default values, return. Scope: global, function, block. Основы closure. Callback-функции.                                                                                                                                                   | ДЗ: Библиотека функций (math utils)         |
| **12** | 34–36 | Массивы глубоко: push, pop, shift, unshift, splice, slice. Методы массивов: map, filter, find, reduce, some, every, sort. Spread operator, деструктуризация.                                                                                                                                                         | ДЗ: Приложение фильтрации списка студентов  |
| **13** | 37–39 | Объекты: создание, свойства, методы. Деструктуризация объектов, spread, Object.keys/values/entries. JSON: parse, stringify. Основы this.                                                                                                                                                                             | ДЗ: Книга контактов (console)               |
| **14** | 40–42 | DOM: querySelector, getElementById, createElement, appendChild, remove. BOM: window, location (href, search, pathname), history (pushState, back, forward), navigator (userAgent, language). Обработка событий: addEventListener, event object, bubbling, delegation. Валидация форм. localStorage и sessionStorage. | ДЗ: Интерактивный To-Do (UI + localStorage) |
| **15** | 43–45 | Асинхронный JavaScript: setTimeout, setInterval. Promise: resolve, reject, then, catch, finally. Async/await. Fetch API, HTTP-методы (GET, POST). Обработка ошибок: try/catch.                                                                                                                                       | ДЗ: Приложение погоды (OpenWeather API)     |

### Git + Модульный проект (Неделя 16, 3 урока)

| Неделя | Уроки | Темы | Практика / ДЗ |
|--------|-------|------|---------------|
| **16** | 46–48 | Урок 46: Основы Git — init, add, commit, log, diff, branch, merge, .gitignore. GitLab: push, pull, clone, fork, MR. Деплой на GitLab Pages. Уроки 47–48: ПРОЕКТ МОДУЛЯ 1. | **ПРОЕКТ: Портфолио-сайт (HTML + CSS + JS + Git + API)** |

---

## 4. Модуль 2: INTERMEDIATE

> **Недели 17–30 | 42 урока | Advanced JS → SCSS → Tailwind + TypeScript → Основы React/Vue**
>
> ⚠️ С недели 24 студент **ВЫБИРАЕТ ТРЕК**: React или Vue

### Advanced JavaScript (Недели 17–18, 6 уроков)

| Неделя | Уроки | Темы | Практика / ДЗ |
|--------|-------|------|---------------|
| **17** | 49–51 | ES6+ глубоко: template literals, optional chaining, nullish coalescing, Symbol, итераторы. Модули: import/export, named vs default, dynamic import. Event loop, microtask/macrotask. | ДЗ: Модульный калькулятор |
| **18** | 52–54 | ООП: class, constructor, extends, super, static, приватные поля (#). Prototype chain. Введение в паттерны: Module, Observer, Factory. Паттерны обработки ошибок, custom errors. | ДЗ: Мини-фреймворк (ООП) |
### SCSS + Tailwind CSS (19–20 Недели , 6 уроков)

| Неделя | Уроки | Темы                                                                                                                                                              | Практика / ДЗ                           |
| ------ | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| **19** | 55-57 | SCSS: переменные, вложенность, миксины, extends, partials, @use/@forward. Методология BEM. Структура SCSS-проекта. Адаптивные миксины.                            | ДЗ: Библиотека компонентов (SCSS + BEM) |
| **20** | 58-60 | Tailwind CSS: установка (с Vite), utility-first подход. Адаптивные префиксы, тёмная тема, custom config. @apply, кастомные утилиты. Tailwind vs SCSS — когда что. | ДЗ: Лендинг (Tailwind CSS)              |

### TypeScript (Недели 21–23, 9 уроков)

| Неделя | Уроки | Темы                                                                                                                                                                                | Практика / ДЗ                          |
| ------ | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| **21** | 61-63 | Введение в TypeScript: зачем нужен, установка, tsconfig.json. Основные типы: string, number, boolean, array, tuple, enum, any, unknown, void, never. Type annotations vs inference. | ДЗ: Миграция JS-проекта на TS          |
| **22** | 64-66 | Interfaces и Types: различия, extending, intersection, union. Основы Generics: T, Array\<T\>, дженерик-функции. Utility types: Partial, Required, Pick, Omit, Record.               | ДЗ: Type-safe API-клиент               |
| **23** | 67-69 | TS и DOM, type narrowing, type guards. Enums vs const enums vs union types. TS strict mode, noImplicitAny. Практический проект на TS.                                               | ДЗ: TypeScript To-Do App (strict mode) |

---

### 🔀 ТОЧКА ВЫБОРА ТРЕКА (Неделя 24)

> Студент выбирает: **⚛️ React-трек** или **💚 Vue-трек**

---

### ⚛️ React-трек (Недели 24–30)

| Неделя | Уроки | Темы | Практика / ДЗ |
|--------|-------|------|---------------|
| **24** | 70–72 | Введение в React: концепция SPA, настройка через Vite. JSX, компоненты (функциональные), props, children. React Developer Tools. | ДЗ: Дерево компонентов (Card, Button, Header) |
| **25** | 73–75 | State: useState, подъём состояния. Обработка событий. Условный рендеринг, списки и keys. Управляемые vs неуправляемые формы. | ДЗ: Интерактивный todo-list (React) |
| **26** | 76–78 | useEffect: side effects, cleanup, dependency array. Интеграция с API (fetch + useEffect). Написание кастомных хуков. Loading/error states. | ДЗ: Поиск фильмов (TMDB API) |
| **27** | 79–81 | React Router v7: BrowserRouter, Routes, Route, Link, NavLink. Динамические маршруты, useParams, useNavigate. Вложенные маршруты, layout pattern. | ДЗ: Многостраничное приложение (routing) |
| **28** | 82–84 | State management: useContext, useReducer. Введение в Zustand (лёгкая альтернатива). Глобальные паттерны состояния. Производительность: React.memo, useMemo, useCallback. | ДЗ: Корзина покупок (глобальное состояние) |
| **29** | 85–87 | Библиотеки форм: React Hook Form. Валидация: Zod-схемы. Знакомство с UI-библиотеками (shadcn/ui, Ant Design). Tailwind + React интеграция. | ДЗ: Форма регистрации (с валидацией) |
| **30** | 88–90 | **ПРОЕКТ МОДУЛЯ 2:** Полноценное React SPA — E-commerce каталог (routing, API, state management, формы, адаптивность). Деплой: Vercel. | **ПРОЕКТ: E-commerce каталог (React + TS + Tailwind)** |

### 💚 Vue-трек (Недели 24–30)

| Неделя | Уроки | Темы | Практика / ДЗ |
|--------|-------|------|---------------|
| **24** | 70–72 | Введение в Vue 3: концепция SPA, настройка через Vite. Composition API, \<script setup\>. ref, reactive, computed. Template syntax: v-bind, v-on, v-if, v-for, v-model. | ДЗ: Counter + Task list компоненты |
| **25** | 73–75 | Компоненты глубоко: props, emit, slots (default, named, scoped). Жизненный цикл компонента: onMounted, onUnmounted. Provide/inject. | ДЗ: Интерактивный todo-list (Vue) |
| **26** | 76–78 | Composables: что и зачем. Интеграция с API (useFetch composable). watch, watchEffect. Паттерны loading/error state. | ДЗ: Поиск фильмов (TMDB API) |
| **27** | 79–81 | Vue Router: createRouter, \<RouterView\>, \<RouterLink\>. Динамические маршруты, useRoute, useRouter. Navigation guards, вложенные маршруты, lazy loading. | ДЗ: Многостраничное приложение (routing) |
| **28** | 82–84 | Pinia: defineStore, state, getters, actions. Композиция сторов. Плагины. Работа с DevTools. Глубокое понимание реактивности. | ДЗ: Корзина покупок (Pinia store) |
| **29** | 85–87 | Работа с формами: VeeValidate + Zod. Знакомство с UI-библиотеками: Nuxt UI, PrimeVue, Vuetify. Tailwind + Vue интеграция. | ДЗ: Форма регистрации (с валидацией) |
| **30** | 88–90 | **ПРОЕКТ МОДУЛЯ 2:** Полноценное Vue SPA — E-commerce каталог (routing, API, Pinia, валидация форм, адаптивность). Деплой: Vercel. | **ПРОЕКТ: E-commerce каталог (Vue 3 + TS + Tailwind)** |

---

## 5. Модуль 3: ADVANCED

> **Недели 31–44 | 42 урока | Advanced Framework → Мета-фреймворк → SSR/SSG/ISR → SEO → PWA → Финал**

### Продвинутые паттерны фреймворков (Недели 31–33, 9 уроков)

#### ⚛️ React-трек:

| Неделя | Уроки | Темы | Практика / ДЗ |
|--------|-------|------|---------------|
| **31** | 91–93 | Продвинутые хуки: useRef, useImperativeHandle, useDeferredValue, useTransition. Библиотека кастомных хуков. React-паттерны: compound components, render props, HOC. | ДЗ: Библиотека переиспользуемых хуков |
| **32** | 94–96 | Оптимизация производительности: code splitting, lazy/Suspense, React Profiler. Error boundaries. Введение в тестирование: Vitest + React Testing Library. | ДЗ: Аудит производительности + тесты |
| **33** | 97–99 | Продвинутый state: Zustand middleware, persist, devtools. TanStack Query (React Query): кеширование, пагинация, оптимистичные обновления. WebSocket-интеграция. | ДЗ: Real-time дашборд (TanStack Query) |

#### 💚 Vue-трек:

| Неделя | Уроки | Темы | Практика / ДЗ |
|--------|-------|------|---------------|
| **31** | 91–93 | Продвинутый Composition API: toRef, toRefs, shallowRef, triggerRef, effectScope. Кастомные директивы. Render-функции и h(). Teleport, Suspense. | ДЗ: Библиотека продвинутых composables |
| **32** | 94–96 | Производительность: async-компоненты, lazy loading, KeepAlive. Vue Profiler. Тестирование: Vitest + Vue Test Utils. Паттерны тестирования компонентов. | ДЗ: Аудит производительности + тесты |
| **33** | 97–99 | Продвинутый Pinia: плагины, $subscribe, $onAction. TanStack Query (Vue Query): кеширование, пагинация. WebSocket-интеграция. Паттерны composables. | ДЗ: Real-time дашборд (Vue Query) |

### Мета-фреймворки: SSR, SSG, ISR (Недели 34–38, 15 уроков)

> React-трек → **Next.js** | Vue-трек → **Nuxt 3**

#### ⚛️ React-трек — Next.js:

| Неделя | Уроки   | Темы                                                                                                                                                                                                                                                                                  | Практика / ДЗ                                              |
| ------ | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **34** | 100–102 | Введение в Next.js: App Router, файловая маршрутизация, layouts, loading.tsx, error.tsx. Server Components vs Client Components. next/image, next/link, next/font. **Prisma ORM setup:** инсталляция, schema.prisma, типы данных, миграции (`npx prisma migrate dev`), Prisma Studio. | ДЗ: Страница блога (Next.js) + Prisma schema для блога     |
| **35** | 103–105 | Получение данных: fetch в Server Components, кеширование, revalidation. SSR, SSG (статический), ISR (revalidate). generateStaticParams, generateMetadata. **Prisma в Server Components:** запросы базы данных напрямую, отношения (relations), seed-скрипты.                          | ДЗ: Новостной сайт (SSG + ISR с данными из PostgreSQL)     |
| **36** | 106–108 | Server Actions: работа с формами, мутации. API Routes (route.ts). Middleware. **CRUD с Prisma:** создание, чтение, обновление, удаление через Server Actions. Валидация данных перед сохранением. Паттерны аутентификации (NextAuth.js / Auth.js).                                    | ДЗ: CRUD-приложение (Server Actions + Prisma + PostgreSQL) |
| **37** | 109–111 | Продвинутый Next.js: параллельные маршруты, перехватывающие маршруты. Streaming и Suspense. Динамические OG-изображения. Основы интернационализации (i18n).                                                                                                                           | ДЗ: E-commerce сайт (продвинутый роутинг)                  |
| **38** | 112–114 | Деплой: Vercel (продакшн), self-hosting (Node.js сервер). Переменные окружения, основы CI/CD. Мониторинг производительности.                                                                                                                                                          | Контрольная точка: деплой мета-фреймворка                  |

#### 💚 Vue-трек — Nuxt 3:

| Неделя | Уроки   | Темы                                                                                                                                                                                                                                                                                   | Практика / ДЗ                                          |
| ------ | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| **34** | 100–102 | Введение в Nuxt 4: файловая маршрутизация, layouts, pages, app.vue. Auto-imports (components, composables, utils). NuxtLink, NuxtImg. Nuxt DevTools. **Prisma ORM setup:** инсталляция, schema.prisma, типы данных, миграции (`npx prisma migrate dev`), Prisma Studio в Nuxt-проекте. | ДЗ: Страница блога (Nuxt 3) + Prisma schema для блога  |
| **35** | 103–105 | Получение данных: useFetch, useAsyncData, $fetch. SSR, SSG (nuxi generate), ISR (routeRules). Гибридный рендеринг. SEO: useHead, useSeoMeta. **Prisma в Nitro:** запросы БД на сервере через $fetch, отношения (relations), seed-скрипты, кеширование результатов.                     | ДЗ: Новостной сайт (SSG + ISR с данными из PostgreSQL) |
| **36** | 106–108 | Серверный движок (Nitro): API routes, server middleware, server utils. **CRUD с Prisma:** создание, чтение, обновление, удаление через Nitro API. Валидация данных перед сохранением. Аутентификация: nuxt-auth-utils. Серверная валидация.                                            | ДЗ: CRUD-приложение (Nitro + Prisma + PostgreSQL)      |
| **37** | 109–111 | Продвинутый Nuxt: модули, плагины, middleware (route/server). Компоненты NuxtUI v4. State: useState, интеграция Pinia. Nuxt Layers.                                                                                                                                                    | ДЗ: Дашборд-приложение (Nuxt modules)                  |
| **38** | 112–114 | Деплой: Vercel, Netlify, VPS (pm2 + nginx). nuxi build vs nuxi generate. Переменные окружения, основы CI/CD.                                                                                                                                                                           | Контрольная точка: деплой мета-фреймворка              |

### SEO, PWA и профессиональные инструменты (Недели 39–41, 9 уроков)

| Неделя | Уроки | Темы | Практика / ДЗ |
|--------|-------|------|---------------|
| **39** | 115–117 | SEO глубоко: meta-теги, Open Graph, Twitter Cards, JSON-LD structured data. Sitemap, robots.txt. Core Web Vitals: LCP, FID, CLS. Аудит Lighthouse. Чеклист технического SEO. | ДЗ: SEO-аудит + оптимизация |
| **40** | 118–120 | Основы PWA: Service Workers, Web App Manifest, офлайн-поддержка. Стратегии кеширования (Cache First, Network First, Stale While Revalidate). Введение в push-уведомления. Workbox / vite-plugin-pwa. | ДЗ: Офлайн-ready PWA-приложение |
| **41** | 121–123 | Профессиональные инструменты: ESLint + Prettier setup, Husky + lint-staged. Продвинутый Git: rebase, cherry-pick, stash, git flow. CI/CD: основы GitLab CI. Введение в Docker (для фронтенда). | ДЗ: CI/CD pipeline + Docker setup |

### Финальный проект (Недели 42–44, 9 уроков)

| Неделя | Уроки | Темы | Практика / ДЗ |
|--------|-------|------|---------------|
| **42** | 124–126 | Старт финального проекта: студент выбирает реальный проект. Планирование: написание ТЗ, вайрфрейм в Figma/Pencil, tech stack, схема БД. Настройка Git-репозитория, структура проекта. | План + вайрфрейм + репозиторий |
| **43** | 127–129 | Разработка проекта: самостоятельная работа + поддержка ментора. Сессии code review. Контроль прогресса. Исправление багов и оптимизация. | Спринт разработки |
| **44** | 130–132 | Завершение проекта и деплой. Написание README, обновление портфолио. Подготовка презентации. **ВЫПУСК:** Презентация проекта + вручение сертификата. | **ФИНАЛ: Презентация + Сертификат** |

---

## 6. Ресурсы и материалы

### 6.1 Основные ресурсы (бесплатные)

- **MDN Web Docs** (developer.mozilla.org) — самый надёжный справочник по HTML, CSS, JS
- **JavaScript.info** — самый полный учебник по JS (есть на русском)
- **TypeScript Handbook** (typescriptlang.org) — официальная документация TS
- **Официальная документация React** (react.dev) — обновлённая документация React
- **Vue.js docs** (vu2ejs.org) — документация Vue 3 Composition API
- **Next.js docs** (nextjs.org/docs) — документация App Router
- **Nuxt 3 docs** (nuxt.com/docs) — документация Nuxt 3
- **freeCodeCamp** — интерактивные упражнения и сертификаты

### 6.2 Платформы для практики

- **Frontend Mentor** (frontendmentor.io) — создание проектов по реальным макетам
- **Exercism.org** — упражнения по JS/TS с ментором
- **LeetCode / Codewars** — алгоритмические задачи (подготовка к собеседованиям)
- **CSS Battle** — CSS-челленджи

### 6.3 YouTube-каналы

**На английском:**

- **Traversy Media** — общий web dev → [youtube.com/@TraversyMedia](https://www.youtube.com/@TraversyMedia)
- **Fireship** — коротко и качественно → [youtube.com/@Fireship](https://www.youtube.com/@Fireship)
- **LearnVue** — уроки по Vue.js → [youtube.com/@LearnVue](https://www.youtube.com/@LearnVue)
- **Vue Mastery** — официальная учебная платформа Vue.js → [youtube.com/@VueMastery](https://www.youtube.com/@VueMastery)
- **Vue School** — курсы и уроки по Vue.js → [youtube.com/@VueSchool](https://www.youtube.com/@VueSchool)

**На русском:**

- **CodeHorizon** — уроки по web dev → [youtube.com/@code_horizon_school](https://www.youtube.com/@code_horizon_school)
- **Coding2GO** — туториалы по фронтенду → [youtube.com/@coding2go](https://www.youtube.com/@coding2go)
- **Listen IT** — IT и программирование → [youtube.com/@ListenIT_channel](https://www.youtube.com/@ListenIT_channel)
- **PurpleSchool | Антон Ларичев** — JS, TS, Node.js → [youtube.com/@PurpleSchool](https://www.youtube.com/@PurpleSchool)
- **Reactify | Frontend-разработка** — экосистема React → [youtube.com/@reactify-it](https://www.youtube.com/@reactify-it)
- **RED Group** — уроки по фронтенду → [youtube.com/@REDGroup](https://www.youtube.com/@REDGroup)
- **RED Group +** — дополнительный контент → [youtube.com/@REDGroupPlus](https://www.youtube.com/@REDGroupPlus)
- **senior_zone** — продвинутые темы → [youtube.com/@senior_zone](https://www.youtube.com/@senior_zone)
- **SIBERIA CAN CODE** — Frontend → [youtube.com/@siberiacancode](https://www.youtube.com/@siberiacancode)
- **Александр Ламков — Friendly Frontend** → [youtube.com/@AleksanderLamkov](https://www.youtube.com/@AleksanderLamkov)
- **Какие-то уроки [Frontend]** → [youtube.com/@kakieToYroki](https://www.youtube.com/@kakieToYroki)
- **Михаил Непомнящий** — веб-разработка → [youtube.com/@mishanep](https://www.youtube.com/@mishanep)
- **Владилен Минин** — JavaScript, React, Vue → [youtube.com/@VladilenMinin](https://www.youtube.com/@VladilenMinin)

### 6.4 Инструменты (Tools)

- **VS Code** (и форки: Cursor, Windsurf) + расширения: Prettier, ESLint, Volar (Vue), ES7 Snippets, Tailwind Intellisense
- **Git + GitLab** — контроль версий и портфолио
- **Figma / Pencil** (AI-powered инструмент для вайрфреймов) — работа с дизайн-макетами (важно для фриланса)
- **Chrome / Firefox** (и форки, например Zen Browser) DevTools + React/Vue DevTools — отладка и профилирование
- **Bruno** — тестирование API (open-source, offline-first)
- **Vercel / Netlify** — бесплатный деплой

### 6.5 Версии технологий (март 2026)

Актуальные версии технологий, используемых в курсе. Рекомендуется перепроверить версии перед началом курса.

| Технология | Версия | Сайт | Примечание |
|---|---|---|---|
| **Vue.js** | 3.5.x / 3.6-beta | [vuejs.org](https://vuejs.org) | Ожидается Vapor Mode. Composition API — стандарт |
| **React** | 19.2.0 | [react.dev](https://react.dev) | Server Components стабильны. React 19 — текущий стандарт |
| **TypeScript** | 5.9.3 | [typescriptlang.org](https://www.typescriptlang.org) | Strict mode — стандарт в курсе |
| **Vite** | 8.0.0 | [vite.dev](https://vite.dev) | Интеграция Rolldown (Rust-бандлер). Сборка в 10–30x быстрее |
| **Tailwind CSS** | 4.2.2 | [tailwindcss.com](https://tailwindcss.com) | CSS-first конфиг. tailwind.config.js больше не нужен |
| **SCSS (Dart Sass)** | 1.86.x | [sass-lang.com](https://sass-lang.com) | Node Sass deprecated. Только Dart Sass |
| **Next.js** | 16.1.x | [nextjs.org](https://nextjs.org) | App Router — стандарт. Server Actions стабильны |
| **Nuxt** | 4.1.3 | [nuxt.com](https://nuxt.com) | Nuxt 4 стабильный. Серверный движок Nitro 3 |
| **Vue Router** | 5.0.4 | [router.vuejs.org](https://router.vuejs.org) | File-based routing встроен в ядро. Data Loaders — экспериментально |
| **React Router** | 7.9.4 | [reactrouter.com](https://reactrouter.com) | Объединён с Remix. Multi-strategy routing |
| **Pinia** | 3.x | [pinia.vuejs.org](https://pinia.vuejs.org) | Поддержка Vue 2 убрана. Оптимизирован под Vue 3 |
| **Zustand** | 5.0.12 | [zustand.docs.pmnd.rs](https://zustand.docs.pmnd.rs) | Лёгкое управление состоянием React. Middleware, persist |
| **TanStack Query** | 5.90.3 | [tanstack.com/query](https://tanstack.com/query) | React Query + Vue Query. Кеширование, пагинация |
| **ESLint** | 9.x | [eslint.org](https://eslint.org) | Flat config (eslint.config.js) — стандарт |
| **Prettier** | 3.x | [prettier.io](https://prettier.io) | Используется с eslint-config-prettier |
| **Vitest** | 3.x | [vitest.dev](https://vitest.dev) | Нативный тест-раннер Vite. Альтернатива Jest |

> ⚠️ **Ключевые изменения:**
> - **Vite 8** — Rolldown (Rust-based) стал единственным бандлером. Вместо esbuild + Rollup.
> - **Tailwind CSS 4** — `tailwind.config.js` не нужен. Достаточно `@import "tailwindcss"` в CSS.
> - **Vue Router 5** — `unplugin-vue-router` встроен в ядро. File-based routing из коробки.
> - **Next.js 16** — Server Components + Server Actions полностью стабильны.
> - **Nuxt 4** — Стабильный релиз. Серверный движок Nitro 3.
> - **ESLint 9** — `.eslintrc` deprecated. Используется `eslint.config.js` (flat config).

---

## 7. Подготовка к фрилансу

Цель курса — не только научить писать код. Студенты на протяжении всего курса получают навыки, необходимые для работы на фрилансе:

**Портфолио (прогрессивное):** Каждый модульный проект добавляется в портфолио. К концу курса у студента будет 8–10 готовых проектов, задеплоенных и размещённых на GitLab.

**Профиль GitLab:** С 16-й недели все ДЗ и проекты пушатся на GitLab. Зелёный contribution graph — знак надёжности.

**Коммуникация с заказчиком (Модуль 3):** Как принимать и понимать ТЗ, искусство задавать вопросы, оценка сроков (estimation), сдача работы и получение фидбека.

**Платформы:** Upwork, Fiverr, Kwork, Telegram-группы (локальный рынок Узбекистана).

**Ценообразование:** Почасовая vs проектная оплата. Различия рынков Узбекистана и международного. Начальные расценки и стратегия роста.

**Резюме/CV:** Составление резюме frontend-разработчика, оптимизация LinkedIn-профиля, профессиональное оформление портфолио-сайта.

---

## 8. Гибридный формат

### Очный (офлайн) компонент:

- Основные занятия проводятся очно 3 раза в неделю (2–2.5 часа)
- Сессии pair programming — только в очном формате
- Защита модульных проектов (презентация) — очно
- После разделения на треки: группы React и Vue — отдельно или параллельно

### Онлайн-компонент:

- Записи уроков (видео) загружаются на онлайн-платформу
- Дополнительные материалы: статьи, видеоуроки, шпаргалки
- Telegram-группа — вопросы, сдача ДЗ, peer review
- Еженедельная онлайн Q&A-сессия (по желанию, 30–45 мин)
- Сдача ДЗ и code review через GitLab

### Рекомендуемые платформы:

**Видео:** YouTube (unlisted) или Google Drive
**Коммуникация:** Telegram-группа + канал (отдельно для React и Vue)
**Сдача ДЗ:** Через GitLab Merge Request
**Материалы уроков:** Obsidian vault (shared для студентов)
**Live coding:** VS Code Live Share (для pair programming)

---

## 9. Важные замечания

**Логика трек-системы:** Модуль 1 одинаков для всех. Выбор трека в Модуле 2 даёт студенту глубину. Если группа небольшая (10–15 человек), оба трека может вести один преподаватель параллельно. Для больших групп нужен отдельный преподаватель.

**Стратегия TypeScript:** TS преподаётся отдельным блоком в начале Модуля 2, затем постоянно используется в занятиях по фреймворку. Подход «выучил один раз — используешь везде».

**SCSS vs Tailwind:** Оба преподаются, потому что на фриланс-рынке востребованы оба. Знание обоих — конкурентное преимущество студента.

**Предотвращение отсева:** Самые опасные периоды: начало JavaScript (недели 9–11) и переход к фреймворку (недели 24–26). Стратегия: адаптация объёма ДЗ, усиление pair programming, индивидуальные менторские сессии.

**Гибкость темпа:** Если студенты быстро усваивают — можно добавить темы: тестирование, Storybook, монорепозитории. Если медленно — можно сократить блок мета-фреймворков.

**Двуязычный подход:** Занятия ведутся на узбекском, технические термины — на английском. Дополнительные объяснения — на русском. Цель: студент может самостоятельно читать документацию на английском.

**Выбор мета-фреймворка:** React-трек → Next.js (самый востребованный на рынке). Vue-трек → Nuxt 3 (стандартный мета-фреймворк экосистемы Vue).

**Объяснение SSR/SSG/ISR:** Эти темы преподаются на практике внутри мета-фреймворка, а не как отдельный теоретический блок. Студент учится применять SSR/SSG/ISR в реальном проекте.
