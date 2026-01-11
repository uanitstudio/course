# Модуль 4: Технологический фундамент

## Цели модуля

- Изучить основы HTML для создания структуры страниц
- Освоить CSS для стилизации интерфейсов
- Изучить JavaScript для добавления интерактивности
- Понять взаимосвязь трёх технологий

---

## 1. HTML — структура страниц

### 1.1 Что такое HTML

HTML (HyperText Markup Language) — язык разметки для создания структуры веб-страниц. Использует **теги** для определения элементов.

### 1.2 Базовая структура

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Моя страница</title>
</head>
<body>
    <!-- Содержимое страницы -->
</body>
</html>
```

### 1.3 Основные теги

**Заголовки:**
```html
<h1>Главный заголовок</h1>
<h2>Подзаголовок второго уровня</h2>
<h3>Подзаголовок третьего уровня</h3>
```

**Абзацы и текст:**
```html
<p>Это абзац текста.</p>
<span>Строчный элемент</span>
<div>Блочный элемент</div>
```

**Ссылки:**
```html
<a href="https://google.com">Перейти на Google</a>
```

**Изображения:**
```html
<img src="image.jpg" alt="Описание картинки">
```

**Списки:**
```html
<ul>
    <li>Пункт 1</li>
    <li>Пункт 2</li>
</ul>

<ol>
    <li>Первый пункт</li>
    <li>Второй пункт</li>
</ol>
```

### 1.4 Формы

```html
<form action="/submit" method="POST">
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>
    
    <label for="password">Пароль:</label>
    <input type="password" id="password" name="password">
    
    <button type="submit">Отправить</button>
</form>
```

### 1.5 Семантическая вёрстка

Используйте осмысленные теги:

```html
<header>Шапка сайта</header>
<nav>Навигация</nav>
<main>Основное содержимое</main>
<article>Статья/запись</article>
<section>Раздел документа</section>
<aside>Боковая панель</aside>
<footer>Подвал сайта</footer>
```

---

## 2. CSS — стилизация

### 2.1 Что такое CSS

CSS (Cascading Style Sheets) — язык для описания внешнего вида HTML-элементов.

### 2.2 Подключение CSS

```html
<!-- Внешний файл (рекомендуется) -->
<link rel="stylesheet" href="styles.css">

<!-- Встроенные стили -->
<style>
    p { color: blue; }
</style>

<!-- Инлайновые стили (избегать) -->
<p style="color: red;">Текст</p>
```

### 2.3 Синтаксис CSS

```css
селектор {
    свойство: значение;
}
```

### 2.4 Селекторы

```css
/* По тегу */
p { color: blue; }

/* По классу */
.button { background: blue; }

/* По id */
#header { font-size: 24px; }

/* По вложенности */
nav a { text-decoration: none; }

/* Несколько селекторов */
h1, h2, h3 { margin: 0; }
```

### 2.5 Блочная модель

```
┌─────────────────────────────────────┐
│            margin (внешний отступ)  │
│  ┌───────────────────────────────┐  │
│  │      border (граница)         │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │   padding (внутренний  │  │  │
│  │  │      отступ)            │  │  │
│  │  │  ┌───────────────────┐  │  │  │
│  │  │  │   content (контент)│  │  │  │
│  │  │  └───────────────────┘  │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

```css
.box {
    width: 200px;      /* ширина контента */
    padding: 20px;     /* внутренний отступ */
    border: 1px solid #000;  /* граница */
    margin: 10px;      /* внешний отступ */
}
```

### 2.6 Flexbox — раскладка

```css
.container {
    display: flex;
    justify-content: center;    /* по горизонтали */
    align-items: center;        /* по вертикали */
    gap: 10px;                  /* отступ между элементами */
}

.item {
    flex: 1;  /* занимает доступное место */
}
```

### 2.7 Цвета и шрифты

```css
/* Цвета */
.element {
    color: #ff0000;         /* hex */
    color: rgb(255, 0, 0);  /* rgb */
    color: red;             /* имя */
    background: #f0f0f0;
}

/* Шрифты */
.text {
    font-family: Arial, sans-serif;
    font-size: 16px;
    font-weight: bold;
    line-height: 1.5;
}
```

### 2.8 Адаптивность

```css
/* Базовые стили */
.container {
    width: 100%;
}

/* Планшет и выше */
@media (min-width: 768px) {
    .container {
        width: 750px;
    }
}

/* Десктоп */
@media (min-width: 1200px) {
    .container {
        width: 1170px;
    }
}
```

---

## 3. JavaScript — интерактивность

### 3.1 Что такое JavaScript

JavaScript — язык программирования для создания интерактивных веб-страниц. Выполняется в браузере.

### 3.2 Подключение

```html
<!-- Внешний файл (рекомендуется) -->
<script src="script.js"></script>

<!-- Встроенный скрипт -->
<script>
    console.log('Привет!');
</script>
```

### 3.3 Переменные

```javascript
// Современный способ (ES6+)
const name = 'Иван';        // константа
let age = 25;               // переменная

// Старый способ (избегать)
var oldStyle = 'устарело';
```

### 3.4 Типы данных

```javascript
// Строка
const str = 'Привет';

// Число
const num = 42;
const pi = 3.14;

// Булево значение
const isActive = true;
const isDisabled = false;

// Массив
const fruits = ['яблоко', 'банан', 'апельсин'];

// Объект
const user = {
    name: 'Иван',
    age: 25,
    isAdmin: true
};
```

### 3.5 Функции

```javascript
// Функциональное выражение
function greet(name) {
    return 'Привет, ' + name + '!';
}

// Стрелочная функция (ES6+)
const greetArrow = (name) => {
    return `Привет, ${name}!`;
};

// Краткая форма
const add = (a, b) => a + b;
```

### 3.6 Условия

```javascript
const age = 18;

if (age >= 18) {
    console.log('Совершеннолетний');
} else {
    console.log('Несовершеннолетний');
}

// Тернарный оператор
const status = age >= 18 ? 'adult' : 'minor';
```

### 3.7 Циклы

```javascript
// Цикл по массиву
const fruits = ['яблоко', 'банан', 'апельсин'];

for (let i = 0; i < fruits.length; i++) {
    console.log(fruits[i]);
}

// forEach
fruits.forEach(fruit => console.log(fruit));

// for...of (современный)
for (const fruit of fruits) {
    console.log(fruit);
}
```

### 3.8 Работа с DOM

```javascript
// Найти элемент
const button = document.querySelector('#myButton');
const inputs = document.querySelectorAll('input');

// Изменить содержимое
button.textContent = 'Нажми меня';

// Изменить стиль
button.style.backgroundColor = 'blue';

// Добавить обработчик события
button.addEventListener('click', () => {
    console.log('Клик!');
});

// Создать элемент
const newDiv = document.createElement('div');
newDiv.textContent = 'Новый элемент';
document.body.appendChild(newDiv);
```

### 3.9 Асинхронность

```javascript
// fetch — получение данных с сервера
fetch('https://api.example.com/data')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));

// async/await (современный подход)
async function getData() {
    try {
        const response = await fetch('https://api.example.com/data');
        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error('Ошибка:', error);
    }
}
```

---

## 4. Связь HTML, CSS и JavaScript

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>TODO Приложение</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>Мои задачи</h1>
        <form id="todoForm">
            <input type="text" id="todoInput" placeholder="Новая задача">
            <button type="submit">Добавить</button>
        </form>
        <ul id="todoList"></ul>
    </div>
    
    <script src="app.js"></script>
</body>
</html>
```

```css
/* style.css */
.container {
    max-width: 600px;
    margin: 0 auto;
    padding: 20px;
}

li {
    padding: 10px;
    margin: 5px 0;
    background: #f5f5f5;
}
```

```javascript
// app.js
const form = document.getElementById('todoForm');
const input = document.getElementById('todoInput');
const list = document.getElementById('todoList');

form.addEventListener('submit', (e) => {
    e.preventDefault();
    
    const text = input.value.trim();
    if (text) {
        const li = document.createElement('li');
        li.textContent = text;
        list.appendChild(li);
        input.value = '';
    }
});
```

---

## 5. Чеклист модуля

- [ ] Создаю HTML-страницы с семантическими тегами
- [ ] Понимаю блочную модель CSS
- [ ] Использую Flexbox для раскладки
- [ ] Работаю с селекторами CSS
- [ ] Пишу JavaScript-функции
- [ ] Нахожу и изменяю элементы DOM
- [ ] Обрабатываю события (клики, отправка форм)
- [ ] Использую fetch для API-запросов

---

## Дополнительные ресурсы

- [MDN Web Docs](https://developer.mozilla.org) — документация по HTML/CSS/JS
- [CSS-Tricks Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [JavaScript.info](https://javascript.info) — современный учебник JS
- [Flexbox Froggy](https://flexboxfroggy.com) — игра для изучения Flexbox
