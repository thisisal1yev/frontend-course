# Урок 6: Типы input. Итог: форма регистрации

> **Модуль:** Модуль 1: FOUNDATION
> **Неделя:** 2 | **Урок:** 3 из 3
> **Длительность:** 2 часа
> **Трек:** Общий

---

## 🎯 Цели урока

По завершении урока студент сможет:
- [ ] Использовать все ключевые типы `<input>`: number, range, date, color, file, search, url, tel
- [ ] Применять атрибуты валидации: `required`, `pattern`, `min`, `max`, `minlength`, `maxlength`
- [ ] Понять как браузер валидирует форму до отправки
- [ ] Собрать полноценную форму регистрации — итог второй недели

---

## 🔁 Разминка (0:00 – 0:10)

> Повторение урока 5:

1. Зачем нужен атрибут `name` у полей формы?
2. В чём разница между `method="GET"` и `method="POST"`?
3. Как правильно связать `<label>` с `<input>`? Покажи 2 способа.

---

## 📖 Теория (0:10 – 0:50)

### Полный список типов `<input>`

Браузер отображает разные элементы управления в зависимости от `type`. На мобильных устройствах также появляется соответствующая клавиатура.

```html
<!-- Числовые -->
<input type="number" name="age" min="1" max="120" step="1">
<input type="range" name="rating" min="1" max="10" value="5">

<!-- Дата и время -->
<input type="date" name="birthday">
<input type="time" name="start-time">
<input type="datetime-local" name="appointment">
<input type="month" name="period">
<input type="week" name="week">

<!-- Специализированные -->
<input type="email" name="email">            <!-- Валидирует формат email -->
<input type="url" name="website">            <!-- Валидирует формат URL -->
<input type="tel" name="phone">              <!-- Телефон (не валидирует — форматы разные) -->
<input type="search" name="q">              <!-- Поле поиска (кнопка очистки) -->
<input type="color" name="theme-color">     <!-- Цветовая палитра -->
<input type="file" name="avatar" accept="image/*">  <!-- Загрузка файла -->

<!-- Скрытые / сервисные -->
<input type="hidden" name="csrf_token" value="abc123">
<input type="submit" value="Отправить">
<input type="reset" value="Сбросить">
<input type="image" src="btn.png" alt="Отправить">  <!-- Картинка как кнопка -->
```

**На мобильных — автоматически правильная клавиатура:**
- `type="email"` → клавиатура с @
- `type="tel"` → цифровая клавиатура
- `type="url"` → клавиатура с .com, /
- `type="number"` → цифровая клавиатура

> 💡 **Ключевой момент:** Правильный `type` даёт бесплатную валидацию и улучшает UX на мобильных. Всегда думай: «Какие данные здесь вводятся?» — и выбирай type соответственно.

---

### Атрибуты валидации

Браузерная валидация — первая линия защиты. Она не заменяет серверную, но улучшает UX.

```html
<!-- required — поле обязательно -->
<input type="text" name="username" required>

<!-- minlength / maxlength — длина строки -->
<input type="text" name="username" minlength="3" maxlength="20">

<!-- min / max / step — для числовых и дат -->
<input type="number" name="quantity" min="1" max="100" step="1">
<input type="date" name="birthday" min="1990-01-01" max="2010-12-31">

<!-- pattern — регулярное выражение -->
<input type="text" name="username" pattern="[a-zA-Z0-9_]{3,20}"
       title="Только буквы, цифры и подчёркивание, 3–20 символов">

<!-- Примеры паттернов -->
<input type="tel" name="phone" pattern="\+998[0-9]{9}"
       placeholder="+998901234567">

<input type="text" name="postcode" pattern="[0-9]{6}"
       placeholder="100000">
```

**Псевдоклассы для валидации (CSS):**
```css
/* Браузер автоматически присваивает эти состояния */
input:valid   { border-color: green; }
input:invalid { border-color: red; }
input:required { background: #fff9c4; }
```

> ⚠️ **Частая ошибка:** Думать что `type="email"` проверяет реальность адреса. Он проверяет только **формат** (`x@x.x`). `abc@x.c` пройдёт валидацию, хотя email нереальный. Реальную проверку делают на сервере (отправляют письмо с подтверждением).

---

### `datalist` — подсказки для поля

```html
<!-- Список подсказок — autocomplete со своими вариантами -->
<label for="browser">Ваш браузер:</label>
<input type="text" id="browser" name="browser" list="browsers">

<datalist id="browsers">
  <option value="Chrome">
  <option value="Firefox">
  <option value="Safari">
  <option value="Edge">
  <option value="Opera">
</datalist>
```

`datalist` — это как `<select>`, но пользователь может написать своё значение. Хорошо для полей где есть популярные варианты но не ограниченный список.

---

### Атрибуты `autocomplete` и `autofocus`

```html
<!-- autocomplete — браузер предлагает сохранённые значения -->
<input type="email" name="email" autocomplete="email">
<input type="tel" name="phone" autocomplete="tel">
<input type="password" name="password" autocomplete="new-password">

<!-- Стандартные значения autocomplete: -->
<!-- name, email, tel, url, username, new-password, current-password,
     street-address, postal-code, country, cc-number (карта), bday (день рождения) -->

<!-- autofocus — курсор сразу в этом поле при загрузке страницы -->
<input type="text" name="search" autofocus placeholder="Поиск...">
```

---

## ✏️ Практика #1 (0:50 – 1:20)

**Задание:** Создай файл `profile.html` — форма заполнения профиля с разными типами input

**Что нужно сделать:**
1. Имя пользователя: `type="text"`, `minlength="3"`, `maxlength="20"`, `pattern="[a-zA-Z0-9_]+"`, `required`
2. Email: `type="email"`, `required`, `autocomplete="email"`
3. Дата рождения: `type="date"`, `min="1980-01-01"`, `max="2010-12-31"`
4. Телефон: `type="tel"`, `pattern="\+[0-9]{11,12}"`, `placeholder="+998901234567"`
5. Сайт/портфолио: `type="url"`, `placeholder="https://yoursite.com"`
6. Уровень опыта: `type="range"`, `min="0"`, `max="100"`, `step="10"`
7. Любимый цвет темы: `type="color"`, `value="#4a90e2"`
8. Аватар: `type="file"`, `accept="image/png, image/jpeg"`

**Ожидаемый результат:** Форма с 8 полями, все с `<label>`. Протестируй валидацию каждого поля.

> 🆘 **Подсказка:** Добавь `<output>` рядом с `range` чтобы отображать текущее значение: `<output for="experience">50</output>` (значение обновляется через JS позже, пока просто выведи дефолтное).

---

## ☕ Перерыв (1:20 – 1:30)

---

## 🔨 Практика #2 — Сборка формы регистрации (1:30 – 1:50)

**Задание:** Начни собирать финальную форму регистрации из домашнего задания

**Требования:**
- [ ] `<form>` с `method="POST"` и `action="/register"`, `novalidate` (будем валидировать через JS в будущем)
- [ ] Секция «Аккаунт»: username (text, pattern), email, password, confirm-password
- [ ] Секция «О себе»: имя, фамилия, дата рождения, страна (select со списком), город (datalist)
- [ ] Секция «Настройки»: язык интерфейса (select), уведомления (checkbox), согласие с правилами (checkbox, required)
- [ ] Кнопка «Создать аккаунт»

```html
<!-- Стартовый код -->
<!DOCTYPE html>
<html lang="uz">
  <head>
    <meta charset="UTF-8">
    <title>Регистрация</title>
  </head>
  <body>
    <h1>Создать аккаунт</h1>
    <form method="POST" action="/register">
      <fieldset>
        <legend>Данные аккаунта</legend>
        <!-- Заполни -->
      </fieldset>
      <!-- Добавь ещё fieldset -->
    </form>
  </body>
</html>
```

---

## 🏠 Домашнее задание (1:50 – 2:00)

### Задание: Форма регистрации — финал недели 2

Создай файл `register.html` — полноценная форма регистрации нового пользователя.

**Технические требования:**
- [ ] `<form method="POST" action="/register">`
- [ ] Минимум 10 полей с разными типами: text, email, password, date, tel, select, checkbox, radio, file
- [ ] Username: `pattern="[a-zA-Z0-9_]{3,20}"` с подсказкой `title`
- [ ] Password: `minlength="8"`, `required`
- [ ] Поле подтверждения пароля (confirm-password)
- [ ] Все поля с `<label>` (корректный for/id)
- [ ] Форма разбита минимум на 2 `<fieldset>`
- [ ] Чекбокс «Согласен с условиями использования» — `required`
- [ ] Кнопки: «Зарегистрироваться» (submit) и «Сбросить» (reset)
- [ ] Атрибуты `autocomplete` на полях email и password

**Сдача:** GitLab MR до следующего урока

---

### 📊 Рубрика оценивания (0–10 баллов)

| Критерий | Макс. баллов | Описание |
|----------|-------------|----------|
| Разнообразие типов | 3 | Минимум 8 разных типов использованы корректно |
| Валидация | 3 | required, pattern, minlength/maxlength — работает в браузере |
| UX и структура | 2 | fieldset, label, placeholder, autocomplete — всё на месте |
| Качество кода | 1 | Отступы, комментарии, осмысленные name-атрибуты |
| Дополнительно | 1 | datalist, output для range, кастомный стиль через CSS (если знаешь) |

---

## 📚 Ресурсы

### Обязательно прочитать
- [MDN — Типы input](https://developer.mozilla.org/ru/docs/Web/HTML/Element/input#input_types)
- [MDN — Валидация форм](https://developer.mozilla.org/ru/docs/Learn/Forms/Form_validation)

### Видео
- [HTML Input Types — Web Dev Simplified](https://www.youtube.com/watch?v=frAGrGN00OA)

### Практика
- [HTML5 Форм — caniuse.com](https://caniuse.com/) — проверяй поддержку браузерами

---

## 🗒️ Заметки преподавателя

> Внутренние заметки — не показывать студентам

**На что обратить внимание:**
- `type="number"` не работает для телефонов — начинающий +998 не число. Показывай `type="tel"` с `pattern`
- `pattern` работает только если поле не пустое (кроме `required`). Расскажи об этой ловушке
- Студенты часто делают `type="text"` для email — объясни бесплатный UX на mobile
- Разница password и new-password в `autocomplete` — важно для менеджеров паролей

**Live-coding план:**
1. Покажи `type="date"` — браузеры отрисовывают по-разному, открой в Chrome и Firefox
2. Создай поле с `pattern`, специально введи неправильное значение — покажи браузерную ошибку
3. Добавь `datalist` — покажи как работает автодополнение
4. Открой DevTools → Elements, покажи псевдоклассы `:valid` / `:invalid` в Styles

**Связь с будущими темами:**
- `accept="image/*"` на файловом input + чтение файла через FileReader API — неделя 14
- Валидация форм через JavaScript (без атрибутов) — урок 42
- Отправка данных формы через fetch — урок 44
