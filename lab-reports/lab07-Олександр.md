# Звіт з лабораторної роботи №7
**Тема:** Написання unit та integration тестів  
**Студент:** Биков Олександр  
**Група:** Іпз-22  
**Предметна область:** Інтернет-магазин верхнього одягу «Теплий Сезон»  
**Форма виконання:** Командна (Частина 1 — 50%)  
*(Робилось з Участю ШІ)*

---

## 1. Мета роботи
Набути практичних навичок написання автоматизованих тестів для вебзастосунку, зрозуміти різницю між модульними (unit) та інтеграційними (integration) тестами, навчитися запускати тести, інтерпретувати їхні результати та вимірювати покриття коду за допомогою `pytest` і `pytest-cov`.

---

## 2. Особистий внесок у командну роботу (Частина 1 — 50%)

У рамках командного розподілу завдань мною реалізовано першу половину лабораторної роботи №7 (50%), сфокусовану на **unit-тестуванні бізнес-логіки та підготовці тестової інфраструктури**:

1. **Рефакторинг бізнес-логіки під тестування (`services/validation.py`):**
   - Логіку валідації, яка раніше була «зашита» всередині маршрутів `routes/api_v1.py`, винесено в окремі чисті функції.
   - Створено сервісний шар із функціями:
     - `validate_product_payload()` — перевірка полів товару;
     - `validate_feedback_payload()` — перевірка імені, email і тексту відгуку;
     - `validate_order_payload()` — перевірка контактів і кожної позиції замовлення;
     - `calculate_order_totals()` — розрахунок суми, знижки та підсумкової вартості;
     - `normalize_coupon_code()` — нормалізація промокоду;
     - `parse_pagination()` і `paginate()` — валідація та нарізка сторінок API v2.
   - Маршрути `api_v1.py`, `api_v2.py` і `models.create_order()` переведено на ці функції, тому бізнес-логіка тепер існує в одному місці й не дублюється.

2. **Unit-тести (64 тести):**
   - `tests/test_unit_validation.py` — **34 тести** валідації товарів, відгуків і замовлень.
   - `tests/test_unit_calculations.py` — **30 тестів** розрахунку вартості, промокодів і пагінації.
   - Кожен тест оформлено за схемою **AAA (Arrange – Act – Assert)**.
   - Використано параметризовані тести `@pytest.mark.parametrize` для перевірки наборів некоректних даних.
   - Перевірено не лише позитивні, а й негативні та граничні сценарії: порожні рядки, нуль, від'ємні значення, завеликі числа, неправильні типи, регістр промокоду, межі пагінації.

3. **Тестова інфраструктура pytest:**
   - Створено `pytest.ini`: `testpaths = tests`, `pythonpath = .`, маркери `unit` та `integration`, строгий режим маркерів.
   - У `tests/conftest.py` реалізовано фікстури `app` і `client`.
   - Фікстура `app` для кожного тесту створює **окрему тимчасову базу SQLite** у `tmp_path`, заповнює її через `models.init_db()` і після тесту повертає робочу конфігурацію. Завдяки цьому тести **не змінюють робочу `db.sqlite`**.
   - Unit-тести взагалі не запускають Flask і не звертаються до БД — вони перевіряють лише чисті функції.

4. **Вимірювання покриття коду:**
   - Додано `pytest-cov` до `requirements.txt`.
   - Серверний шар `services/validation.py` покритий тестами на **100 %** (120/120 рядків).
   - HTML-звіт генерується командою `pytest --cov=services --cov-report=html:htmlcov`.

5. **Матеріали для напарника:**
   - Створено покроковий посібник `lab-reports/TODO_LAB07_FOR_TEAMMATE.md` для виконання другої частини роботи: integration-тести API, негативні сценарії `400/404`, фінальний звіт покриття та GitHub Actions.

---

## 3. Таблиця тестових сценаріїв (Частина 1)

| № | Функція / модуль | Тест | Вхідні дані | Очікуваний результат |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `validate_product_payload` | `test_valid_payload_is_cleaned` | `name="  Парка  "`, `price="2800.5"` | Помилок немає, пробіли обрізано, ціна `2800.5` |
| 2 | `validate_product_payload` | `test_invalid_payload_returns_error` | `name=""`, `price=-10` | Помилки для `name` і `price` |
| 3 | `validate_product_payload` | `test_invalid_payload_returns_error` | `price="abc"` | Повідомлення «має бути коректним числом» |
| 4 | `validate_feedback_payload` | `test_invalid_email_is_rejected` | `email="not-an-email"` | Відхилено з помилкою email |
| 5 | `validate_feedback_payload` | `test_short_name_and_message_are_rejected` | `name="І"`, `message="Ок"` | Дві помилки: name і message |
| 6 | `validate_order_payload` | `test_valid_order_is_cleaned` | `coupon_code=" sale10 "` | Промокод `SALE10`, ціна позиції числом |
| 7 | `validate_order_payload` | `test_invalid_item_fields_are_rejected` | `quantity=0` | Помилка «додатним цілим числом» |
| 8 | `calculate_order_totals` | `test_totals_with_ten_percent_discount` | `price=3200`, знижка `10 %` | Знижка `320.0`, підсумок `2880.0` |
| 9 | `calculate_order_totals` | `test_discount_percent_boundaries` | знижка `150 %`, `-20 %`, `None` | Обмеження діапазоном `0–100 %` |
| 10 | `normalize_coupon_code` | `test_normalize_coupon_code` | `" sale10 "`, `""`, `None` | `SALE10`, `None`, `None` |
| 11 | `parse_pagination` | `test_invalid_pagination_is_rejected` | `page=0`, `per_page=51` | `ValueError` з описом |
| 12 | `paginate` | `test_last_page` | 10 елементів, сторінка 4, по 3 | 1 елемент, `has_next=False` |
| 13 | `paginate` | `test_empty_list` | порожній список | `total_items=0`, `total_pages=1` |

---

## 4. Архітектура тестового процесу

```mermaid
flowchart TD
    A[pytest] --> B{Маркер тесту}
    B -->|unit| C[services/validation.py]
    C --> C1[Валідація товару]
    C --> C2[Валідація відгуку]
    C --> C3[Валідація замовлення]
    C --> C4[Розрахунок суми]
    C --> C5[Пагінація]
    B -->|integration| D[Flask test_client]
    D --> E[HTTP-маршрут /api/v1 або /api/v2]
    E --> F[services/validation.py]
    F --> G[(Тимчасова SQLite)]
    G --> H[JSON-відповідь + статус-код]
```

**Різниця між видами тестів:**

| | **Unit-тести** | **Integration-тести** |
| :--- | :--- | :--- |
| Об'єкт перевірки | Одна функція | Весь ланцюжок: маршрут → валідація → БД → JSON |
| Залежності | Без Flask, БД і мережі | Реальні Flask `test_client` і тимчасова SQLite |
| Швидкість | Дуже швидкі (64 тести ≈ 0,2 с) | Повільніші |
| Що ловить | Помилки в логіці | Помилки в «склейці» компонентів, коди відповідей, формат JSON |

---

## 5. Ключові фрагменти реалізованого коду

### 5.1. Чиста функція розрахунку вартості замовлення
```python
def calculate_order_totals(items, discount_percent=0):
    raw_total = round(sum(float(item['price']) * int(item['quantity']) for item in items), 2)

    try:
        percent = float(discount_percent or 0)
    except (TypeError, ValueError):
        percent = 0.0
    percent = min(max(percent, 0.0), 100.0)

    discount_amount = round(raw_total * percent / 100.0, 2)
    total_price = max(0.0, round(raw_total - discount_amount, 2))

    return {
        'raw_total': raw_total,
        'discount_amount': discount_amount,
        'total_price': total_price,
    }
```

### 5.2. Unit-тест за схемою AAA
```python
def test_totals_with_ten_percent_discount(self):
    # Arrange — готуємо вхідні дані
    items = [{'price': 3200.0, 'quantity': 1}]

    # Act — викликаємо функцію
    totals = calculate_order_totals(items, discount_percent=10)

    # Assert — перевіряємо результат
    assert totals['discount_amount'] == 320.0
    assert totals['total_price'] == 2880.0
```

### 5.3. Параметризований тест граничних значень
```python
@pytest.mark.parametrize(
    'percent, expected_discount, expected_total',
    [
        (0, 0.0, 1000.0),
        (100, 1000.0, 0.0),
        (150, 1000.0, 0.0),
        (-20, 0.0, 1000.0),
        (None, 0.0, 1000.0),
        ('bad', 0.0, 1000.0),
    ],
)
def test_discount_percent_boundaries(self, percent, expected_discount, expected_total):
    items = [{'price': 1000.0, 'quantity': 1}]

    totals = calculate_order_totals(items, discount_percent=percent)

    assert totals['discount_amount'] == expected_discount
    assert totals['total_price'] == expected_total
```

### 5.4. Фікстура з окремою тестовою базою даних
```python
@pytest.fixture()
def app(tmp_path):
    from app import app as flask_app

    original_database = flask_app.config['DATABASE']
    flask_app.config.update(
        TESTING=True,
        DATABASE=str(tmp_path / 'test.sqlite'),
    )

    with flask_app.app_context():
        models.init_db(flask_app)

    yield flask_app

    flask_app.config['DATABASE'] = original_database
```

### 5.5. Налаштування pytest
```ini
[pytest]
testpaths = tests
python_files = test_*.py
pythonpath = .
addopts = -ra --strict-markers
markers =
    unit: швидкі модульні тести без Flask і бази даних
    integration: інтеграційні тести API з тимчасовою тестовою базою даних
```

---

## 6. Результати тестування

### 6.1. Запуск unit-тестів
Команда:
```powershell
.\.venv\Scripts\python.exe -m pytest
```

Результат:
```text
============================= test session starts =============================
collected 64 items

tests\test_unit_calculations.py ..............................           [ 46%]
tests\test_unit_validation.py ..................................         [100%]

============================== 64 passed in 0.15s ==============================
```

### 6.2. Покриття коду
Команда:
```powershell
.\.venv\Scripts\python.exe -m pytest --cov=services --cov-report=term-missing --cov-report=html:htmlcov
```

Результат:
```text
Name                     Stmts   Miss  Cover   Missing
------------------------------------------------------
services\__init__.py         0      0   100%
services\validation.py     120      0   100%
------------------------------------------------------
TOTAL                      120      0   100%
Coverage HTML written to dir htmlcov
```

### 6.3. Перевірка сумісності з попередніми тестами
Старий набір `test_api.py` (25 тестів) після рефакторингу також проходить успішно:
```text
Ran 25 tests in 0.367s
OK
```
Це підтверджує, що винесення логіки в `services/validation.py` не зламало роботу REST API.

### 6.4. Друга частина роботи
Integration-тести API (мінімум 8 сценаріїв із кодами `200`, `201`, `400`, `404`), GitHub Actions і фінальний знімок покриття виконує напарник за інструкцією `lab-reports/TODO_LAB07_FOR_TEAMMATE.md`.

---

## 7. Висновки
У ході виконання першої половини лабораторної роботи №7 бізнес-логіку застосунку було відокремлено від Flask-маршрутів у чистий сервісний шар `services/validation.py`, що зробило її придатною для ізольованого тестування. Написано 64 unit-тести за схемою AAA з використанням параметризації та перевіркою негативних і граничних випадків. Налаштовано `pytest.ini`, маркери `unit`/`integration` і фікстури з окремою тимчасовою базою даних, завдяки чому тести не змінюють робочу `db.sqlite`. Покриття сервісного шару становить 100 %, а попередні 25 API-тестів після рефакторингу продовжують проходити. Для напарника підготовлено детальну інструкцію з написання integration-тестів, що завершує командну частину роботи.
