# Credit Risk Analysis

## 🎯 Цель проекта
Анализировать данные о клиентах и кредитах, выявить факторы риска дефолта и построить интерактивный дашборд в Power BI.

## 📊 Данные
- Источник: Kaggle / учебный датасет credit_risk_dataset
- Размер: ~32 500 строк, 12 признаков
- Основные признаки:
  - `person_age`, `person_income`, `person_emp_length`
  - `loan_amnt`, `loan_int_rate`, `loan_grade`, `loan_intent`
  - `person_home_ownership`
  - `cb_person_default_on_file` (целевая переменная)

## 🔎 Этапы работы
1. **Очистка данных (Python, pandas)**  
   - удалены выбросы по возрасту (>90 лет)  
   - логарифмирование дохода для устойчивости распределения  
   - заполнение пропусков медианой (`loan_int_rate`, `person_emp_length`)  
2. **EDA (exploratory data analysis)**  
   - гистограммы, boxplot  
   - сравнение дефолтных и недефолтных клиентов  
   - корреляционная матрица и heatmap  
3. **Бизнес-аналитика в Power BI**  
   - KPI: количество клиентов, % дефолтов, средний доход, средний кредит  
   - Портрет клиента: возраст, доход, жильё  
   - Кредитные характеристики: цели кредита, кредитный рейтинг

## 📈 Результаты
- Дефолты чаще встречаются у клиентов с низким доходом и арендой жилья.  
- Риск дефолта возрастает от `loan_grade A` к `loan_grade G`.  
- Определены «опасные сегменты» (низкий доход + grade F/G).  

## 🛠️ Используемые технологии
- Python (pandas, matplotlib, seaborn)  
- Power BI (DAX, slicers, dashboard design)  
- GitHub (документация и публикация проекта)

## 📷 Визуализации
<img width="1334" height="756" alt="image" src="https://github.com/user-attachments/assets/1d788fda-e2ef-4ba3-ba29-cedc0b6cfd15" />
<img width="1334" height="756" alt="image" src="https://github.com/user-attachments/assets/06493ced-9489-45c1-ba28-ba7af7170358" />



---
