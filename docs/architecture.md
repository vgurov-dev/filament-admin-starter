# Устройство стенда: filament-admin-starter

> Стартовая админка для B2B e-commerce на Laravel и Filament: каталог, прайс-группы, заказы, роли и журнал операций.

## 1. Цель

Дать рабочий каркас внутренней админки оптовой компании: разделение ролей, понятный аудит и безопасный массовый импорт, который не падает целиком из-за одной плохой строки.

## 2. Состав

Сервисы docker compose: `app`, `postgres`, `redis (noeviction)`, `horizon`, `mailpit`, `node`.

Каталоги приложения:

- `app/Filament`
- `app/Imports`
- `app/Policies`
- `app/Actions`
- `database/seeders` (demo)
- `tests` (Pest)

## 3. Схема данных

```text
users(id, name, email, password, is_active, last_login_at)
roles, permissions, model_has_roles, role_has_permissions        -- spatie/laravel-permission
customers(id, code, name, price_group_id, is_active)
price_groups(id, code, name, discount_pct)
categories(id, code, name, parent_id)
products(id, sku, name, category_id, unit, is_active)             -- sku: GT-######
product_prices(product_id, price_group_id, price)                 PK(product_id, price_group_id)
stocks(product_id, warehouse_code, qty)                           PK(product_id, warehouse_code)
orders(id, number, customer_id, status, total, placed_at, created_by)
order_lines(id, order_id, product_id, qty, price)
activity_log(id, log_name, description, subject_type, subject_id, causer_id, properties jsonb, created_at)
import_runs(id, user_id, type, file_path, status, rows_total, rows_ok, rows_failed,
            error_report_path, started_at, finished_at)
import_row_errors(id, import_run_id, row_no, column, message, raw jsonb)

Статусы заказа: new, confirmed, picking, shipped, closed, cancelled
Статусы импорта: queued, running, finished, failed
```

## 4. Индексы, очереди и инфраструктура

- Очереди на Redis: `default` и `imports`, политика `noeviction`; Horizon показывает загрузку, виджет Filament читает те же метрики.
- Импорт: задание читает файл чанками по 500 строк, каждая ошибка пишется в `import_row_errors`, остальные строки применяются; итог в `import_runs`.
- Журнал: `activity_log` заполняется для моделей каталога, цен, заказов, ролей и импортов, в `properties` лежит diff.
- Сервисы docker compose: `app`, `postgres`, `redis`, `horizon`, `mailpit`, `node` (сборка темы).

## 5. Основные сценарии

1. Каталог: товары, категории, цены по прайс-группам, остатки по складам.
2. Прайс-группы покупателей: смена группы у покупателя пересчитывает цены в новых заказах.
3. Заказы: статусы «новый → подтверждён → сборка → отгружен → закрыт» и отмена, переходы только по правам роли.
4. Роли owner, manager, content, viewer с матрицей прав и политиками на каждый ресурс.
5. Журнал операций: кто, что и когда изменил, с разницей значений до и после.
6. Мониторинг очередей: размеры очередей, упавшие задания, повтор из интерфейса.
7. Импорт Excel: загрузка, проверка, применение чанками, отчёт по ошибочным строкам в виде файла Excel.

## 6. Критерии приёмки

- AC-1. Роль viewer не видит кнопок изменения и получает 403 на прямые запросы изменения.
- AC-2. Роль content меняет каталог, но не заказы и не роли.
- AC-3. Каждое изменение товара, цены, заказа и роли попадает в журнал с автором и diff.
- AC-4. Переход статуса заказа вне разрешённой цепочки отклоняется, причина показана в интерфейсе.
- AC-5. Импорт файла с ошибочными строками применяет корректные строки, а отчёт содержит номер строки, колонку и причину каждой ошибки.
- AC-6. Повторный импорт того же файла не создаёт дублей (upsert по `sku`).
- AC-7. Упавшее задание видно в мониторинге очередей и повторяется кнопкой.
- AC-8. Тема использует токены P7; контраст основного текста и кнопок не ниже AA.

Результаты проверки критериев записываются сюда после этапа 4 (таблица «критерий, результат, дата»).

## 7. Экраны и формы

- Вход в панель, профиль пользователя.
- Dashboard: заказы по статусам, последние импорты, состояние очередей.
- Ресурсы: Товары, Категории, Прайс-группы, Покупатели, Заказы (таблица, форма, действия смены статуса).
- Страница «Импорт»: загрузка файла, прогресс, скачивание отчёта об ошибках.
- Страница «Очереди»: размеры, упавшие задания, повтор.
- Журнал операций (read-only) и управление ролями и правами.

Для всех экранов: состояния empty, loading, error, long; брейкпоинт 600 px; тексты нейтральные.

## Токены бренда P7 (gurov.tech)

Источник: дизайн-система стендов gurov.tech. Использовать только эти значения, новых цветов не добавлять.

| Токен | Значение | Назначение |
|---|---|---|
| `--gt-pine` | `#1D3A2D` | основной цвет: шапка, основные кнопки, статус «выполнено» |
| `--gt-brass` | `#A07C34` | акцент: фокус, выбранный элемент, текущий шаг |
| `--gt-brass-text` | `#8B6A28` | brass для текста и тонких линий на светлом фоне |
| `--gt-surface` | `#F2F4F3` | поверхность карточек, форм и блоков |
| `--gt-line` | `#DCE0DE` | границы и разделители |
| `--gt-error` | `#D1451B` | ошибки |
| `--gt-warning` | `#8A6A00` | предупреждения |
| `--gt-veil` | `rgba(22,32,27,.46)` | вуаль под модальными окнами |

Шрифты: IBM Plex Sans 400 и 600, IBM Plex Mono 400 для артикулов и кодов. Радиусы 4 px (карточки, поля) и 2 px (бейджи, метки). Тени не используются. Брейкпоинт 600 px.

```css
:root {
  --gt-pine: #1D3A2D;
  --gt-brass: #A07C34;
  --gt-brass-text: #8B6A28;
  --gt-surface: #F2F4F3;
  --gt-line: #DCE0DE;
  --gt-error: #D1451B;
  --gt-warning: #8A6A00;
  --gt-veil: rgba(22, 32, 27, .46);
  --gt-radius: 4px;
  --gt-radius-sm: 2px;
  --gt-font: 'IBM Plex Sans', system-ui, sans-serif;
  --gt-font-mono: 'IBM Plex Mono', ui-monospace, monospace;
}
```

Применение в этом репозитории: Основной цвет панели pine, акцент brass, ошибки `--gt-error`, предупреждения `--gt-warning`; радиусы 4/2 px, без теней. Реализуется через `->colors()` панели Filament и собственную тему в `resources/css/filament/admin/theme.css`.

Контраст текста и интерактивных элементов не ниже WCAG AA; состояние фокуса видно без цвета (контур 2 px).

## 8. Ограничения

- Данные только синтетические (артикулы `GT-######`, марки А/Б/В, покупатель «ООО «Демо-Опт»», учётки `@demo.gurov.tech`).
- Секреты не хранятся в репозитории; `.env.example` содержит плейсхолдеры.
- Демонстрационные стенды работают без индексации поисковиками: `X-Robots-Tag: noindex, nofollow` и `robots.txt` с `Disallow: /`.
