# Модуль 7: Расширение навыков

## Цели модуля

- Познакомиться с популярными направлениями разработки
- Определить дальнейший путь обучения
- Получить ресурсы для самостоятельного изучения

---

## 1. Направления разработки

### 1.1 Веб-разработка

**Frontend** — то, что видит пользователь:

| Технология | Описание |
|------------|----------|
| React | Популярная библиотека от Facebook |
| Vue | Прогрессивный фреймворк |
| Svelte | Компилируемый фреймворк |
| Next.js | React-фреймворк с SSR |

**Backend** — серверная часть:

| Технология | Описание |
|------------|----------|
| Node.js | JavaScript на сервере |
| Python | Простой и мощный язык |
| Go | Быстрый и современный |
| Rust | Безопасный системный язык |

### 1.2 Мобильная разработка

| Технология | Описание |
|------------|----------|
| React Native | React для мобильных приложений |
| Flutter | UI-фреймворк от Google |
| Swift | Язык для iOS |
| Kotlin | Язык для Android |

### 1.3 AI и Machine Learning

| Технология | Описание |
|------------|----------|
| Python | Основной язык для ML |
| TensorFlow | Библиотека от Google |
| PyTorch | Библиотека от Facebook |
| OpenAI API | Доступ к GPT-моделям |

---

## 2. Продвинутый JavaScript

### 2.1 Современные возможности ES6+

```javascript
// Деструктуризация
const user = { name: 'Иван', age: 25 };
const { name, age } = user;

// Остаточные параметры
const [first, ...rest] = [1, 2, 3, 4, 5];

// Опциональная цепочка
const city = user.address?.city;

// Nullish coalescing
const name = user.name ?? 'Аноним';

// Promise.all для параллельных запросов
const [users, posts] = await Promise.all([
    fetch('/api/users').then(r => r.json()),
    fetch('/api/posts').then(r => r.json())
]);
```

### 2.2 Модули

```javascript
// export.js
export const API_URL = 'https://api.example.com';
export function fetchData(url) {
    return fetch(url).then(r => r.json());
}
export default class ApiClient {
    // класс по умолчанию
}

// import.js
import ApiClient, { fetchData, API_URL } from './export.js';
```

---

## 3. Ресурсы для обучения

### 3.1 Платформы

| Платформа | Описание |
|-----------|----------|
| [freeCodeCamp](https://www.freecodecamp.org) | Бесплатные курсы по веб-разработке |
| [Codecademy](https://www.codecademy.com) | Интерактивное обучение |
| [Coursera](https://www.coursera.org) | Университетские курсы |
| [Stepik](https://stepik.org) | Российская платформа |
| [YouTube](https://youtube.com) | Бесконечные туториалы |

### 3.2 Документация

| Ресурс | Описание |
|--------|----------|
| [MDN Web Docs](https://developer.mozilla.org) | Документация по веб-технологиям |
| [DevDocs](https://devdocs.io) | Офлайн документация |
| [Roadmap.sh](https://roadmap.sh) | Дорожные карты разработчика |

### 3.3 Практика

| Ресурс | Описание |
|--------|----------|
| [LeetCode](https://leetcode.com) | Алгоритмические задачи |
| [HackerRank](https://www.hackerrank.com) | Разнообразные задачи |
| [Codewars](https://www.codewars.com) | Ката для практики |
| [Frontend Mentor](https://frontendmentor.io) | Верстка по макетам |

---

## 4. Заключение

Поздравляем с завершением базового курса! Теперь вы:

- Умеете работать с терминалом и Git
- Понимаете основы HTML, CSS, JavaScript
- Создали несколько проектов
- Знаете, как эффективно работать с AI-ассистентами

**Следующие шаги:**
1. Выберите направление развития
2. Продолжайте практиковаться ежедневно
3. Создавайте собственные проекты
4. Участвуйте в open-source
5. Не бойтесь сложных задач

Помните: вайб-кодинг — это не про лёгкий путь, а про эффективное использование доступных инструментов для достижения целей.
