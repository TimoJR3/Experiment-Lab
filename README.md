<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: reduce)" srcset="assets/portfolio/experiment-mobile.jpg">
  <source media="(max-width: 640px)" srcset="assets/portfolio/experiment-mobile.gif">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/portfolio/experiment.jpg">
  <img alt="Experiment Lab — расчёт выборки и анализ A/B-тестов" src="assets/portfolio/experiment.gif" width="100%">
</picture>

Собрал сервис для A/B-тестов. Он рассчитывает размер выборки, распределяет
пользователей по группам и проверяет, как изменились конверсия и выручка.
На примере оплаты в интернет-магазине показываю весь путь от дизайна теста до решения.

Python · SciPy · PostgreSQL · FastAPI · Streamlit

## Пример отчёта на синтетических данных

![Статистические результаты A/B-теста, оценка эффекта и вывод по метрикам](docs/assets/screenshots/05_statistical_results.png)

В этом прогоне у тестовой группы ниже средний чек. Данных пока недостаточно,
чтобы уверенно связать разницу с изменением в оформлении заказа.

## Пример: сколько трафика нужно

Отдельно рассчитал выборку для теста с базовой конверсией в оплату 13,4%.
Уровень значимости — 5%, мощность — 80%, группы равные.
Минимальный эффект, который хотим обнаружить (MDE), задаю относительно базовой конверсии.

| Хотим заметить рост | Конверсия treatment | Пользователей на группу | Всего |
|---|---:|---:|---:|
| +3% (относительно) | 13,80% | 114 144 | 228 288 |
| +5% | 14,07% | 41 430 | 82 860 |
| +10% | 14,74% | 10 566 | 21 132 |

<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: reduce)" srcset="assets/portfolio/insight-mobile.jpg">
  <source media="(max-width: 640px)" srcset="assets/portfolio/insight-mobile.gif">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/portfolio/insight.jpg">
  <img alt="При базовой конверсии 13,4% для обнаружения относительного роста на 3% нужно 114 144 участника на группу, а для роста на 5% — 41 430." src="assets/portfolio/insight.gif" width="100%">
</picture>

Чтобы заметить рост на 3%, нужно **в 2,76 раза больше участников**, чем для роста на 5%.
При 75 000 пользователей на группу минимально заметный эффект — около +3,7%.
Если ожидаю меньший эффект, потребуется больше трафика или более чувствительная
метрика. При наличии данных до эксперимента можно проверить, поможет ли CUPED.

```bash
curl -X POST http://localhost:8000/design/sample-size \
  -H "Content-Type: application/json" \
  -d '{"baseline_rate": 0.134, "mde_relative": 0.05}'
```

## Что умеет

[![CI](https://github.com/TimoJR3/Experiment-Lab/actions/workflows/ci.yml/badge.svg)](https://github.com/TimoJR3/Experiment-Lab/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11-3776AB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688)

**Роль:** Product / Data Analyst · **Стек:** Python, SciPy, statsmodels,
PostgreSQL, FastAPI, Streamlit, pytest, Docker, GitHub Actions

| Этап | Что считается | Где в коде |
|---|---|---|
| Дизайн | размер выборки, мощность, MDE для конверсии | `app/experiments/design.py` |
| Сплит | детерминированный hash `experiment_key:user_id` → bucket 0–99 | `app/experiments/assignment.py` |
| Валидность | SRM: χ²-тест фактического разбиения против плана (порог 0,001) | `app/experiments/design.py` |
| Метрики | `conversion_rate`, ARPU, AOV, `purchase_rate`, uplift | `app/experiments/metrics.py` |
| Тесты | z-тест для долей, t-тест Уэлча, 95% доверительные интервалы | `app/experiments/metrics.py` |
| Снижение дисперсии | CUPED по ковариате до эксперимента | `app/experiments/design.py` |
| Множественные сравнения | поправка Холма для нескольких метрик и вариантов | `app/experiments/design.py` |

## Как читаю результат

При плане 50/50 проверяю, насколько фактические доли групп отличаются от ожидаемых.

<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: reduce)" srcset="assets/portfolio/analysis-mobile.jpg">
  <source media="(max-width: 640px)" srcset="assets/portfolio/analysis-mobile.gif">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/portfolio/analysis.jpg">
  <img alt="Пример плана A/B-теста. Половина трафика направляется в контрольную группу A, половина в тестовую группу B." src="assets/portfolio/analysis.gif" width="100%">
</picture>

1. **SRM.** Если разбиение не совпадает с планом (p < 0,001), метрики не
   интерпретирую: сначала ищу ошибку в сплите или логировании.
2. **Главная метрика.** Смотрю на размер эффекта и доверительный интервал, а не
   только на p-value. Если интервал пересекает 0, направление эффекта не доказано.
3. **Деньги.** ARPU и AOV скошены, поэтому для них t-тест Уэлча и осторожная
   трактовка; CUPED сужает интервал, если есть метрика до эксперимента.
4. **Несколько метрик.** Решение принимаю по заранее выбранной главной метрике;
   для остальных применяю поправку Холма.
5. **Бизнес-смысл.** Статистически значимый, но маленький эффект может не окупить
   внедрение.

Подробнее: [заметки по A/B-тестам](https://github.com/TimoJR3/Experiment-Lab/blob/main/docs/ab_testing_notes.md),
[метрики и формулы](https://github.com/TimoJR3/Experiment-Lab/blob/main/docs/metrics.md).

## Архитектура

```mermaid
flowchart LR
    G["Генератор synthetic users/events"] --> DB[("PostgreSQL<br/>users · events · experiments<br/>variants · assignments · results")]
    DB --> E["Metrics engine<br/>z-test · Welch · CI · CUPED"]
    E --> API["FastAPI"]
    API --> D["Streamlit dashboard"]
```

Dashboard читает данные только через API. Все эндпоинты с примерами запросов и
ответов: [docs/api.md](https://github.com/TimoJR3/Experiment-Lab/blob/main/docs/api.md).

| Обзор данных | Метрики control vs treatment |
|---|---|
| ![Обзор](docs/assets/screenshots/01_dashboard_overview.png) | ![Метрики](docs/assets/screenshots/04_metrics.png) |

## Запуск

```bash
git clone https://github.com/TimoJR3/Experiment-Lab.git
cd Experiment-Lab
cp .env.example .env
docker compose up --build -d
docker compose exec api python -m app.db.prepare_demo
```

- Dashboard: `http://localhost:8501` (эксперимент `big_data_checkout_test`)
- Swagger: `http://localhost:8000/docs`

Проверки (то же запускает CI):

```bash
pip install -r requirements.txt
pytest -q
ruff check .
```

## Ограничения

- Данные синтетические: события сгенерированы по заданным вероятностям.
- Нет последовательного тестирования (sequential testing), поэтому «подглядывать»
  в результат до набора выборки нельзя.
- Сплит без стратификации.

## Структура

```text
app/experiments/   дизайн эксперимента, сплит, метрики, генератор данных
app/api/           FastAPI-маршруты
app/services/      сервисный слой
dashboard/         Streamlit
sql/               схема PostgreSQL
tests/             pytest: статистика, API, сервисы
docs/              API, архитектура, словарь данных, решения
```

## Документация

- [Продуктовый кейс](https://github.com/TimoJR3/Experiment-Lab/blob/main/docs/product_case.md)
- [API](https://github.com/TimoJR3/Experiment-Lab/blob/main/docs/api.md)
- [Архитектура](https://github.com/TimoJR3/Experiment-Lab/blob/main/docs/architecture.md)
- [Жизненный цикл эксперимента](https://github.com/TimoJR3/Experiment-Lab/blob/main/docs/experiment_flow.md)
- [Словарь данных](https://github.com/TimoJR3/Experiment-Lab/blob/main/docs/data_dictionary.md)
- [Решения по данным](https://github.com/TimoJR3/Experiment-Lab/blob/main/docs/decisions.md)

## License

MIT
