# Arqa: driver shift journal

[![tests](https://github.com/SsToRR/arqa/actions/workflows/tests.yml/badge.svg)](https://github.com/SsToRR/arqa/actions/workflows/tests.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)

**Live demo:** https://arqa-one.vercel.app

A small web service for a single taxi driver. It records trips by day, shows a financial summary (revenue, commission, net, cash and card), and lets the driver add trips with protection against duplicates. The interface is in Russian and amounts are in tenge.

![Desktop screenshot](docs/screenshots/desktop.png)

## Stack

Python, FastAPI, SQLAlchemy 2, SQLite, Pydantic 2 and Pytest. The frontend is plain HTML, CSS and JavaScript with no build step.

## Highlights

- **Idempotent writes.** `POST /api/trips` returns `201` for a new trip and `200` with the stored record for a repeated ID. Uniqueness is enforced by the SQLite primary key, so it holds under concurrent inserts.
- **Correct money handling.** Amounts are stored and summed as `Decimal`/`Numeric` with two decimal places, never as floats.
- **Time zones done properly.** A trip belongs to the day of its `start` in its own UTC offset, not UTC. "Today" is computed in `Asia/Qyzylorda` regardless of the machine's zone. Overnight trips are allowed.
- **Validation on both sides.** Invalid input returns `422`.
- **Tests** cover the required totals, duplicates, invalid fields, overnight trips, time zones, sorting, empty days, decimal amounts, persistence across restarts and repeated JSON import.

## Run locally

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000. Interactive API docs are at `/docs`. Seed trips from `data/trips.json` are imported on startup without creating duplicates.

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/trips?date=2026-10-01` | Trips for a day, sorted by start time |
| `GET` | `/api/summary?date=2026-10-01` | `trips`, `revenue`, `commission`, `net`, `cash`, `card` |
| `POST` | `/api/trips` | Add a trip (idempotent by `id`) |

## Tests

```bash
python -m pytest -q
```

## Deployment note

On Vercel the app uses SQLite in `/tmp`, so the demo's data is temporary and is not shared between function instances. For persistent storage, run it on a server with a persistent disk.

---

## На русском

### Дневник смен водителя

Небольшой веб-сервис для одного водителя: учёт поездок по дням, финансовая сводка и добавление записей с защитой от дублей. Интерфейс на русском, суммы в тенге.

#### Стек

Python 3.10+, FastAPI, SQLAlchemy 2, SQLite, Pydantic 2, Pytest. Интерфейс: HTML, CSS, JavaScript без сборки. Шрифт Golos Text хранится локально; лицензия SIL Open Font License в `static/fonts/OFL.txt`. Для работы интерфейса внешние ресурсы не требуются. Дорожная иллюстрация отображается из предоставленного пользователем изображения, ограниченного CSS-областью.

#### Установка и запуск

Из корня проекта:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Открыть http://127.0.0.1:8000. Linux/macOS: использовать `.venv/bin/python` вместо `.\.venv\Scripts\python.exe`.

При запуске создаётся `driver.db`. Записи из `data/trips.json` импортируются по уникальному ID; перезапуск не создаёт дубли. Начальная дата интерфейса — 1 октября 2026 года, чтобы показать записи из ТЗ. Кнопка «Сегодня» выбирает текущую дату в `Asia/Qyzylorda`, независимо от часового пояса компьютера. Другая начальная дата: `/?date=2026-10-06`.

`DATABASE_URL` позволяет указать другой файл SQLite, например `sqlite:///D:/data/driver.db`. Родительская папка должна существовать. База не включается в Git; для резервной копии остановите приложение и скопируйте файл.

#### Развёртывание на Vercel без PostgreSQL

Vercel обнаруживает FastAPI через корневой `index.py`. Версия Python для хостинга закреплена в `.python-version`. Локально приложение использует постоянный `driver.db`; на Vercel (`VERCEL=1`) автоматически выбирается SQLite в доступной для записи временной папке `/tmp`. Дополнительные сервисы и переменные окружения для демо не нужны.

1. Открыть https://vercel.com/new и импортировать `SsToRR/arqa`.
2. Выбрать FastAPI, Root Directory оставить корнем репозитория.
3. Build Command и Output Directory оставить со стандартными значениями без переопределения.
4. Если ранее добавлен `DATABASE_URL`, удалить его либо указать `sqlite:////tmp/driver.db`.
5. Нажать Deploy. Для уже созданного проекта развернуть последний коммит ветки `main`.

Это **демо с временным хранением**: записи в `/tmp` могут исчезнуть при замене экземпляра функции или развёртывании; разные экземпляры не делят одну базу. Уникальность ID гарантируется только внутри базы конкретного экземпляра. Для постоянного хранения SQLite требуется сервер с постоянным диском. Подробности: [файловая система Vercel](https://vercel.com/docs/functions/runtimes), [SQLite на Vercel](https://vercel.com/kb/guide/is-sqlite-supported-in-vercel).

#### API

- `GET /api/trips?date=2026-10-01` — поездки, отсортированные по времени начала.
- `GET /api/summary?date=2026-10-01` — `date`, `trips`, `revenue`, `commission`, `net`, `cash`, `card`.
- `POST /api/trips` — добавление поездки; 201 для новой, 200 с существующей записью для повторного ID. Уже сохранённая запись не изменяется.
- `/docs` — интерактивная документация API.

Пример тела POST:

```json
{
  "id": "t3",
  "start": "2026-10-01T10:00:00+05:00",
  "end": "2026-10-01T10:30:00+05:00",
  "amount": 3000,
  "payment": "cash",
  "commission": 450
}
```

ID непустой, максимум 100 символов. Сумма положительная, комиссия неотрицательная, максимум два десятичных знака. Окончание строго позже начала. Способ оплаты только `cash` или `card`. Даты должны содержать часовой пояс. Неверные данные возвращают 422. Уникальность ID обеспечивает первичный ключ SQLite, включая конкурентную вставку. День определяется датой `start` с переданным смещением, а не UTC. Интерфейс вводит время Казахстана (UTC+5). Ночная поездка допускает окончание следующей датой.

Деньги хранятся и суммируются как Decimal/Numeric с точностью до двух знаков. Комиссия задаётся в тенге вручную; процентный расчёт не применяется. Если комиссия превышает сумму поездки, чистый доход отрицательный — ТЗ этого не запрещает.

#### Тесты

```powershell
python -m pytest -q
```

Изолированные временные базы. Проверяются обязательные расчёты 3900/585/3315 и защита от дублей, неверные поля, ночные поездки, часовые пояса, сортировка, пустой день, дробные суммы, сохранение после перезапуска и повторный импорт JSON.

#### Реализованные требования

Выбор дня стрелками и календарём, переход на сегодня, шесть показателей, список поездок с ID и длительностью, форма добавления в боковой панели, предварительная сумма на руки, серверная и клиентская валидация, идемпотентность по ID, SQLite, исходный JSON, API и тесты. Интерфейс поддерживает узкие экраны, клавиатуру, видимый фокус, сообщения об ошибках и пустое состояние.

Авторизация, несколько водителей, редактирование, удаление, карты, GPS, расстояния, платёжные системы и сложная аналитика не входят в проект. Исходный код: [GitHub — SsToRR/arqa](https://github.com/SsToRR/arqa).

#### Использование ИИ

Codex использован для разработки интерфейса, FastAPI-приложения, моделей, валидации, тестов и документации. При сверке референса с ТЗ обнаружены различия: на изображении отсутствует ID и показана процентная комиссия. В реализации добавлен ID, комиссия заменена на абсолютную сумму. Проверки выполнены автоматически агентом; самостоятельные изменения пользователя не заявляются. Служебный модуль дизайн-навыка не запустился, поэтому дизайн реализован по ТЗ и скриншоту без него.

#### Скриншоты

![Дневник на широком экране](docs/screenshots/desktop.png)

[Вид на мобильном экране](docs/screenshots/mobile.png)
