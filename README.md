# 🍕 Сайт пиццерии - Доставка пиццы

Современный сайт для пиццерии с доставкой, созданный на MkDocs Material.

## 📋 Структура сайта

- **Главная** - приветственная страница с популярными позициями
- **Меню** - полный каталог пицц с ценами
- **О нас** - информация о пиццерии
- **Контакты** - адрес, телефон, режим работы
- **Заказать** - форма заказа пиццы

## 🚀 Быстрый старт

### Установка зависимостей

```bash
pip install mkdocs mkdocs-material
```

### Локальный запуск

```bash
# Запустить локальный сервер
mkdocs serve

# Сайт будет доступен по адресу http://127.0.0.1:8000
```

### Сборка сайта

```bash
# Собрать статический сайт
mkdocs build

# Результат будет в папке site/
```

## 📦 Деплой на GitHub Pages

### Автоматический деплой

1. Создайте репозиторий на GitHub (например, `pizza-delivery`)
2. Отправьте код в репозиторий:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/ВАШ_USERNAME/pizza-delivery.git
   git push -u origin main
   ```

3. Настройте GitHub Pages:
   - Перейдите в **Settings** → **Pages**
   - Выберите источник: **Branch: gh-pages**
   - Нажмите **Save**

4. Workflow автоматически задеплоит сайт после push

### Ручной деплой

```bash
mkdocs gh-deploy --force
```

## 📊 Яндекс.Метрика

Сайт уже настроен с Яндекс.Метрикой (ID: 105827786).

Код метрики загружается тремя способами для максимальной надежности:
- В блоке `extrahead` (в `<head>`)
- В блоке `scripts` (в конце страницы)
- Через `extra_javascript` в `mkdocs.yml`

### Изменение ID счетчика

Если нужно изменить ID счетчика:
1. Откройте `overrides/main.html`
2. Замените все вхождения `105827786` на новый ID
3. Откройте `docs/metrika.js`
4. Замените `105827786` на новый ID

## 🎨 Настройка темы

Тема настроена в `mkdocs.yml`:
- Цветовая схема: красный/оранжевый (подходит для пиццерии)
- Поддержка темной темы
- Навигация с вкладками
- Поиск по сайту

## 📝 Редактирование контента

Все страницы находятся в папке `docs/`:
- `index.md` - главная страница
- `menu.md` - меню
- `about.md` - о нас
- `contacts.md` - контакты
- `order.md` - заказ

Редактируйте файлы в формате Markdown и пересобирайте сайт.

## 🔧 Структура проекта

```
pizza_delivery/
├── docs/              # Исходные файлы страниц (Markdown)
│   ├── index.md
│   ├── menu.md
│   ├── about.md
│   ├── contacts.md
│   ├── order.md
│   └── metrika.js
├── overrides/         # Кастомные шаблоны
│   └── main.html
├── .github/
│   └── workflows/
│       └── deploy.yml  # Workflow для деплоя
├── mkdocs.yml         # Конфигурация MkDocs
└── README.md          # Этот файл
```

## 📱 Адреса страниц

После деплоя сайт будет доступен по адресам:

- Главная: `https://kew1710.github.io/pizza-delivery/`
- Меню: `https://kew1710.github.io/pizza-delivery/menu/`
- О нас: `https://kew1710.github.io/pizza-delivery/about/`
- Контакты: `https://kew1710.github.io/pizza-delivery/contacts/`
- Заказать: `https://kew1710.github.io/pizza-delivery/order/`

## 🛠️ Требования

- Python 3.x
- mkdocs
- mkdocs-material

## 📄 Лицензия

Этот проект создан для демонстрационных целей.

---

**Приятного использования! 🍕**


