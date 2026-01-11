# Модуль 6: API-интеграция

## Цели модуля

- Понять принципы работы API
- Научиться делать HTTP-запросы с помощью fetch
- Обрабатывать ошибки при работе с сетью
- Создать приложение с интеграцией внешнего API

---

## 1. Что такое API

### 1.1 Определение

API (Application Programming Interface) — это способ обмена данными между программами. Веб-API использует HTTP-запросы для получения и отправки данных.

### 1.2 Как работает API

```
Ваше приложение          API Сервер
      │                      │
      │  GET /api/weather    │
      │─────────────────────>│
      │                      │
      │  { "temp": 15,      │
      │    "city": "Moscow" }│
      │<─────────────────────│
      │                      │
```

### 1.3 Типы HTTP-запросов

| Метод | Описание | Пример |
|-------|----------|--------|
| GET | Получить данные | Загрузка списка пользователей |
| POST | Создать данные | Регистрация нового пользователя |
| PUT | Обновить данные | Изменение профиля |
| DELETE | Удалить данные | Удаление комментария |

### 1.4 REST API

REST — популярный архитектурный стиль. Использует:
- URL для идентификации ресурсов
- HTTP-методы для действий
- JSON для обмена данными

**Примеры endpoints:**
```
GET    /api/users      — все пользователи
GET    /api/users/1    — пользователь с ID 1
POST   /api/users      — создать пользователя
PUT    /api/users/1    — обновить пользователя
DELETE /api/users/1    — удалить пользователя
```

---

## 2. Fetch API

### 2.1 Базовый GET-запрос

```javascript
// Простой запрос
fetch('https://jsonplaceholder.typicode.com/users')
    .then(response => {
        // Проверяем успешность ответа
        if (!response.ok) {
            throw new Error('Ошибка HTTP: ' + response.status);
        }
        return response.json(); // Парсим JSON
    })
    .then(data => {
        console.log(data); // Работаем с данными
    })
    .catch(error => {
        console.error('Ошибка:', error);
    });
```

### 2.2 Async/await синтаксис

```javascript
async function getUsers() {
    try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users');
        
        if (!response.ok) {
            throw new Error('Ошибка HTTP: ' + response.status);
        }
        
        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error('Ошибка:', error);
    }
}

getUsers();
```

### 2.3 POST-запрос (отправка данных)

```javascript
async function createUser(name, email) {
    try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                name: name,
                email: email
            })
        });
        
        const data = await response.json();
        console.log('Создан пользователь:', data);
    } catch (error) {
        console.error('Ошибка:', error);
    }
}

createUser('Иван', 'ivan@example.com');
```

### 2.4 Параметры запроса

```javascript
// GET с параметрами
async function getUserPosts(userId) {
    const url = `https://jsonplaceholder.typicode.com/posts?userId=${userId}`;
    const response = await fetch(url);
    const data = await response.json();
    return data;
}

getUserPosts(1).then(posts => console.log(posts));
```

---

## 3. Обработка ошибок

### 3.1 Почему важно обрабатывать ошибки

- Сервер может быть недоступен
- Пользователь может потерять интернет
- API может вернуть неожиданный формат данных

### 3.2 Полноценный пример с error handling

```javascript
async function fetchData(url) {
    try {
        console.log('Загрузка...');
        
        const response = await fetch(url);
        
        // Проверяем статус ответа
        if (!response.ok) {
            throw new Error(`Ошибка ${response.status}: ${response.statusText}`);
        }
        
        // Проверяем тип контента
        const contentType = response.headers.get('content-type');
        if (!contentType || !contentType.includes('application/json')) {
            throw new Error('Сервер вернул не JSON');
        }
        
        const data = await response.json();
        console.log('Данные получены:', data);
        return data;
        
    } catch (error) {
        // Разные типы ошибок
        if (error.name === 'TypeError' && error.message.includes('fetch')) {
            console.error('Нет соединения с интернетом');
        } else {
            console.error('Ошибка запроса:', error.message);
        }
        return null;
    }
}
```

---

## 4. Популярные API для практики

### 4.1 JSONPlaceholder

Тестовый API для практики:

```javascript
// Получить всех пользователей
fetch('https://jsonplaceholder.typicode.com/users')

// Получить одного пользователя
fetch('https://jsonplaceholder.typicode.com/users/1')

// Получить посты пользователя
fetch('https://jsonplaceholder.typicode.com/users/1/posts')
```

### 4.2 OpenWeatherMap

Погодный API:

```javascript
async function getWeather(city) {
    const apiKey = 'YOUR_API_KEY'; // Получите ключ на openweathermap.org
    const url = `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric&lang=ru`;
    
    const response = await fetch(url);
    const data = await response.json();
    
    return {
        city: data.name,
        temperature: data.main.temp,
        description: data.weather[0].description,
        humidity: data.main.humidity
    };
}
```

### 4.3 Другие публичные API

| API | Описание |
|-----|----------|
| [PokeAPI](https://pokeapi.co) | Данные о покемонах |
| [The Rick and Morty API](https://rickandmortyapi.com) | Персонажи Р&M |
| [Dog CEO](https://dog.ceo/dog-api/) | Фото собак |
| [HTTPBin](https://httpbin.org) | Тестирование HTTP-запросов |

---

## 5. Практический проект: Погодное приложение

### 5.1 План разработки

**Этап 1: HTML-структура**
- Поле ввода города
- Кнопка поиска
- Блок для отображения погоды
- Индикатор загрузки

**Этап 2: CSS-стилизация**
- Карточка погоды
- Иконки погоды
- Анимация загрузки

**Этап 3: JavaScript-логика**
- Обработчик формы
- Запрос к API
- Отображение данных
- Обработка ошибок

### 5.2 HTML

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Погода</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>Узнать погоду</h1>
        
        <form id="weatherForm">
            <input 
                type="text" 
                id="cityInput" 
                placeholder="Введите город"
                autocomplete="off"
            >
            <button type="submit">Найти</button>
        </form>
        
        <div id="loading" class="hidden">Загрузка...</div>
        
        <div id="weatherResult" class="hidden">
            <h2 id="cityName"></h2>
            <div class="weather-info">
                <p class="temp"><span id="temperature"></span>°C</p>
                <p id="description"></p>
                <p class="humidity">Влажность: <span id="humidity"></span>%</p>
            </div>
        </div>
        
        <div id="error" class="hidden"></div>
    </div>
    
    <script src="app.js"></script>
</body>
</html>
```

### 5.3 CSS

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
}

.container {
    background: white;
    padding: 40px;
    border-radius: 16px;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
    text-align: center;
    max-width: 400px;
    width: 100%;
}

h1 {
    margin-bottom: 30px;
    color: #333;
}

#weatherForm {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
}

#cityInput {
    flex: 1;
    padding: 12px;
    border: 2px solid #ddd;
    border-radius: 8px;
    font-size: 16px;
}

button {
    padding: 12px 24px;
    background: #667eea;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 16px;
}

.hidden {
    display: none;
}

#weatherResult {
    margin-top: 20px;
}

#cityName {
    margin-bottom: 20px;
}

.weather-info {
    font-size: 18px;
}

.temp {
    font-size: 48px;
    font-weight: bold;
    color: #667eea;
}

#error {
    color: #e74c3c;
    margin-top: 20px;
}
```

### 5.4 JavaScript

```javascript
const form = document.getElementById('weatherForm');
const cityInput = document.getElementById('cityInput');
const loading = document.getElementById('loading');
const weatherResult = document.getElementById('weatherResult');
const errorDiv = document.getElementById('error');

// Используем Open-Meteo (бесплатный, не требует API ключа)
async function getWeather(city) {
    // Сначала получаем координаты по названию города
    const geoUrl = `https://geocoding-api.open-meteo.com/v1/search?name=${city}&count=1&language=ru&format=json`;
    
    const geoResponse = await fetch(geoUrl);
    const geoData = await geoResponse.json();
    
    if (!geoData.results || geoData.results.length === 0) {
        throw new Error('Город не найден');
    }
    
    const { latitude, longitude, name } = geoData.results[0];
    
    // Получаем погоду по координатам
    const weatherUrl = `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current_weather=true&lang=ru`;
    
    const weatherResponse = await fetch(weatherUrl);
    const weatherData = await weatherResponse.json();
    
    return {
        city: name,
        temperature: weatherData.current_weather.temperature,
        description: getWeatherDescription(weatherData.current_weather.weathercode),
        windSpeed: weatherData.current_weather.windspeed
    };
}

function getWeatherDescription(code) {
    const descriptions = {
        0: 'Ясно',
        1: 'Преимущественно ясно',
        2: 'Облачно с прояснениями',
        3: 'Пасмурно',
        45: 'Туман',
        48: 'Туман с изморозью',
        51: 'Морось',
        61: 'Дождь',
        71: 'Снег',
        80: 'Ливень'
    };
    return descriptions[code] || 'Неизвестно';
}

form.addEventListener('submit', async (e) => {
    e.preventDefault();
    
    const city = cityInput.value.trim();
    if (!city) return;
    
    // Сбрасываем UI
    loading.classList.remove('hidden');
    weatherResult.classList.add('hidden');
    errorDiv.classList.add('hidden');
    
    try {
        const weather = await getWeather(city);
        
        document.getElementById('cityName').textContent = weather.city;
        document.getElementById('temperature').textContent = weather.temperature;
        document.getElementById('description').textContent = weather.description;
        
        weatherResult.classList.remove('hidden');
    } catch (error) {
        errorDiv.textContent = error.message;
        errorDiv.classList.remove('hidden');
    } finally {
        loading.classList.add('hidden');
    }
});
```

---

## 6. Чеклист модуля

- [ ] Понимаю концепцию API и HTTP-запросов
- [ ] Умею использовать fetch для GET-запросов
- [ ] Умею использовать fetch для POST-запросов
- [ ] Обрабатываю ошибки при работе с сетью
- [ ] Создал погодное приложение
- [ ] Использовал публичный API

---

## Дополнительные ресурсы

- [MDN Fetch API](https://developer.mozilla.org/ru/docs/Web/API/Fetch_API)
- [HTTP методы](https://developer.mozilla.org/ru/docs/Web/HTTP/Methods)
- [Public APIs](https://github.com/public-apis/public-apis) — коллекция бесплатных API
- [Open-Meteo](https://open-meteo.com) — бесплатный погодный API без ключа
