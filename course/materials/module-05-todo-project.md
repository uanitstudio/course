# Модуль 5: Первый проект — TODO-приложение

## Цели модуля

- Создать полноценное TODO-приложение с нуля
- Применить все изученные технологии (HTML, CSS, JS)
- Освоить итеративную разработку с AI
- Опубликовать проект в интернете

---

## 1. Описание проекта

### 1.1 Что мы создаём

Простое TODO-приложение для управления задачами.

### 1.2 Функциональность

**Обязательная:**
- Добавление новой задачи
- Отметка выполненной задачи
- Удаление задачи
- Сохранение в localStorage (данные не теряются при обновлении)

**Дополнительная:**
- Редактирование задачи
- Фильтрация (все/активные/завершённые)
- Счётчик оставшихся задач
- Анимации

### 1.3 Этапы разработки

```
Этап 1 → Структура проекта
Этап 2 → HTML-разметка
Этап 3 → CSS-стилизация
Этап 4 → JS: добавление задач
Этап 5 → JS: отметка выполнения
Этап 6 → JS: удаление задач
Этап 7 → JS: localStorage
Этап 8 → JS: фильтрация (дополнительно)
Этап 9 → Публикация
```

---

## 2. Этап 1: Структура проекта

### 2.1 Создайте папку проекта

```bash
mkdir todo-app
cd todo-app
```

### 2.2 Создайте структуру файлов

```
todo-app/
├── index.html
├── style.css
├── app.js
└── README.md
```

### 2.3 Инициализируйте Git

```bash
git init
git add .
git commit -m "init: начальная структура проекта"
```

---

## 3. Этап 2: HTML-разметка

### 3.1 Базовый HTML

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TODO List</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>Мои задачи</h1>
        
        <form id="todoForm">
            <input 
                type="text" 
                id="todoInput" 
                placeholder="Что нужно сделать?"
                autocomplete="off"
            >
            <button type="submit">Добавить</button>
        </form>
        
        <ul id="todoList"></ul>
    </div>
    
    <script src="app.js"></script>
</body>
</html>
```

### 3.2 Проверка

Откройте `index.html` в браузере — должна появиться форма с полем ввода и кнопкой.

---

## 4. Этап 3: CSS-стилизация

### 4.1 Базовые стили

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    background: #f5f5f5;
    min-height: 100vh;
    padding: 40px 20px;
}

.container {
    max-width: 500px;
    margin: 0 auto;
    background: white;
    border-radius: 8px;
    padding: 30px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

h1 {
    text-align: center;
    color: #333;
    margin-bottom: 30px;
}

#todoForm {
    display: flex;
    gap: 10px;
    margin-bottom: 30px;
}

#todoInput {
    flex: 1;
    padding: 12px 16px;
    border: 2px solid #e0e0e0;
    border-radius: 6px;
    font-size: 16px;
    transition: border-color 0.3s;
}

#todoInput:focus {
    outline: none;
    border-color: #3498db;
}

button[type="submit"] {
    padding: 12px 24px;
    background: #3498db;
    color: white;
    border: none;
    border-radius: 6px;
    font-size: 16px;
    cursor: pointer;
    transition: background 0.3s;
}

button[type="submit"]:hover {
    background: #2980b9;
}

#todoList {
    list-style: none;
}

.todo-item {
    display: flex;
    align-items: center;
    padding: 12px 16px;
    border-bottom: 1px solid #eee;
    gap: 12px;
}

.todo-item:last-child {
    border-bottom: none;
}

.todo-item.completed .todo-text {
    text-decoration: line-through;
    color: #999;
}

.todo-checkbox {
    width: 20px;
    height: 20px;
    cursor: pointer;
}

.todo-text {
    flex: 1;
    font-size: 16px;
    color: #333;
}

.delete-btn {
    padding: 6px 12px;
    background: #e74c3c;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
    transition: background 0.3s;
}

.delete-btn:hover {
    background: #c0392b;
}
```

---

## 5. Этап 4-7: JavaScript логика

### 5.1 Промпты для AI-ассистента

**Шаг 4 — Добавление задач:**

```text
В файле app.js напиши код для:
1. Найти форму #todoForm и список #todoList
2. Добавить обработчик submit на форму
3. При отправке формы:
   - Получить текст из input
   - Если текст не пустой:
     * Создать элемент li с классом todo-item
     * Добавить в список
     * Очистить input
```

**Шаг 5 — Отметка выполнения:**

```text
Добавь в app.js:
1. При создании элемента li добавить checkbox
2. Добавить обработчик change на checkbox
3. При изменении переключать класс completed на li
```

**Шаг 6 — Удаление задач:**

```text
Добавь в app.js:
1. При создании элемента добавить кнопку "Удалить"
2. Добавить обработчик click на кнопку
3. При клике удалять li из списка
```

**Шаг 7 — localStorage:**

```text
Добавь в app.js:
1. Создать массив tasks для хранения задач
2. При добавлении задачи добавлять в массив и сохранять в localStorage
3. При загрузке страницы читать из localStorage и отображать
4. При удалении/изменении обновлять localStorage
```

### 5.2 Полный код JavaScript (референс)

```javascript
// Получаем элементы
const form = document.getElementById('todoForm');
const input = document.getElementById('todoInput');
const list = document.getElementById('todoList');

// Загружаем задачи из localStorage
let tasks = JSON.parse(localStorage.getItem('tasks')) || [];

// Функция сохранения в localStorage
function saveTasks() {
    localStorage.setItem('tasks', JSON.stringify(tasks));
}

// Функция создания HTML задачи
function renderTask(task) {
    const li = document.createElement('li');
    li.className = `todo-item ${task.completed ? 'completed' : ''}`;
    
    li.innerHTML = `
        <input type="checkbox" class="todo-checkbox" ${task.completed ? 'checked' : ''}>
        <span class="todo-text">${escapeHtml(task.text)}</span>
        <button class="delete-btn">Удалить</button>
    `;
    
    // Обработчик checkbox
    const checkbox = li.querySelector('.todo-checkbox');
    checkbox.addEventListener('change', () => {
        const index = tasks.findIndex(t => t.id === task.id);
        tasks[index].completed = checkbox.checked;
        li.classList.toggle('completed', checkbox.checked);
        saveTasks();
    });
    
    // Обработчик удаления
    const deleteBtn = li.querySelector('.delete-btn');
    deleteBtn.addEventListener('click', () => {
        tasks = tasks.filter(t => t.id !== task.id);
        li.remove();
        saveTasks();
    });
    
    return li;
}

// Экранирование HTML (защита от XSS)
function escapeHtml(text) {
    const div = document.createElement('div');
    div.textContent = text;
    return div.innerHTML;
}

// Рендерим все задачи при загрузке
tasks.forEach(task => {
    list.appendChild(renderTask(task));
});

// Обработчик формы
form.addEventListener('submit', (e) => {
    e.preventDefault();
    
    const text = input.value.trim();
    if (!text) return;
    
    const newTask = {
        id: Date.now(),
        text: text,
        completed: false
    };
    
    tasks.push(newTask);
    list.appendChild(renderTask(newTask));
    saveTasks();
    
    input.value = '';
});
```

---

## 6. Этап 8: Дополнительная функциональность

### 6.1 Фильтрация

```text
Добавь элементы управления фильтрацией:
- Кнопки "Все", "Активные", "Завершённые"
- При клике показывать только нужные задачи
- Добавить класс active на выбранную кнопку
```

### 6.2 Счётчик задач

```text
Добавь элемент для отображения количества активных задач.
Обновляй счётчик при каждом изменении.
```

---

## 7. Этап 9: Публикация

### 7.1 GitHub Pages

1. Создайте репозиторий на GitHub
2. Загрузите код:

```bash
git remote add origin https://github.com/username/todo-app.git
git push -u origin main
```

3. Перейдите в репозиторий → Settings → Pages
4. В Source выберите "main" → Save

### 7.2 Netlify

1. Зарегистрируйтесь на [netlify.com](https://netlify.com)
2. Перетащите папку `todo-app` в область деплоя
3. Получите ссылку на сайт

### 7.3 Vercel

1. Установите CLI: `npm i -g vercel`
2. В папке проекта: `vercel`
3. Следуйте инструкциям

---

## 8. Чеклист проекта

- [ ] Структура проекта создана
- [ ] HTML-разметка готова
- [ ] CSS-стили применены
- [ ] JS: добавление задач работает
- [ ] JS: отметка выполнения работает
- [ ] JS: удаление задач работает
- [ ] JS: localStorage сохранение работает
- [ ] Код закоммичен в Git
- [ ] Проект опубликован

---

## Дополнительные ресурсы

- [localStorage MDN](https://developer.mozilla.org/ru/docs/Web/API/Window/localStorage)
- [GitHub Pages](https://pages.github.com)
- [Netlify Drop](https://app.netlify.com/drop)
