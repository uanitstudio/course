# Решение: Упражнение 3.1 — Первые коммиты

## Пошаговое решение

### Шаг 1: Создание репозитория

1. Перейдите на [github.com](https://github.com)
2. Войдите в аккаунт
3. Нажмите "+" → "New repository"
4. Заполните:
   - Repository name: `vibe-coding-exercise`
   - Description: "Мои упражнения по вайб-кодингу"
   - Public → Create repository

### Шаг 2: Клонирование

```bash
cd ~/vibe-coding
git clone https://github.com/YOUR_USERNAME/vibe-coding-exercise.git
cd vibe-coding-exercise
```

### Шаг 3: Создание README

```markdown
# vibe-coding-exercise

Мои упражнения по вайб-кодингу.

## Структура

- module-01/ - Рабочая среда
- module-02/ - AI-ассистенты
- module-03/ - Git
```

### Шаг 4: Первый коммит

```bash
git status
git add README.md
git commit -m "docs: добавить README с описанием проекта"
```

### Шаг 5: Push на GitHub

```bash
git push origin main
```

### Шаг 6: Второй коммит

```bash
mkdir module-01
echo "- Упражнение 1.1: Навигация в терминале ✓" > module-01/tasks.txt
git add module-01/tasks.txt
git commit -m "docs: добавить список выполненных заданий модуля 1"
git push origin main
```

---

## Ответы на вопросы

1. **Что делает `git add .`?**
   - Добавляет все изменённые файлы в индекс

2. **Разница между `commit` и `push`:**
   - `commit` — создаёт снимок изменений локально
   - `push` — отправляет коммиты на GitHub

3. **История коммитов:**
   ```bash
   git log --oneline
   ```
