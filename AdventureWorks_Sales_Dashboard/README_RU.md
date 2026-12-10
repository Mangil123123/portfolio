# 📈 AdventureWorks Sales Dashboard
##### [← Назад к портфолио](../README_RU.md) | [Switch to English](README.md) 

![AdventureWorks_Sales_Dashboard
](images/AdventureWorks_Sales_Dashboard.png)
Интерактивный дашборд в Power BI для анализа продаж на данных AdventureWorks (SQL Server).

**Контекст:** Коммерческому директору / менеджеру по продажам нужен единый обзор продаж: выручка, динамика, регионы, товары и клиенты на одном экране. Без него решения принимаются вслепую — упускаются просадки, а ресурсы тратятся на неприбыльные направления.

**🎯 Задача:** Построить дашборд продаж, отвечающий на ключевые вопросы бизнеса:
- Какая общая выручка и как она меняется по годам?
- Какие регионы приносят больше всего выручки?
- Какие товары / линейки лидируют по продажам?
- Кто ключевые клиенты?
- Какой средний чек и сколько клиентов?

**Бизнес-ценность:** Единый обзор продаж позволяет перераспределить усилия на прибыльные регионы и товары, вовремя заметить просадки и снизить зависимость от узкой группы клиентов.

## 🛠️ Инструменты
- Power BI Desktop
- Power Query
- SQL Server (источник данных)

## Данные и подключение
- Использовал учебную OLTP-базу **AdventureWorks** от Microsoft (SQL Server sample database).
- Период данных: 2011–2014.
- В отличие от «грязных» CSV, база AdventureWorks уже чистая (OLTP), поэтому основная работа — не очистка, а построение модели и связей между таблицами.

## Модель данных и связи
Загрузил связанные таблицы продаж и справочники и построил модель, где таблицы продаж (заказы и позиции) связаны со справочниками клиентов, товаров и регионов:

**Таблицы продаж:**
- `Sales.SalesOrderHeader` — заказы (дата, клиент, территория)
- `Sales.SalesOrderDetail` — позиции заказов (товар, количество, выручка `LineTotal`)

**Справочники:**
- `Sales.Customer` — клиенты
- `Sales.SalesTerritory` — торговые территории / регионы
- `Production.Product` — товары
- `Person` — имена клиентов

**Связи между таблицами:**
- `SalesOrderHeader[SalesOrderID]` ↔ `SalesOrderDetail[SalesOrderID]` — собрать выручку по заказам
- `SalesOrderDetail[ProductID]` ↔ `Product[ProductID]` — резать выручку по товарам
- `SalesOrderHeader[CustomerID]` ↔ `Customer[CustomerID]` — видеть, кто купил
- `Customer[PersonID]` ↔ `Person[BusinessEntityID]` — вывести имена клиентов
- справочник регионов `SalesTerritory` связан по `TerritoryID` (в AdventureWorks это поле есть и в заказах, и в клиентах) — резать выручку по регионам

Именно эти связи позволяют одному визуалу одновременно брать выручку из `SalesOrderDetail` и раскладывать её по регионам, товарам и клиентам из справочников.

## Метрики
Кастомные DAX-меры не писал — метрики собраны на встроенных агрегациях Power BI по полям модели. Ниже — что каждая карточка реально считает:

| Метрика на карточке | Поле | Агрегация | Что реально считает |
|---|---|---|---|
| Total Revenue | `SalesOrderDetail[LineTotal]` | Sum | общая выручка |
| Total Orders | `SalesOrderHeader[SalesOrderID]` | Count | число заказов |
| Avg Order Value | `SalesOrderDetail[LineTotal]` | Average | средняя сумма **строки позиции**, не заказа |
| Total Customers | `Customer[CustomerID]` | Count | число записей в справочнике клиентов |

## Визуализации
- **KPI-карточки** — ключевые метрики сверху (Total Revenue, Total Orders, Avg Order Value, Total Customers)
- **Column chart** — динамика выручки по годам (Revenue by Year): ось — год из `OrderDate`, значения — Sum of `LineTotal`
- **Donut chart** — выручка по регионам (Revenue by Region): `SalesTerritory[Name]`
- **Bar chart** — выручка по клиентам (Revenue by Customer): `Person[FirstName]`
- **Table** — топ товаров по выручке (Top Products by Revenue): `Product[Name]`

## Дизайн
- Тёмная профессиональная тема
- KPI сверху для быстрого обзора
- Структура «сверху вниз»: от общих цифр к деталям
- Англоязычные бизнес-названия метрик вместо технических имён полей

## Навыки
- Подключение к SQL Server
- Моделирование данных: построение связей между факт-таблицами и справочниками (схема «звезда»)
- Построение метрик на встроенных агрегациях Power BI (Sum, Count, Average)
- Дизайн дашбордов и UX
- Бизнес-аналитика и выявление инсайтов
- Работа с OLTP-схемой (много связанных таблиц)

## 💡 Ключевые инсайты
- **Общий объём:** выручка $109.85M · 31.5K заказов · средний чек $905 · 19.8K клиентов
- **Динамика:** пик продаж в 2013, провал в 2014. Важно: провал 2014 — не реальный спад, а неполный год (данные в AdventureWorks идут только по 30 июня 2014).
- **Концентрация по регионам:** Southwest даёт ~22% выручки — заметная зависимость от одного рынка.
- **Топ товаров:** выручка держится на линейке Mountain-200.
- **Клиенты:** выручка сконцентрирована в узкой группе клиентов.

## 📂 Датасет
Это учебный проект на публичной базе Microsoft, но задача сформулирована как от реального бизнеса.

**Источник:** [AdventureWorks Sales Dashboard](https://github.com/Microsoft/sql-server-samples/releases/#release-adventureworks) SQL Server sample database.

**Затрачено времени:** 5 дней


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
| <a href="../Airbnb_NYC/README_RU.md"><img src="../Airbnb_NYC/images/Airbnb_NYC.png" width="300" alt="Airbnb"></a> | <a href="../HR_Employee_Attrition/README_RU.md"><img src="../HR_Employee_Attrition/images/HR_dashboard.png" width="300" alt="HR"></a> | <a href="../Netflix_analysis/README_RU.md"><img src="../Netflix_analysis/images/Netflix_dashboard3.png" width="300" alt="Netflix"></a> |
| **Airbnb NYC** | **HR Analytics** | **Netflix Analysis** |
| Рынок аренды | Текучесть персонала | Анализ контента Netflix |

[← Назад к портфолио](../README_RU.md)
