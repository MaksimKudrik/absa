# ABSA — аспектный анализ тональности отзывов

Проект для анализа русскоязычных отзывов о товарах: определение тем, извлечение аспектов и классификация тональности. Результаты агрегируются по товарным категориям в иерархии **категория → тема → аспект → тональность**.

Основной эксперимент выполняется в Kaggle Notebook: [ABSA Improved](https://www.kaggle.com/code/maksimkudrik/absa-improved).

## Возможности

- Совместная модель на базе русскоязычного BERT (`ai-forever/ruBert-base`).
- Извлечение аспектов из текста с BIO-разметкой.
- Классификация тональности аспектов: `positive`, `negative`, `neutral`.
- Определение основной темы отзыва.
- Агрегация результатов по товарным категориям.
- Формирование сводных таблиц по категориям, темам и аспектам.
- Исключение служебного аспекта «общее» из детализированного отчёта.

## Структура репозитория

```text
.
├── .github/
│   └── workflows/
│       ├── kaggle-pull.yml       # Ручная синхронизация Kaggle → GitHub
│       └── kaggle-push.yml       # Автоматическая синхронизация GitHub → Kaggle
└── notebooks/
    ├── absa-improved.ipynb       # Основной ноутбук: обучение и анализ
    └── kernel-metadata.json      # Настройки Kaggle Kernel и подключённые датасеты
```

## Данные

Ноутбук использует два Kaggle Dataset:

| Назначение | Kaggle Dataset | Файл |
|---|---|---|
| Обучение модели | [dataset](https://www.kaggle.com/datasets/maksimkudrik/dataset) | `wb_clear.csv` |
| Анализ отзывов по категориям | [dataset-claster](https://www.kaggle.com/datasets/maksimkudrik/dataset-claster) | `wb_reviews.csv` |

Ожидаемые пути в среде Kaggle:

```text
/kaggle/input/datasets/maksimkudrik/dataset/wb_clear.csv
/kaggle/input/datasets/maksimkudrik/dataset-claster/wb_reviews.csv
```

Датасеты не хранятся в этом репозитории. Для запуска на Kaggle убедитесь, что оба набора данных доступны ноутбуку через Input.

## Запуск

1. Откройте [ноутбук на Kaggle](https://www.kaggle.com/code/maksimkudrik/absa-improved).
2. Проверьте подключение обоих датасетов в разделе **Input**.
3. Выберите доступный accelerator в настройках ноутбука, если он требуется для обучения.
4. Выполните ячейки последовательно.
5. Если готового checkpoint нет, выполните этап обучения; затем запустите анализ отзывов по товарным категориям.

В ноутбуке используются Python-библиотеки PyTorch, Transformers, pandas, NumPy, scikit-learn, tqdm, sentencepiece и safetensors. Установка основных зависимостей приведена в первой секции ноутбука.

## Результаты

После анализа формируются CSV-файлы:

- `by_product_category_summary.csv` — сводка по товарным категориям;
- `by_category_topics.csv` — распределение тем внутри категорий;
- `by_category_topic_aspects.csv` — тональность аспектов внутри тем и категорий.

В Kaggle эти файлы сохраняются в `/kaggle/working` и доступны в Output после выполнения ноутбука.

## Синхронизация с Kaggle

GitHub Actions поддерживает два направления синхронизации:

### GitHub → Kaggle

Workflow **Sync notebook to Kaggle** запускается при push в `main`, если изменены:

- `notebooks/absa-improved.ipynb`;
- `notebooks/kernel-metadata.json`;
- `.github/workflows/kaggle-push.yml`.

Также его можно запустить вручную через **Actions → Sync notebook to Kaggle → Run workflow**.

Для авторизации в GitHub repository secrets должен быть настроен `KAGGLE_API_TOKEN`.

### Kaggle → GitHub

Workflow **Pull notebook from Kaggle** запускается вручную через **Actions → Pull notebook from Kaggle → Run workflow**. Он получает актуальную версию ноутбука и metadata из Kaggle и коммитит изменения в `main`, если они есть.

Оба workflow используют один секрет `KAGGLE_API_TOKEN`. Не публикуйте токен в коде, notebook или логах.

> Автоматическая обратная синхронизация намеренно не включена: это предотвращает циклические коммиты между GitHub и Kaggle.

## Воспроизводимость и ограничения

- Результаты зависят от версий библиотек, доступного вычислительного ускорителя, данных и параметров обучения.
- Перед запуском обучения проверьте пути к датасетам и наличие необходимых checkpoint-файлов.
- Метрики и качество модели следует оценивать по фактическому запуску ноутбука; README не заявляет заранее достигнутых значений.

## Лицензия

Лицензия пока не добавлена. До её выбора права на использование и распространение содержимого репозитория не следует считать предоставленными.
