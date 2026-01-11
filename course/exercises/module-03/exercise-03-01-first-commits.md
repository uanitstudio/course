# Упражнение 3.1: Первые коммиты

## Задача

Создать репозиторий, сделать первые коммиты и отправить на GitHub.

## Инструкция

### Шаг 1: Создайте репозиторий на GitHub

1. Зайдите на [github.com](https://github.com) и войдите
2. Нажмите "+" → "New repository"
3. Название: `vibe-coding-exercise`
4. Описание: "Мои упражнения по вайб-кодингу"
5. Выберите **Public**
6. Нажмите "Create repository"

### Шаг 2: Создайте локальный проект

```bash
cd ~/vibe-coding
git clone https://github.com/YOUR_USERNAME/vibe-coding-exercise.git
cd vibe-coding-exercise
```

### Шаг 3: Создайте файл README

```markdown
# vibe-coding-exercise

Мои упражнения по вайб-кодингу.

## Структура

- module-01/ - Рабочая среда
- module-02/ - AI-ассистенты
- module-03/ - Git
```

### Шаг 4: Сделайте первый коммит

```bash
git status
git add README.md
git commit -m "docs: добавить README с описанием проекта"
```

### Шаг 5: Отправьте на GitHub

```bash
git push origin main
```

### Шаг 6: Добавьте ещё файлы

```bash
mkdir module-01
echo "- Упражнение 1.1: Навигация в терминале ✓" > module-01/tasks.txt
git add module-01/tasks.txt
git commit -m "docs: добавить список выполненных заданий модуля 1"
git push origin main
```

---

## Проверка

- [ ] Создан репозиторий на GitHub
- [ ] Репозиторий склонирован локально
- [ ] Сделан первый коммит
- [ ] Изменения отправлены на GitHub
- [ ] Сделан второй коммит
