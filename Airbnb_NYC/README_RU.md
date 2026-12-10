# 🏠 Дашборд анализа рынка Airbnb в Нью-Йорке
##### [← Назад к портфолио](../README_RU.md) | [Switch to English](README.md)

![Airbnb Dashboard](images/Airbnb_NYC.png)

## 🇷🇺 О проекте

Интерактивный дашборд в Power BI для анализа рынка краткосрочной аренды в Нью-Йорке.

## 🎯 Бизнес-задача

**Контекст:** Инвесторам в short-term rental нужны данные для принятия решений о максимальной доходности. Неправильный выбор района или типа жилья может привести к убыткам вместо прибыли.

**Задача:** Провести анализ рынка для выявления лучших инвестиционных возможностей:
- В каких районах больше всего объектов?
- Какие типы жилья наиболее распространены?
- В каких районах самые высокие средние цены?
- Какой уровень заполняемости по NYC?
- Какие районы предлагают лучший инвестиционный потенциал?

**Бизнес-ценность:** Инвестиционные решения на основе данных могут увеличить доход от аренды на 20-40%.

## 🛠️ Инструменты
- Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query (очистка и трансформация данных)
- CSV (источник данных)

## Что я сделал

### 1. Подготовка данных
- Импортировал датасет Airbnb Open Data (~102,599 объектов, NYC, 26 колонок)
- Очистил данные в Power Query:
  - Исправил опечатки в названиях районов ("brookln" → "Brooklyn", "manhatan" → "Manhattan")
  - Обработал пропущенные значения ("Unknown" → отфильтровано из анализа)
  - Проверил типы данных и удалил ошибки

### 2. DAX-меры

**Total Listings**

Мера:
```dax
🏠 Total Listings = COUNTROWS('Airbnb_Open_Data')
```

**Average Price/Night**

Мера:
```dax
💵 Avg. Price/Night = AVERAGE('Airbnb_Open_Data'[price])
```

**Occupancy Rate**

Мера:
```dax
📈 Occupancy Rate = 
DIVIDE(
    365 - AVERAGE('Airbnb_Open_Data'[availability 365]),
    365
)
```

**Avg Reviews/Month**

Мера:
```dax
⭐ Avg. Reviews/Month = AVERAGE('Airbnb_Open_Data'[reviews per month])
```

### 3. Визуализация
- **KPI-карточки** — ключевые метрики сверху (Total Listings, Avg Price, Occupancy Rate, Avg Reviews)
- **Stacked bar chart** — объекты по районам с разбивкой по типу жилья
- **Bar chart** — средняя цена по районам
- **Donut chart** — распределение типов жилья
- **Scatter plot** — корреляция цены и отзывов
- **Слайсеры** — интерактивные фильтры по районам и типам жилья

### 4. Дизайн
- Чистый профессиональный дизайн с кастомной стилизацией
- KPI сверху для быстрого обзора
- Структура "сверху вниз": от общих цифр к деталям
- Интерактивные фильтры (район, тип жилья)
- Блок с ключевыми инсайтами и практическими выводами

![Airbnb Dashboard](images/Airbnb_NYC.gif)

## Применённые навыки

- Работа с Power Query (очистка, трансформация, обработка пропущенных данных)
- Написание DAX-мер (COUNTROWS, AVERAGE, DIVIDE, CALCULATE, FORMAT)
- Дизайн дашбордов и UX
- Бизнес-аналитика и выявление инсайтов
- Работа с большими CSV-датасетами (100K+ строк, 26 колонок)
- Оценка качества данных и документирование

## 📈 Ключевые инсайты
- **Лидер рынка:** Manhattan — больше всего объектов (~27,000)
- **Структура жилья:** 52.38% — entire home/apartment
- **Лидер по цене:** Staten Island — самая высокая средняя цена ($445) среди районов
- **Заполняемость:** средний occupancy rate — 61%
- **Качество данных:** найдены и исправлены опечатки в названиях районов, отфильтрована категория "Unknown"

## 💡 Рекомендации
1. **Для инвесторов:** Staten Island — для премиум-ценообразования, Manhattan — для объёма
2. **Тип жилья:** фокус на entire home/apt (52% рынка)
3. **Качество данных:** всегда валидировать названия районов в датасетах Airbnb
4. **Насыщенность рынка:** у Brooklyn хороший баланс между количеством объектов и конкуренцией

## 📂 Датасет
Это учебный проект на публичном датасете, но задача сформулирована как от реального бизнеса.

**Источник:** [Airbnb Open Data на Kaggle](https://www.kaggle.com/datasets/arianazmoudeh/airbnbopendata) (оригинал: InsideAirbnb NYC)

**Затрачено времени:** 4 дня


## 🗂️ Другие проекты

| | | |
|---|---|---|
| <a href="../WB_Ozon_Analytics/README_RU.md"><img src="../WB_Ozon_Analytics/Images/WB_Ozon_Analytics.png" width="300" alt="WB / Ozon"></a> | <a href="../RavenStack/README_RU.md"><img src="../RavenStack/Images/RavenStack.png" width="300" alt="RavenStack"></a> | <a href="../Amazon_Ecommerce/README_RU.md"><img src="../Amazon_Ecommerce/Images/Amazon_Ecommerce.png" width="300" alt="Amazon"></a> |
| **WB / Ozon** | **RavenStack — SaaS Retention & Revenue** | **Amazon E-Commerce** |
| Аналитика маркетплейсов | Выручка и удержание B2B SaaS | Аналитика маркетплейса США |

| | | |
|---|---|---|
| <a href="../Olist_Ecommerce/README_RU.md"><img src="../Olist_Ecommerce/Images/Olist_Ecommerce.png" width="300" alt="Olist"></a> | <a href="../Superstore/README_RU.md"><img src="../Superstore/Images/Superstore.png" width="300" alt="Superstore"></a> | <a href="../Telco_Churn/README_RU.md"><img src="../Telco_Churn/Images/Churn_Dashboard.png" width="300" alt="Telco Churn"></a> |
| **Olist E-Commerce** | **Superstore** | **Telco Churn** |
| Бразильский e-commerce | Ритейл-аналитика | Отток клиентов телекома |

| | | |
|---|---|---|
| <a href="../HR_Employee_Attrition/README_RU.md"><img src="../HR_Employee_Attrition/images/HR_dashboard.png" width="300" alt="HR"></a> | <a href="../AdventureWorks_Sales_Dashboard/README_RU.md"><img src="../AdventureWorks_Sales_Dashboard/images/AdventureWorks_Sales_Dashboard.png" width="300" alt="AdventureWorks"></a> | <a href="../Netflix_analysis/README_RU.md"><img src="../Netflix_analysis/images/Netflix_dashboard3.png" width="300" alt="Netflix"></a> |
| **HR Analytics** | **AdventureWorks Sales** | **Netflix Analysis** |
| Текучесть персонала | Розничные продажи и дистрибуция | Анализ контента Netflix |

[← Назад к портфолио](../README_RU.md)
