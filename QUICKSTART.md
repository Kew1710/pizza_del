# 🚀 Быстрый старт

## Шаг 1: Перейти в папку проекта

```bash
cd pizza_delivery
```

## Шаг 2: Установить зависимости

```bash
pip install mkdocs mkdocs-material
```

## Шаг 3: Запустить локально

```bash
mkdocs serve
```

Сайт откроется по адресу: **http://127.0.0.1:8000**

## Шаг 4: Создать репозиторий на GitHub

1. Создайте новый репозиторий на GitHub (например, `pizza-delivery`)
2. **НЕ** создавайте README, .gitignore или лицензию (они уже есть)

## Шаг 5: Отправить код в репозиторий

```bash
# Инициализировать git (если еще не сделано)
git init

# Добавить все файлы
git add .

# Создать первый коммит
git commit -m "Initial commit: Pizza delivery website"

# Переименовать ветку в main
git branch -M main

# Добавить remote (замените USERNAME на ваш)
git remote add origin https://github.com/USERNAME/pizza-delivery.git

# Отправить код
git push -u origin main
```

## Шаг 6: Настроить GitHub Pages

1. Откройте репозиторий на GitHub
2. Перейдите в **Settings** → **Pages**
3. В разделе **Source** выберите:
   - **Branch:** `gh-pages`
   - **Folder:** `/ (root)`
4. Нажмите **Save**

## Шаг 7: Дождаться деплоя

1. Перейдите в **Actions** на GitHub
2. Дождитесь завершения workflow "Deploy Pizza Delivery Site to GitHub Pages"
3. Должна появиться зеленая галочка ✅

## Шаг 8: Открыть сайт

Через 1-2 минуты после завершения workflow сайт будет доступен по адресу:

**https://USERNAME.github.io/pizza-delivery/**

(Замените USERNAME на ваш username на GitHub)

---

## 📝 Что дальше?

- Редактируйте страницы в папке `docs/`
- Измените цвета темы в `mkdocs.yml`
- Обновите контент под вашу пиццерию
- Измените ID Яндекс.Метрики (если нужно)

## 🔧 Полезные команды

```bash
# Пересобрать сайт
mkdocs build

# Запустить локально
mkdocs serve

# Задеплоить на GitHub Pages
mkdocs gh-deploy --force
```

---

**Готово! Ваш сайт пиццерии готов к работе! 🍕**


