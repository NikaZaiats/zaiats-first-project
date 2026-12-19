# zaiats-first-project
Соціально-економічний розвиток країн світу у 2015–2023 роках
global-socio-economic-development/
├── data/
│   ├── raw/                          # (опційно) початкові файли World Bank (.xls)
│   │   ├── API_NY.GDP.PCAP.CD_DS2_en_excel_v2_2403.xls
│   │   ├── API_SL.UEM.TOTL.ZS_DS2_en_excel_v2_11331.xls
│   │   └── API_SP.POP.TOTL_DS2_en_excel_v2_11291.xls
│   └── processed/                    # очищені таблиці моделі "зірка"
│       ├── DimCountry_2.csv
│       ├── DimDate_2.csv
│       └── FactDevelopment_2.csv
├── notebooks/
│   └── data_analysis_and_etl.ipynb   # ваш поточний Jupyter/Colab ноутбук
├── dashboards/
│   └── dashboard (3).html            # автономний інтерактивний HTML-дашборд
└── README.md
