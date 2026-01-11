# Решение: Упражнение 5.1 — TODO-приложение

## HTML (index.html)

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

## CSS (style.css)

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, sans-serif;
    background: #f0f2f5;
    min-height: 100vh;
    padding: 40px 20px;
}

.container {
    max-width: 500px;
    margin: 0 auto;
    background: white;
    border-radius: 12px;
    padding: 30px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
}

h1 {
    text-align: center;
    margin-bottom: 25px;
}

#todoForm {
    display: flex;
    gap: 10px;
    margin-bottom: 25px;
}

#todoInput {
    flex: 1;
    padding: 14px;
    border: 2px solid #e0e0e0;
    border-radius: 8px;
    font-size: 16px;
}

#todoInput:focus {
    outline: none;
    border-color: #3498db;
}

button[type="submit"] {
    padding: 14px 24px;
    background: #3498db;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
}

#todoList {
    list-style: none;
}

.todo-item {
    display: flex;
    align-items: center;
    padding: 14px;
    border-bottom: 1px solid #eee;
    gap: 12px;
    cursor: pointer;
}

.todo-item.completed .todo-text {
    text-decoration: line-through;
    color: #999;
}

.delete-btn {
    padding: 8px 14px;
    background: #e74c3c;
    color: white;
    border: none;
    border-radius: 6px;
    cursor: pointer;
}
```

## JavaScript (app.js)

```javascript
const form = document.getElementById('todoForm');
const input = document.getElementById('todoInput');
const list = document.getElementById('todoList');

form.addEventListener('submit', (e) => {
    e.preventDefault();
    
    const text = input.value.trim();
    if (!text) return;
    
    addTask(text);
    input.value = '';
});

function addTask(text) {
    const li = document.createElement('li');
    li.className = 'todo-item';
    
    const span = document.createElement('span');
    span.className = 'todo-text';
    span.textContent = text;
    
    const deleteBtn = document.createElement('button');
    deleteBtn.className = 'delete-btn';
    deleteBtn.textContent = 'Удалить';
    
    li.addEventListener('click', () => {
        li.classList.toggle('completed');
    });
    
    deleteBtn.addEventListener('click', (e) => {
        e.stopPropagation();
        li.remove();
    });
    
    li.appendChild(span);
    li.appendChild(deleteBtn);
    list.appendChild(li);
}
```

---

## Проверка

- [ ] При вводе текста и нажатии "Добавить" задача появляется
- [ ] Клик на задачу зачёркивает её
- [ ] Повторный клик убирает зачёркивание
- [ ] Кнопка "Удалить" удаляет задачу
