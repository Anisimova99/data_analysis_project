# Lab 1 — Предобработка данных и визуализация

## Набор данных
Датасет `insurance.csv` с Kaggle (Medical Cost Personal Datasets).

## Состав показателей и типы данных
- age (int) — возраст;
- sex (object) — пол;
- bmi (float) — индекс массы тела;
- children (int) — число детей;
- smoker (object) — курит ли;
- region (object) — регион;
- charges (float) — страховые выплаты.

## Библиотеки
- pandas — загрузка и обработка данных;
- numpy — числовые операции;
- matplotlib, seaborn — визуализация.

## Методы предобработки
- `df.info()` — проверка типов и пропусков;
- `df.isnull().sum()` — подсчёт пропусков;
- `pd.to_numeric()` / `astype()` — преобразование типов;
- `df.describe()` — описательная статистика;
- `df.dropna()` / `df.fillna()` — обработка пропусков;
- визуализации: гистограммы, boxplot, heatmap корреляций.
