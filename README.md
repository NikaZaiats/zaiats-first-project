# Соціально-економічний розвиток країн світу (2015–2023)

Аналітичний проєкт для дослідження макроекономічних показників країн світу (ВВП на душу населення, рівень безробіття та чисельність населення) за період **2015–2023 років** на основі відкритих даних Світового банку (World Bank).

Проєкт включає повний цикл обробки даних (ETL), побудову моделі даних за схемою «зірка» (Star Schema), розрахунок аналітичних метрик у Python та інтерактивний автономний HTML-дашборд [![Превʼю дашборду](assets:dashboard-preview.png)](assets:dashboard-preview.png).

---

## 📁 Структура проєкту

```text
global-socio-economic-development/
├── data/
│   ├── raw/                          # Початкові Excel-файли World Bank (.xls)
│   └── processed/                    # Очищені таблиці для аналізу та BI
│       ├── DimCountry.csv          # Довідник країн (ISO alpha-3 коди та назви)
│       ├── DimDate.csv             # Довідник дат (роки та десятиліття)
│       └── FactDevelopment.csv     # Таблиця фактів з розрахованими категоріями
├── notebooks/
│   └── Social_Economic_Development.ipynb   # Очищення, трансформація даних та візуалізації
├── dashboards/
│   └── dashboard.html            # Інтерактивний дашборд (Plotly.js)
└── README.md
```
## 📊 Джерела даних
У роботі використано три офіційні набори даних World Bank:

GDP per capita (current US$) — NY.GDP.PCAP.CD (ВВП на душу населення у поточних доларах США).

Unemployment, total (% of total labor force) — SL.UEM.TOTL.ZS (загальний рівень безробіття).

Population, total — SP.POP.TOTL (загальна чисельність населення).

## ⚙️ Етапи обробки даних (ETL)
У ноутбуці notebooks/data_analysis_and_etl.ipynb реалізовано:

Трансформація (Unpivot): переведення таблиць із широкого формату (роки у стовпцях) у довгий формат (melt) для періоду 2015–2023 рр.

Очищення типів даних: видалення розділювачів тисяч і конвертація показників у числові типи.

Об'єднання: зведення трьох індикаторів в єдину таблицю (outer merge за країною, кодом і роком).

Фільтрація агрегатів: за допомогою бібліотеки pycountry (з урахуванням коду XKX для Косова) відібрано 216 країн і територій (1 944 рядки) та виключено 50 регіональних/економічних агрегатів (наприклад, World, Arab World, Sub-Saharan Africa).

## 🗄️ Модель даних (Star Schema)
Для зручної аналітики та подальшої інтеграції в BI-системи сформовано три таблиці:

DimCountry_2.csv — Country Code (PK), Country Name.

DimDate_2.csv — Year (PK), YearStart, Decade.

FactDevelopment_2.csv — основні показники та додаткові обчислювані поля:

GDP_per_capita, Unemployment_Rate, Population

GDP_Category (Low: < $5 000, Medium: $5 000–$20 000, High: ≥ $20 000, No data)

Unemployment_Category (Low: < 5%, Medium: 5–10%, High: ≥ 10%, No data)

Estimated_GDP_USD (GDP_per_capita × Population)

## 📈 Інтерактивний дашборд
Файл dashboards/dashboard (3).html — це повністю автономний веб-дашборд на базі Plotly.js, який не потребує запуску сервера.

Можливості дашборду:

Мультивибір країн для порівняння та слайдер вибору року (2015–2023).

KPI-картки: Average GDP per capita, Total GDP (estimated), Average Unemployment.

Візуалізації: лінійний графік динаміки, стовпчикова діаграма та кільцева діаграма (donut chart).

Як відкрити: просто двічі клікніть на файл dashboards/dashboard (3).html, і він відкриється у вашому браузері.

## 🛠️ Технології та бібліотеки
Python 3: pandas, numpy, pycountry, xlrd

Візуалізація: plotly, matplotlib, ipywidgets

Web-дашборд: HTML5, CSS3, JavaScript (Plotly.js 2.35.2)

## Встановлення залежностей (для запуску ноутбука)
pip install pandas numpy pycountry xlrd plotly matplotlib ipywidgets
