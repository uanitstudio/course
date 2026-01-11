# Решение: Упражнение 1.2 — Настройка редактора кода

## Инструкция по настройке

### Шаг 1: Установка

**Cursor:**
1. Перейдите на [cursor.sh](https://cursor.sh)
2. Скачайте версию для Windows/macOS/Linux
3. Запустите установщик

**VS Code:**
1. Перейдите на [code.visualstudio.com](https://code.visualstudio.com)
2. Нажмите Download
3. Установите, следуя инструкциям

### Шаг 2: Базовые настройки

Чтобы открыть настройки:
- **Windows/Linux:** `Ctrl + ,`
- **macOS:** `Cmd + ,`

Рекомендуемые настройки:

```json
{
    "editor.fontSize": 14,
    "editor.wordWrap": "on",
    "editor.formatOnSave": true,
    "editor.tabSize": 2,
    "files.autoSave": "afterDelay",
    "files.autoSaveDelay": 1000
}
```

### Шаг 3: Расширения

Установите через панель расширений (Ctrl+Shift+X):

1. **Prettier** — код.форматтер
2. **GitLens** — история Git

### Шаг 4: Создание проекта

```bash
mkdir -p ~/vibe-coding/hello-world
cd ~/vibe-coding/hello-world

# Открыть в редакторе
code .    # VS Code
cursor .  # Cursor
```

### Шаг 5: Первый HTML-файл

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Моя первая страница</title>
</head>
<body>
    <h1>Привет, вайб-кодинг!</h1>
</body>
</html>
```
