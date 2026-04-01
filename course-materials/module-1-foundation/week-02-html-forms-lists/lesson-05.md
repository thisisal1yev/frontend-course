# Урок 5: Формы — form, input, textarea, select, button

> **Модуль:** Модуль 1: FOUNDATION
> **Неделя:** 2 | **Урок:** 2 из 3
> **Длительность:** 2 часа
> **Трек:** Общий

---

## 🎯 Цели урока

По завершении урока студент сможет:
- [ ] Создавать HTML-формы с тегом `<form>` и атрибутами `action`, `method`
- [ ] Использовать `<input>`, `<textarea>`, `<select>`, `<button>`
- [ ] Связывать `<label>` с полями формы через `for` и `id`
- [ ] Группировать поля формы через `<fieldset>` и `<legend>`
- [ ] Объяснить разницу между `GET` и `POST` запросами

---

## 🔁 Разминка (0:00 – 0:10)

> Повторение урока 4:

1. В чём разница между `<ul>` и `<ol>`? Приведи пример использования каждого.
2. Какие теги нужны для создания таблицы? Назови минимум 5.
3. Что делает `colspan="2"`?

---

## 📖 Теория (0:10 – 0:50)

### Тег `<form>` — контейнер формы

Форма — это способ отправить данные от пользователя на сервер. Вход на сайт, регистрация, заказ, поиск — всё это формы.

```html
<form action="/submit" method="POST">
  <!-- Поля формы -->
</form>
```

**Атрибуты `<form>`:**

| Атрибут | Значение | Описание |
|---------|----------|----------|
| `action` | URL | Куда отправляются данные (путь или URL) |
| `method` | `GET` / `POST` | Метод HTTP-запроса |
| `novalidate` | — | Отключить браузерную валидацию |
| `enctype` | `multipart/form-data` | Нужен для загрузки файлов |

**GET vs POST:**
- `GET` — данные идут в URL: `https://example.com/search?q=javascript`. Используется для **поиска** (можно сохранить URL в закладки)
- `POST` — данные в теле запроса, не видны в URL. Используется для **логина, регистрации, оплаты**

> 💡 **Ключевой момент:** Для форм с паролями и личными данными — всегда `method="POST"`. Иначе пароль попадёт в URL и в логи сервера.

---

### `<input>` — поле ввода

`<input>` — самый versatile тег в формах. Его поведение меняется через атрибут `type`.

```html
<!-- Текстовое поле -->
<input type="text" name="username" placeholder="Введите имя">

<!-- Поле для email -->
<input type="email" name="email" placeholder="example@mail.com">

<!-- Поле для пароля -->
<input type="password" name="password" placeholder="Минимум 8 символов">

<!-- Чекбокс -->
<input type="checkbox" name="agree" id="agree">

<!-- Радиокнопки -->
<input type="radio" name="gender" value="male" id="male">
<input type="radio" name="gender" value="female" id="female">

<!-- Скрытое поле (не видно пользователю) -->
<input type="hidden" name="source" value="landing-page">

<!-- Кнопка отправки -->
<input type="submit" value="Отправить форму">
```

**Важные атрибуты `<input>`:**

| Атрибут | Описание |
|---------|----------|
| `type` | Тип поля (text, email, password, checkbox, radio, file...) |
| `name` | Имя поля — ключ при отправке на сервер |
| `value` | Значение по умолчанию |
| `placeholder` | Подсказка внутри поля |
| `required` | Поле обязательно для заполнения |
| `disabled` | Поле недоступно |
| `readonly` | Поле только для чтения |
| `min` / `max` | Минимум/максимум для числовых полей |
| `maxlength` | Максимальное количество символов |

---

### `<label>` — подпись для поля

`<label>` связывает текстовую подпись с полем. Кликнув на подпись, пользователь попадает в поле — это улучшает UX особенно для чекбоксов и радиокнопок.

```html
<!-- Способ 1: через атрибут for и id -->
<label for="username">Имя пользователя:</label>
<input type="text" id="username" name="username">

<!-- Способ 2: обернуть input в label -->
<label>
  Имя пользователя:
  <input type="text" name="username">
</label>

<!-- Для чекбокса — label делает кликаемой область текста -->
<input type="checkbox" id="agree" name="agree">
<label for="agree">Я согласен с условиями использования</label>
```

> ⚠️ **Частая ошибка:** Не связывать `<label>` с `<input>`. Без связи `for`↔`id` кликнуть на подпись не активирует поле. Это также нарушает доступность (скринридеры не смогут корректно прочитать форму).

---

### `<textarea>`, `<select>`, `<button>`

```html
<!-- Многострочное поле -->
<label for="message">Сообщение:</label>
<textarea id="message" name="message" rows="5" cols="40"
          placeholder="Напишите ваше сообщение..."></textarea>

<!-- Выпадающий список -->
<label for="city">Город:</label>
<select id="city" name="city">
  <option value="">-- Выберите город --</option>
  <option value="tashkent">Ташкент</option>
  <option value="samarkand">Самарканд</option>
  <option value="bukhara" selected>Бухара</option>  <!-- selected = выбрано по умолчанию -->
</select>

<!-- Группировка опций -->
<select name="course">
  <optgroup label="Frontend">
    <option value="react">React</option>
    <option value="vue">Vue.js</option>
  </optgroup>
  <optgroup label="Backend">
    <option value="node">Node.js</option>
    <option value="python">Python</option>
  </optgroup>
</select>

<!-- Кнопки -->
<button type="submit">Отправить</button>     <!-- Отправляет форму -->
<button type="reset">Сбросить</button>       <!-- Сбрасывает все поля -->
<button type="button">Просто кнопка</button> <!-- Ничего не делает без JS -->
```

> 💡 **Ключевой момент:** `<button>` гибче чем `<input type="submit">` — внутрь `<button>` можно вставить иконку, HTML. Предпочитай `<button>`.

---

### Группировка полей — `<fieldset>` и `<legend>`

```html
<form action="/register" method="POST">

  <fieldset>
    <legend>Личные данные</legend>
    <label for="fname">Имя:</label>
    <input type="text" id="fname" name="first_name" required>

    <label for="lname">Фамилия:</label>
    <input type="text" id="lname" name="last_name" required>
  </fieldset>

  <fieldset>
    <legend>Данные аккаунта</legend>
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>

    <label for="pass">Пароль:</label>
    <input type="password" id="pass" name="password" minlength="8" required>
  </fieldset>

  <button type="submit">Зарегистрироваться</button>

</form>
```

---

## ✏️ Практика #1 (0:50 – 1:20)

**Задание:** Создай файл `contact.html` — форма обратной связи

**Что нужно сделать:**
1. Создай `<form method="POST" action="/send">`
2. Добавь поле «Имя» (type="text", required)
3. Добавь поле «Email» (type="email", required)
4. Добавь выпадающий список «Тема» (5 вариантов)
5. Добавь `<textarea>` «Сообщение» (rows="6", required)
6. Добавь чекбокс «Согласен на обработку данных»
7. Добавь кнопку «Отправить» (button type="submit")
8. Каждое поле должно иметь `<label>` связанный через `for`/`id`

**Ожидаемый результат:**
```html
<form method="POST" action="/send">
  <label for="name">Ваше имя:</label>
  <input type="text" id="name" name="name" placeholder="Алибек" required>

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" placeholder="alibek@example.com" required>

  <label for="topic">Тема:</label>
  <select id="topic" name="topic">
    <option value="">-- Выберите тему --</option>
    <option value="question">Вопрос</option>
    <option value="bug">Сообщить об ошибке</option>
  </select>
  <!-- ... -->
</form>
```

> 🆘 **Подсказка:** Протестируй `required` — попробуй отправить форму с пустыми полями. Браузер должен показать сообщение об ошибке.

---

## ☕ Перерыв (1:20 – 1:30)

---

## 🔨 Практика #2 — Форма с группировкой (1:30 – 1:50)

**Задание:** Создай форму заявки на курс с использованием `<fieldset>` и `<legend>`

**Требования:**
- [ ] Форма разделена на 3 `<fieldset>`: «Личные данные», «Опыт», «Предпочтения»
- [ ] В «Личные данные»: имя, фамилия, дата рождения (`type="date"`), город (select)
- [ ] В «Опыт»: радиокнопки уровня (начинающий / средний / продвинутый), textarea «Расскажи о себе»
- [ ] В «Предпочтения»: 3 чекбокса — темы которые хочешь изучить
- [ ] Кнопки «Отправить» и «Сбросить»
- [ ] Все поля с `<label>`, обязательные с `required`

```html
<!-- Стартовый код -->
<form method="POST" action="/apply">

  <fieldset>
    <legend>Личные данные</legend>
    <!-- Добавь поля -->
  </fieldset>

  <fieldset>
    <legend>Ваш опыт</legend>
    <!-- Добавь радиокнопки -->
  </fieldset>

  <fieldset>
    <legend>Что хотите изучить</legend>
    <!-- Добавь чекбоксы -->
  </fieldset>

  <button type="submit">Подать заявку</button>
  <button type="reset">Очистить форму</button>

</form>
```

---

## 🏠 Домашнее задание (1:50 – 2:00)

### Задание: Форма «Обратная связь»

Создай файл `feedback.html` — профессиональную форму обратной связи.

**Технические требования:**
- [ ] `<form>` с `method="POST"` и `action`
- [ ] Минимум 6 разных типов полей: text, email, tel, date, select, textarea, checkbox
- [ ] Все поля с корректными `<label>` (связь через for/id)
- [ ] Обязательные поля отмечены `required`
- [ ] Минимум 1 `<fieldset>` с `<legend>`
- [ ] Кнопка отправки `<button type="submit">`

**Сдача:** GitLab MR до следующего урока

---

### 📊 Рубрика оценивания (0–10 баллов)

| Критерий | Макс. баллов | Описание |
|----------|-------------|----------|
| Типы полей | 3 | 6+ разных типов input/textarea/select использованы корректно |
| label связки | 3 | Каждое поле имеет label с корректным for/id |
| required и валидация | 2 | required на обязательных полях, браузер показывает ошибки |
| fieldset и legend | 1 | Группировка использована осмысленно |
| Дополнительно | 1 | Атрибуты placeholder, minlength, pattern, или красивая структура |

---

## 📚 Ресурсы

### Обязательно прочитать
- [MDN — HTML формы — первый урок](https://developer.mozilla.org/ru/docs/Learn/Forms/Your_first_form)
- [MDN — input](https://developer.mozilla.org/ru/docs/Web/HTML/Element/input)

### Видео
- [HTML Forms — Traversy Media](https://www.youtube.com/watch?v=fNcJuPIZ2WE)

### Практика
- [w3schools — HTML Forms](https://www.w3schools.com/html/html_forms.asp)

---

## 🗒️ Заметки преподавателя

> Внутренние заметки — не показывать студентам

**На что обратить внимание:**
- `<label for="">` — самая часто пропускаемая вещь. Заставь всех проверить: кликнуть на подпись и убедиться что курсор переходит в поле
- `name` атрибут обязателен для отправки данных — без него поле не попадёт в запрос
- Студенты часто используют `<input type="submit">` вместо `<button>` — объясни почему button гибче

**Live-coding план:**
1. Создай простую форму с одним полем и кнопкой
2. Отправь форму — покажи в DevTools вкладку Network как данные улетают (GET в URL, POST в теле)
3. Добавляй поля по одному, объясняя каждый тип
4. Покажи проблему: поле без `name` — данные не отправляются
5. Добавь `<fieldset>` в конце — студенты видят как форма «разбивается» на группы

**Связь с будущими темами:**
- Валидация форм через JavaScript — неделя 14, урок 42
- Отправка форм через Fetch API — неделя 15, урок 44
- CSS-стилизация форм — неделя 4–5
