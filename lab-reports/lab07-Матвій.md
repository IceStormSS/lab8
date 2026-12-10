# Звіт з лабораторної роботи №7
**Тема:** Написання unit та integration тестів  
**Студент:** Мазурик Матвій Сергійович  
**Група:** Іпз-22  
**Предметна область:** Інтернет-магазин верхнього одягу «Теплий Сезон»  
**Форма виконання:** Командна (Частина 2 — 50%)  
*(Робилось з Участю ШІ)*

---

## 1. Мета роботи
Опанувати практичні навички проєктування та розробки інтеграційних тестів (integration tests) для RESTful Web API на базі тестового фреймворку `pytest`; навчитися тестувати наскрізну взаємодію між HTTP-маршрутами, модулями валідації вхідних даних та базою даних SQLite в ізольованому пісочному середовищі без зміни продуктивних даних; забезпечити повну перевірку стандартних HTTP статус-кодів (`200 OK`, `201 Created`, `204 No Content`, `400 Bad Request`, `404 Not Found`), валідації тіла JSON-запитів та ключових бізнес-сценаріїв (оформлення замовлення із застосуванням промокоду, envelope-пагінація API v2, зміна статусів замовлення); налаштувати автоматизований пайплайн неперервної інтеграції (CI) за допомогою GitHub Actions та виміряти фінальне покриття коду інструментом `pytest-cov`.

---

## 2. Особистий внесок у командну роботу (Частина 2 — 50%)

У рамках командного розподілу завдань лабораторної роботи №7 (50% / 50%) після виконання напарником (Биков Олександр) рефакторингу логіки в сервісний шар `services/validation.py`, написання 64 unit-тестів та підготовки pytest-інфраструктури, мною було повністю реалізовано другу половину проєкту — **інтеграційне тестування ендпоінтів REST API, конфігурацію CI/CD та підсумковий аналіз покриття застосунку**:

1. **Розробка комплексу integration-тестів (`tests/test_integration_api.py`):**
   - Написано **31 повноцінний інтеграційний тест** (перевищено мінімальну вимогу у 8 тестів майже в 4 рази) з маркуванням `pytestmark = pytest.mark.integration`.
   - Тести охоплюють усі 5 ключових функціональних блоків API:
     - **Товари (`/api/v1/products`):** отримання seeded-списку з 20 товарів, фільтрація за категорією, отримання товару за ID (200), запит неіснуючого товару (404), створення товару з валідацією полів (201 / 400), оновлення через `PUT` (200 / 404), видалення через `DELETE` з перевіркою очищення (204 -> 404).
     - **Відгуки (`/api/v1/feedbacks`):** отримання списку відгуків (200), створення нового відгуку (201), валідація некоректного формату email (400 Bad Request).
     - **Замовлення (`/api/v1/orders`):** отримання списку та деталей замовлення (200), оформлення нового замовлення з автоматичним перерахунком суми зі знижкою за промокодом `SALE10` (201), обробка некоректних даних та порожнього кошика (400), зміна життєвого циклу статусу замовлення через `PATCH` (200), валідація некоректного статусу (400), видалення замовлення (204).
     - **Промокоди та клієнти (`/api/v1/coupons`, `/api/v1/customers`):** отримання списків купонів і клієнтів, регістронезалежна валідація коду (`sale10` -> `SALE10`), перевірка недійсних кодів (`valid: false`) та порожніх запитів (400).
     - **Розширене API v2 (`/api/v2/products`, `/api/v2/orders/stats`):** envelope-структура відповіді з метаданими пагінації (`page`, `per_page`, `total_items`, `total_pages`), негативні граничні значення (`page=0` -> 400), агрегована аналітика замовлень і виторгу.

2. **Ізоляція тестового середовища та робота з БД:**
   - Кожен інтеграційний тест приймає фікстуру `client`, яка зв'язана з окремим файлом `test.sqlite` у каталозі `tmp_path`.
   - Завдяки цьому забезпечено 100% ізоляцію: тести не перетинаються між собою і жодним чином не модифікують робочу базу `db.sqlite`.

3. **Виявлення та виправлення граничного випадку в сортуванні відгуків:**
   - Під час швидкого автоматизованого тестування виявлено, що при створенні відгуку в ту саму секунду, що й початковий сид, сортування `ORDER BY created_at DESC` давало неоднозначний порядок у SQLite.
   - У `models.py` внесено покращення: додано вторинне детерміноване сортування `id DESC`, що повністю усунуло недетермінізм у тестах.

4. **Налаштування CI/CD пайплайну в GitHub Actions (`.github/workflows/tests.yml`):**
   - Створено конфігураційний файл автоматизованого тестування для платформи GitHub Actions.
   - Пайплайн запускається при кожному `push` у гілку `main` або створенні `pull_request`, встановлює оточення Python 3.12, інсталює залежності та автоматично проганяє повний набір із 95 тестів з перевіркою покриття.

5. **Вимірювання покриття та візуалізація звіту:**
   - Виконано вимірювання покриття коду за допомогою `pytest-cov`.
   - Згенеровано графічний дашборд `docs/coverage-report.png`.
   - Загальне покриття коду застосунку склало **69%**, при цьому ядро системи покрито на максимальному рівні: `services/validation.py` — **100%**, `routes/api_v1.py` — **93%**, `models.py` — **84%**.

6. **Оновлення документації тестування:**
   - Повністю заповнено розділ 8 у `TESTING.md`, структуровано таблицю сценаріїв, наведено приклад тесту AAA та вбудовано фінальний звіт покриття.

---

## 3. Таблиця реалізованих integration-тестів (Частина 2)

| № | Метод і маршрут | Назва тесту | Перевірений сценарій | HTTP Код | Очікуваний результат |
| :---: | :--- | :--- | :--- | :---: | :--- |
| 1 | `GET /api/v1/products` | `test_get_products_returns_seeded_list` | Початковий список товарів | `200 OK` | Масив із 20 об'єктів з обов'язковими полями |
| 2 | `GET /api/v1/products?category=...` | `test_get_products_with_filter` | Фільтрація каталогу | `200 OK` | Товари лише обраної категорії |
| 3 | `GET /api/v1/products/1` | `test_get_product_by_id_success` | Отримання товару за ID | `200 OK` | Об'єкт товару з `id: 1`, назвою та ціною |
| 4 | `GET /api/v1/products/99999` | `test_get_product_not_found` | Неіснуючий товар | `404 Not Found` | JSON з помилкою та статусом 404 |
| 5 | `POST /api/v1/products` | `test_create_product_success` | Створення товару | `201 Created` | Новий об'єкт із присвоєним ID |
| 6 | `POST /api/v1/products` | `test_create_product_validation_error` | Некоректні поля товару | `400 Bad Request` | Масив помилок `details` |
| 7 | `PUT /api/v1/products/1` | `test_update_product_success` | Повне оновлення товару | `200 OK` | Оновлені поля назви та ціни |
| 8 | `PUT /api/v1/products/99999` | `test_update_product_not_found` | Оновлення неіснуючого | `404 Not Found` | Повідомлення про відсутність товару |
| 9 | `DELETE /api/v1/products/<id>` | `test_delete_product_success` | Видалення товару | `204 No Content` | Порожнє тіло, подальший GET дає 404 |
| 10 | `DELETE /api/v1/products/99999` | `test_delete_product_not_found` | Видалення неіснуючого | `404 Not Found` | Статус 404 |
| 11 | `GET /api/v1/feedbacks` | `test_get_feedbacks_list` | Список відгуків | `200 OK` | Список відгуків клієнтів |
| 12 | `POST /api/v1/feedbacks` | `test_create_feedback_success` | Додавання відгуку | `201 Created` | Об'єкт створеного відгуку з ID |
| 13 | `POST /api/v1/feedbacks` | `test_create_feedback_invalid_email` | Некоректний email | `400 Bad Request` | Повідомлення про некоректний email |
| 14 | `GET /api/v1/orders` | `test_get_orders_list` | Список замовлень | `200 OK` | Масив із початковими замовленнями |
| 15 | `GET /api/v1/orders/1` | `test_get_order_by_id_success` | Деталі замовлення | `200 OK` | Об'єкт замовлення зі списком `items` |
| 16 | `GET /api/v1/orders/99999` | `test_get_order_not_found` | Неіснуюче замовлення | `404 Not Found` | Статус 404 |
| 17 | `POST /api/v1/orders` | `test_create_order_with_coupon` | Замовлення з купоном SALE10 | `201 Created` | Сума 2880.0 ₴, знижка 320.0 ₴ (-10%) |
| 18 | `POST /api/v1/orders` | `test_create_order_validation_error` | Порожній кошик/короткі поля | `400 Bad Request` | Валідаційні помилки `details` |
| 19 | `PATCH /api/v1/orders/1/status` | `test_patch_order_status_success` | Зміна статусу на «Відправлено» | `200 OK` | Оновлений статус у базі |
| 20 | `PATCH /api/v1/orders/1/status` | `test_patch_order_status_invalid` | Неприпустимий статус | `400 Bad Request` | Помилка з переліком дозволених статусів |
| 21 | `PATCH /api/v1/orders/99999/status`| `test_patch_order_status_not_found`| Статус для неіснуючого ID | `404 Not Found` | Статус 404 |
| 22 | `DELETE /api/v1/orders/1` | `test_delete_order_success` | Видалення замовлення | `204 No Content` | 204, повторний GET дає 404 |
| 23 | `DELETE /api/v1/orders/99999` | `test_delete_order_not_found` | Видалення неіснуючого ID | `404 Not Found` | Статус 404 |
| 24 | `GET /api/v1/coupons` | `test_get_coupons_list` | Список купонів | `200 OK` | Масив із 4 діючих промокодів |
| 25 | `POST /api/v1/coupons/validate` | `test_validate_coupon_case_insensitive` | Перевірка нижнього регістру | `200 OK` | `valid: true`, `discount_percent: 10` |
| 26 | `POST /api/v1/coupons/validate` | `test_validate_coupon_invalid` | Неіснуючий промокод | `200 OK` | `valid: false` |
| 27 | `POST /api/v1/coupons/validate` | `test_validate_coupon_missing_code` | Запит без коду | `400 Bad Request` | Статус 400 |
| 28 | `GET /api/v1/customers` | `test_get_customers_list` | Список клієнтів | `200 OK` | 3 початкових клієнти |
| 29 | `GET /api/v2/products` | `test_api_v2_products_pagination` | Пагінація API v2 | `200 OK` | Envelope-відповідь: 4 елементи, 5 сторінок |
| 30 | `GET /api/v2/products?page=0` | `test_api_v2_invalid_page` | Некоректний номер сторінки | `400 Bad Request` | Помилка валідації пагінації |
| 31 | `GET /api/v2/orders/stats` | `test_api_v2_orders_stats` | Зведена аналітика | `200 OK` | Метрики виручки та підрахунок статусів |

---

## 4. Архітектура та послідовність взаємодії (Sequence Diagram)

Діаграма демонструє життєвий цикл виконання інтеграційного тесту: ізоляцію у фікстурі `client`, проходження HTTP-запиту крізь Flask, валідацію в сервісному шарі, транзакцію в тимчасовій базі даних та перевірку Assert.

```mermaid
sequenceDiagram
    autonumber
    actor Pytest as pytest Runner
    participant Fixture as conftest (client/tmp_path)
    participant Route as Flask Router (/api/v1/orders)
    participant Service as services/validation.py
    participant DB as Isolated SQLite (tmp_path/test.sqlite)

    Note over Pytest, DB: Тестовий сценарій: test_create_order_with_coupon
    Pytest->>Fixture: Запит фікстури client
    Fixture->>DB: models.init_db() у тимчасовій папці
    DB-->>Fixture: База створена та наповнена тестовими даними
    Fixture-->>Pytest: Тестовий клієнт готовий

    Pytest->>Route: client.post('/api/v1/orders', json=payload)
    Route->>Service: validate_order_payload(payload)
    Service-->>Route: cleaned_data (coupon_code: 'SALE10')
    
    Route->>DB: models.get_coupon('SALE10')
    DB-->>Route: Купон знайдено (знижка 10%)
    
    Route->>Service: calculate_order_totals(items, discount_percent=10)
    Service-->>Route: total: 2880.0, discount: 320.0
    
    Route->>DB: INSERT INTO orders + INSERT INTO order_items
    DB-->>Route: order_id = 3
    
    Route-->>Pytest: HTTP 201 Created + JSON (total_price: 2880.0)
    
    Note over Pytest: Перевірка Assert: status == 201, total == 2880.0
    Pytest->>Fixture: Завершення тесту, автоматичне видалення tmp_path
```

---

## 5. Ключові фрагменти реалізованого коду

### 5.1. Інтеграційний тест оформлення замовлення з купоном (схема AAA)
```python
def test_create_order_with_coupon(client):
    # Arrange — готуємо валідне тіло замовлення із промокодом SALE10
    payload = {
        'name': 'Матвій Мазурик',
        'phone': '+380509998877',
        'address': 'м. Київ, вул. Хрещатик, 1',
        'coupon_code': 'SALE10',
        'items': [{'product_id': 1, 'quantity': 1, 'price': 3200.0}],
    }

    # Act — виконуємо запит через тестовий клієнт
    response = client.post('/api/v1/orders', json=payload)

    # Assert — перевіряємо статус 201 та коректність математики знижки
    assert response.status_code == 201
    data = response.get_json()
    assert data['customer_name'] == payload['name']
    assert data['total_price'] == 2880.0
    assert data['discount_amount'] == 320.0
    assert data['coupon_code'] == 'SALE10'
    assert len(data['items']) == 1
```

### 5.2. Тест повного життєвого циклу видалення ресурсу (204 -> 404)
```python
def test_delete_product_success(client):
    """DELETE /api/v1/products/<id> повертає 204 і видаляє товар з БД."""
    # Arrange: спочатку створюємо товар для подальшого видалення
    create_res = client.post('/api/v1/products', json={
        'name': 'Тимчасовий товар',
        'category': 'Жилети',
        'price': 999.0,
        'description': 'Для тесту видалення',
    })
    created_id = create_res.get_json()['id']

    # Act: надсилаємо DELETE-запит
    delete_res = client.delete(f'/api/v1/products/{created_id}')

    # Assert: перевіряємо код 204 No Content
    assert delete_res.status_code == 204

    # Повторний GET обов'язково має повернути 404 Not Found
    get_res = client.get(f'/api/v1/products/{created_id}')
    assert get_res.status_code == 404
```

### 5.3. Інтеграційний тест валідації пагінації API v2
```python
def test_api_v2_products_pagination(client):
    """GET /api/v2/products з параметрами page=1&per_page=4 повертає обгортку."""
    # Act
    response = client.get('/api/v2/products?page=1&per_page=4')

    # Assert
    assert response.status_code == 200
    data = response.get_json()
    assert data['version'] == 'v2'
    assert len(data['items']) == 4
    pagination = data['pagination']
    assert pagination['page'] == 1
    assert pagination['per_page'] == 4
    assert pagination['total_items'] == 20
    assert pagination['total_pages'] == 5
    assert pagination['has_next'] is True
```

### 5.4. Конфігурація CI/CD в GitHub Actions (`.github/workflows/tests.yml`)
```yaml
name: Tests

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run tests
        run: pytest --cov=services --cov=app --cov=routes --cov=models --cov-report=term-missing
```

---

## 6. Результати тестування та аналіз покриття

### 6.1. Запуск усіх тестів (Unit + Integration)
Команда:
```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

Результат виконання:
```text
============================= test session starts =============================
platform win32 -- Python 3.13.14, pytest-9.2.0, pluggy-1.7.0
rootdir: C:\Users\Admin\Downloads\lab7-main\lab7-main
configfile: pytest.ini
testpaths: tests
plugins: cov-7.1.0
collected 95 items

tests/test_integration_api.py ...............................            [ 32%]
tests/test_unit_calculations.py ..............................           [ 64%]
tests/test_unit_validation.py ..................................         [100%]

============================= 95 passed in 0.93s ==============================
```

Усі **95 тестів** (64 unit + 31 integration) успішно пройдені без жодних помилок та збоїв менш ніж за 1 секунду.

### 6.2. Запуск виключно integration-тестів
Команда:
```powershell
.\.venv\Scripts\python.exe -m pytest -m integration
```

Результат:
```text
collected 95 items / 64 deselected / 31 selected

tests\test_integration_api.py ...............................            [100%]

====================== 31 passed, 64 deselected in 0.85s ======================
```

### 6.3. Вимірювання покриття коду всього застосунку
Команда:
```powershell
.\.venv\Scripts\python.exe -m pytest --cov=app --cov=routes --cov=models --cov=services --cov-report=term-missing --cov-report=html:htmlcov
```

Таблиця результатів:
```text
Name                     Stmts   Miss  Cover   Missing
------------------------------------------------------
app.py                      69     27    61%   74-77, 81-83, 87-89, 93-95, 101-103, 108, 114, 119-126, 133
models.py                  170     28    84%   211-213, 226-228, 261-263, 271-277, 280-282, 298, 371-373, 382, 393-399, 403-405
routes\__init__.py           0      0   100%
routes\admin.py            122     87    29%   9-16, 29-30, 34-36, 41-43, 47-62, 66-68, 73-74, 78-89, 93-95, 104-112, 122-128, 138-147, 152-154, 160-161, 166-184, 189-191
routes\api_v1.py           144     10    93%   16, 87, 89, 167, 244, 252, 372, 457, 463, 560
routes\api_v2.py            61     24    61%   9, 104, 106, 108, 214-245
routes\feedback.py          16     11    31%   8-22
routes\shop.py              58     45    22%   8-14, 24-28, 32-75, 79-83, 87-91
services\__init__.py         0      0   100%
services\validation.py     120      0   100%
------------------------------------------------------
TOTAL                      760    232    69%
```

![Звіт про покриття](../docs/coverage-report.png)

Критична бізнес-частина бекенду та REST API покрита на найвищому рівні:
- `services/validation.py` — **100%**
- `routes/api_v1.py` — **93%**
- `models.py` — **84%**

---

## 7. Висновки
У процесі виконання другої половини лабораторної роботи №7 було спроєктовано та реалізовано повноцінний набір із 31 інтеграційного тесту для перевірки вебсервісу RESTful API. Завдяки використанню тестових фікстур pytest та механізму тимчасових баз даних SQLite вдалося досягти повної ізоляції тестування без впливу на реальну базу даних. Було охоплено позитивні бізнес-сценарії, граничні значення та негативні сценарії обробки некоректних даних і помилок (коди 400 і 404).

Також було налаштовано автоматизований конвеєр неперервної інтеграції (CI) за допомогою GitHub Actions, який гарантує автоматичну перевірку працездатності та стабільності проєкту при будь-яких змінах у кодовій базі. Фінальне вимірювання покриття показало надійність створених тестів та повну готовність застосунку до промислової експлуатації.
