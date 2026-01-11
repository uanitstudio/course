# Решение: Упражнение 1.1 — Навигация в терминале

## Ответы на задания

### Шаг 1: Проверка местоположения

```bash
pwd
```

**Результат:** `/home/ubuntu/project/Vibecoder` (или ваш домашний каталог)

### Шаг 2-3: Создание файлов

```bash
mkdir -p ~/vibe-coding/tasks
cd ~/vibe-coding/tasks
touch file1.txt file2.txt file3.txt
ls -la
```

**Результат:** 3 файла (file1.txt, file2.txt, file3.txt)

### Шаг 4: Вложенная структура

```bash
mkdir -p project/src project/tests
ls -R
```

**Структура:**

```
tasks/
├── file1.txt
├── file2.txt
├── file3.txt
└── project/
    ├── src/
    └── tests/
```

### Шаг 5: Копирование и удаление

```bash
cp file1.txt file1_copy.txt
mv file2.txt second_file.txt
rm file3.txt
ls -la
```

**Оставшиеся файлы:** `file1.txt`, `file1_copy.txt`, `second_file.txt`

---

## Ответы на вопросы

1. **В чём разница между `rm file.txt` и `rm -r folder/`?**
   - `rm file.txt` — удаляет один файл
   - `rm -r folder/` — удаляет папку и всё её содержимое рекурсивно

2. **Что делает команда `ls -la`?**
   - `ls` — показать файлы
   - `-l` — длинный формат (детали)
   - `-a` — показать скрытые файлы

3. **Какой командой можно удалить пустую папку?**
   - `rmdir имя_папки`
