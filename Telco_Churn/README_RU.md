# 📉 Дашборд анализа оттока клиентов Telco Customer Churn
##### [← Назад к портфолио](../README_RU.md) | [Switch to English](README.md) 

![Telco Customer Churn](Images/Churn_Dashboard.png)

## 🇷🇺 О проекте

Минималистичный дашборд в Power BI для анализа причин и стоимости ухода клиентов телеком-оператора.

### 🎯 Бизнес-задача

**Контекст:** Телеком-оператор обслуживает 7 043 абонентов телефонии и интернета (Калифорния). Около 26% клиентов прекращают обслуживание, каждый уход означает потерю рекуррентной выручки.
**Задача:** Создать единое окно мониторинга оттока, отвечающее на вопросы:
- Каков общий уровень оттока и сколько выручки теряется?
- Какой тип контракта наиболее рискован?
- Какие интернет-тарифы генерируют основной отток?
- На каком этапе стажа клиенты уходят чаще всего?
- Есть ли различия в оттоке по демографии?

**Бизнес-ценность:** Удержание существующего абонента дешевле привлечения нового. Сегментация по риску ухода позволяет направить ресурсы на критические группы до момента расторжения, а не постфактум.

## 🛠️ Инструменты

- Power BI Desktop
- DAX
- Power Query (очистка и трансформация данных)
- CSV (источник данных)

## Что я сделал

### 1. Подготовка данных
- Переименовал столбцы под читаемый вид: `customerID` → `CustomerID`, `gender` → `Gender`, `tenure` → `Tenure`, `MonthlyCharges` → `MonthlyRevenue`.
- Задал типы данных: `Tenure` — Whole Number, `MonthlyRevenue` — Decimal Number, `Churn` — Text.
- Заменил значения в столбце `Churn`: `Yes` → `Left`, `No` → `Stayed` (единый вид для фильтров и мер).
- Создал условный столбец `Experience segment` по стажу: `Tenure ≤ 12` → `Novice`, `≤ 24` → `Mid-term`, иначе → `Loyal`.

### 2. DAX-меры

**Total Customers**
```dax
Total Customers = COUNTROWS('Telco')
```

**Churned Customers**
```dax
Churned Customers = CALCULATE(COUNTROWS('Telco'), 'Telco'[Churn] = "Left")
```

**Lost Revenue**
```dax
Lost Revenue = CALCULATE(SUM('Telco'[MonthlyRevenue]), 'Telco'[Churn] = "Left")
```

**Churn Rate**
```dax
Churn Rate = 
DIVIDE(
    CALCULATE(COUNTROWS('Telco'), 'Telco'[Churn] = "Left"),
    COUNTROWS('Telco'),
    0
)
```

**Avg Tenure (Months)**
```dax
Avg Tenure (Months) = AVERAGE('Telco'[Tenure])
```

### 3. Визуализация
- **KPI-карточки** — Churn Rate, Lost Revenue, Avg Tenure с png-иконками.
- **Bar Chart** — отток по типу контракта (`Contract` × `Churn Rate %`).
- **Donut Chart** — распределение ушедших по интернет-тарифам (`InternetService`)
- **Column Chart** — ушедшие клиенты по когортам стажа (`Experience segment` × `Churned Customers`).
- **Table** — детализация по демографии (`Gender`, `Senior Citizens`, `Total Customers`, `Churn Rate %`), сортировка по оттоку.
- Подписи данных включены на столбчатых диаграммах для мгновенного чтения.

### 4. Дизайн
- Строгий минимализм: фон `#EEEEEE`, карточки `#FFFFFF`, скругления 30px.
- Убраны рамки и дублирующиеся заголовки. Числовые оси и горизонтальные сетки оставлены на столбчатых диаграммах для чтения масштаба; значения дополнительно продублированы подписями данных.
- Цветовая схема: синий, белый, серый.
- Иконки интегрированы внутрь KPI-карточек через визуализацию image.
- Спарклайны не использованы: в датасете нет временной колонки, линия по стажу имитировала бы тренд, которого в данных нет.

![Churn_Dashboard Preview](Images/Telco_Churn.gif)

## Применённые навыки

- Работа с Power Query (переименование, типы, замена значений, условные столбцы)
- Написание DAX-мер (COUNTROWS, CALCULATE, SUM, AVERAGE, DIVIDE) с защитой от деления на ноль
- Фильтрация на уровне визуала для разделения «вся база» и «ушедшие»
- Валидация метрик: Churn Rate 26.54% сверен с эталонным уровнем оттока датасета (~26%)
- UI дизайн дашбордов
- Оптимизация визуалов

## 📈 Ключевые инсайты

- **Общий отток:** 26.54% базы (1 869 из 7 043 ушли), потерянная выручка — $7.62M.
- **Контракт — главный драйвер:** помесячные контракты уходят в 42.71% случаев против 2.83% на двухлетних. Обязательство сроком снижает отток в ~15 раз.
- **Тариф:** оптоволокно (Fiber optic) даёт 69.4% всех ушедших (1 297 чел.), DSL — 24.56% (459), без интернета — 6.05% (113).
- **Стаж:** новички (Novice, 0–12 мес.) уходят массово — 1 037 чел. против 538 лояльных и 294 среднего сегмента. Критический период — первый год.
- **Демография:** различия по полу минимальны (Female 26.92% против Male 26.16%), пол не является значимым предиктором.

## 💡 Рекомендации

1. **Удержание:** сфокусировать ресурсы на первых 12 месяцах обслуживания и на владельцах month-to-month контрактов с Fiber optic.
2. **Контракты:** стимулировать переход на годовые/двухлетние договоры (скидка, бонус) — это снижает отток в ~15 раз (42.71% → 2.83%).
3. **Качество:** провести глубинный анализ сегмента Fiber optic (технические проблемы, онбординг, ценообразование) как источника 69% уходов.

## 📂 Датасет

Учебный проект на публичном датасете Telco Customer Churn, адаптированный под задачи реального телеком-анализа.

**Источник:** [Telco Customer Churn на Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

**Файл:** [📥 Скачать .pbix файл](https://raw.githubusercontent.com/Mangil123123/portfolio/main/Telco_Churn/Files/churn_dashboard.pbix) (итоговый отчёт, для просмотра понадобится бесплатная программа Power BI Desktop)

**Затрачено времени:** 5 дней


## 🗂️ Другие проекты

| | | |
|---|---|---|
| <a href="../WB_Ozon_Analytics/README_RU.md"><img src="../WB_Ozon_Analytics/Images/WB_Ozon_Analytics.png" width="300" alt="WB / Ozon"></a> | <a href="../RavenStack/README_RU.md"><img src="../RavenStack/Images/RavenStack.png" width="300" alt="RavenStack"></a> | <a href="../Amazon_Ecommerce/README_RU.md"><img src="../Amazon_Ecommerce/Images/Amazon_Ecommerce.png" width="300" alt="Amazon"></a> |
| **WB / Ozon** | **RavenStack — SaaS Retention & Revenue** | **Amazon E-Commerce** |
| Аналитика маркетплейсов | Выручка и удержание B2B SaaS | Аналитика маркетплейса США |

| | | |
|---|---|---|
| <a href="../Olist_Ecommerce/README_RU.md"><img src="../Olist_Ecommerce/Images/Olist_Ecommerce.png" width="300" alt="Olist"></a> | <a href="../Superstore/README_RU.md"><img src="../Superstore/Images/Superstore.png" width="300" alt="Superstore"></a> | <a href="../Airbnb_NYC/README_RU.md"><img src="../Airbnb_NYC/images/Airbnb_NYC.png" width="300" alt="Airbnb"></a> |
| **Olist E-Commerce** | **Superstore** | **Airbnb NYC** |
| Бразильский e-commerce | Ритейл-аналитика | Рынок аренды |

| | | |
|---|---|---|
| <a href="../HR_Employee_Attrition/README_RU.md"><img src="../HR_Employee_Attrition/images/HR_dashboard.png" width="300" alt="HR"></a> | <a href="../AdventureWorks_Sales_Dashboard/README_RU.md"><img src="../AdventureWorks_Sales_Dashboard/images/AdventureWorks_Sales_Dashboard.png" width="300" alt="AdventureWorks"></a> | <a href="../Netflix_analysis/README_RU.md"><img src="../Netflix_analysis/images/Netflix_dashboard3.png" width="300" alt="Netflix"></a> |
| **HR Analytics** | **AdventureWorks Sales** | **Netflix Analysis** |
| Текучесть персонала | Розничные продажи и дистрибуция | Анализ контента Netflix |

[← Назад к портфолио](../README_RU.md)
