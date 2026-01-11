# Решение: Упражнение 6.1 — Работа с API

## HTML + CSS + JavaScript

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Пользователи</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, sans-serif;
            background: #f5f5f5;
            padding: 40px 20px;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
        }
        
        h1 {
            text-align: center;
            margin-bottom: 30px;
        }
        
        #loading {
            text-align: center;
            font-size: 18px;
            color: #666;
            padding: 40px;
        }
        
        .user-card {
            background: white;
            border-radius: 8px;
            padding: 20px;
            margin-bottom: 15px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
        }
        
        .user-card h2 {
            color: #2c3e50;
            margin-bottom: 10px;
        }
        
        .user-card p {
            margin-bottom: 5px;
            color: #555;
        }
        
        #error {
            text-align: center;
            color: #e74c3c;
            padding: 20px;
            background: #fadbd8;
            border-radius: 8px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Список пользователей</h1>
        <div id="loading">Загрузка...</div>
        <div id="users"></div>
        <div id="error" style="display: none;"></div>
    </div>
    
    <script>
        loadUsers();
        
        async function loadUsers() {
            const loadingEl = document.getElementById('loading');
            const usersEl = document.getElementById('users');
            const errorEl = document.getElementById('error');
            
            try {
                const response = await fetch('https://jsonplaceholder.typicode.com/users');
                
                if (!response.ok) {
                    throw new Error(`Ошибка ${response.status}`);
                }
                
                const users = await response.json();
                loadingEl.style.display = 'none';
                
                users.forEach(user => {
                    const card = document.createElement('div');
                    card.className = 'user-card';
                    card.innerHTML = `
                        <h2>${user.name}</h2>
                        <p><strong>Email:</strong> ${user.email}</p>
                        <p><strong>Город:</strong> ${user.address.city}</p>
                    `;
                    usersEl.appendChild(card);
                });
                
            } catch (error) {
                loadingEl.style.display = 'none';
                errorEl.textContent = 'Ошибка загрузки: ' + error.message;
                errorEl.style.display = 'block';
            }
        }
    </script>
</body>
</html>
```

---

## Ключевые моменты

### 1. Загрузка данных

```javascript
const response = await fetch('https://jsonplaceholder.typicode.com/users');
const users = await response.json();
```

### 2. Обработка ошибок

```javascript
try {
    const response = await fetch(url);
    if (!response.ok) {
        throw new Error(`Ошибка ${response.status}`);
    }
    const data = await response.json();
} catch (error) {
    console.error('Ошибка:', error);
}
```

---

## Проверка

- [ ] При открытии страницы показывается "Загрузка..."
- [ ] После загрузки отображаются все 10 пользователей
- [ ] Данные отформатированы (имя, email, город)
- [ ] При ошибке показывается сообщение
