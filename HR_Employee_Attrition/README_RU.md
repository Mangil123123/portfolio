# 👥 HR Analytics Dashboard
##### [← Назад к портфолио](../README_RU.md) | [Switch to English](README.md) 

![HR Dashboard](images/HR_dashboard.png)

## 🇷🇺 О проекте

Интерактивный дашборд Power BI для анализа текучести кадров (employee attrition).

## 🎯 Бизнес-задача

**Контекст задачи:** Замена одного сотрудника стоит компании 50-200% его годовой зарплаты. Высокая текучесть кадров ведёт к миллионным потерям.

**Задача:** Провести диагностический анализ увольнений для выявления факторов риска:
- Какие сотрудники уходят чаще всего?
- В каких отделах самая высокая текучесть?
- Какие факторы (зарплата, переработки, стаж) влияют на увольнения?
- Кто находится в группе риска прямо сейчас?


**Ценность для бизнеса:** Снижение текучести на 10% экономит миллионы долларов.

## 🛠️ Инструменты
- Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query (очистка и трансформация данных)
- CSV (источник данных)

## Что я сделал

### 1. Подготовка данных
- Импортировал HR Analytics датасет (~1,470 сотрудников, 35 полей)
- Очистил данные в Power Query: проверил типы данных, удалил ошибки
- Создал вычисляемые столбцы:
  - `Age Group` (18-25, 26-35, 36-45, 46-55, 55+)
  - `Salary Band` (Low, Medium, High, Very High)

### 2. Меры на DAX

**Total Employees**

<img src="images/Total_Employees.png" alt="Total_Employees" width="230">

Мера:
```
Total Employees = COUNTROWS('HR')
```
**Employees Left**

<img src="images/Employees_Left.png" alt="Employees_Left:" width="230">

Мера:
```
Employees Left = 
CALCULATE(
    COUNTROWS('HR'),
    'HR'[Attrition] = "Yes"
)
```
**Attrition Rate %**

<img src="images/Attrition_Rate_Percent.png" alt="Attrition_Rate_%:" width="230">

Мера:
```
Attrition Rate % = 
DIVIDE(
    [Employees Left],
    [Total Employees],
    0
)
```
**Avg Salary**

<img src="images/Avg_Salary.png" alt="Avg_Salary*:" width="230">

Мера:
```
Avg Salary = AVERAGE('HR'[MonthlyIncome])
```
**Avg Age**

<img src="images/Avg_Age.png" alt="Avg_Age*:" width="230">

Мера:
```
Avg Age = AVERAGE('HR'[Age])
```

### 3. Визуализация
- **KPI карточки** — ключевые метрики сверху
- **Гистограмма** — текучесть по отделам
- **Гистограмма** — текучесть по стажу работы
- **Круговая диаграмма** — распределение по полу

### 4. Дизайн
- KPI сверху для быстрого обзора
- Структура «сверху вниз»: от общих цифр к деталям
- Интерактивные фильтры (Department, OverTime)

## Навыки, которые я применил

- Работа с Power Query (очистка, трансформация, создание и тд.)
- Написание мер на DAX (CALCULATE, DIVIDE, COUNTROWS, AVERAGE)
- Визуальный дизайн дашбордов
- Бизнес-аналитика и выявление инсайтов
- Работа с CSV данными

## 📈 Ключевые инсайты
- **Текучесть:** 16.12% (237 сотрудников)
- **Всего сотрудников:** 1,470
- **Средний возраст:** 36.9 лет
- **Средняя зарплата:** ~$6,500/месяц
- **Проблемные отделы:** Sales, Human Resources
- **Риск:** Сотрудники уходят чаще в первые 1-2 года

## 💡 Рекомендации
1. Улучшить введение в должность для новых сотрудников
2. Аудит отделов **Sales** и **HR**
3. Контроль переработок
4. Конкурентная зарплата

## 📂 Датасет
Это учебный проект на публичном датасете,
но я формулировал задачу так, как если бы её поставил реальный бизнес

**Источник:** [HR Employee Attrition на Kaggle](https://www.kaggle.com/datasets/saurabhbadole/hr-employee-attrition)

**Время работы:** 2 дня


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
| <a href="../Airbnb_NYC/README_RU.md"><img src="../Airbnb_NYC/images/Airbnb_NYC.png" width="300" alt="Airbnb"></a> | <a href="../AdventureWorks_Sales_Dashboard/README_RU.md"><img src="../AdventureWorks_Sales_Dashboard/images/AdventureWorks_Sales_Dashboard.png" width="300" alt="AdventureWorks"></a> | <a href="../Netflix_analysis/README_RU.md"><img src="../Netflix_analysis/images/Netflix_dashboard3.png" width="300" alt="Netflix"></a> |
| **Airbnb NYC** | **AdventureWorks Sales** | **Netflix Analysis** |
| Рынок аренды | Розничные продажи и дистрибуция | Анализ контента Netflix |

[← Назад к портфолио](../README_RU.md)
