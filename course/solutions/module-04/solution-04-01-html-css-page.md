# Решение: Упражнение 4.1 — Верстаем страницу

## HTML-код (about.html)

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Обо мне</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <nav>
            <span>Моё портфолио</span>
        </nav>
    </header>
    
    <main>
        <section class="about">
            <h2>Обо мне</h2>
            <p>Привет! Меня зовут [Ваше имя].</p>
            <p>Я учусь вайб-кодингу.</p>
        </section>
        
        <section class="skills">
            <h2>Мои навыки</h2>
            <ul class="skills-list">
                <li>HTML/CSS</li>
                <li>JavaScript</li>
                <li>Git</li>
            </ul>
        </section>
        
        <section class="contacts">
            <h2>Контакты</h2>
            <p>Email: ваш@email.com</p>
        </section>
    </main>
    
    <footer>
        <p>&copy; 2025 Моё портфолио</p>
    </footer>
</body>
</html>
```

## CSS-код (style.css)

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    background: #f5f5f5;
    line-height: 1.6;
}

header {
    background: #2c3e50;
    color: white;
    padding: 15px 20px;
}

main {
    max-width: 800px;
    margin: 0 auto;
    padding: 30px 20px;
}

section {
    background: white;
    border-radius: 8px;
    padding: 25px;
    margin-bottom: 20px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

h2 {
    color: #2c3e50;
    margin-bottom: 15px;
    border-bottom: 2px solid #3498db;
    padding-bottom: 10px;
}

.skills-list {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    list-style: none;
}

.skills-list li {
    background: #3498db;
    color: white;
    padding: 8px 16px;
    border-radius: 20px;
}

footer {
    text-align: center;
    padding: 20px;
    color: #666;
}

/* Адаптивность */
@media (max-width: 600px) {
    main {
        padding: 15px;
    }
    
    section {
        padding: 15px;
    }
}
```

---

## Проверка

- [ ] Использованы семантические теги: header, main, section, footer
- [ ] Страница имеет все три секции
- [ ] CSS-файл подключён
- [ ] Flexbox используется для списка навыков
- [ ] Адаптивность работает (media query)
