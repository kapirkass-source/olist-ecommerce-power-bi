# Olist E-commerce Analysis | Анализ электронной коммерции

[English](#english) · [Русский](#русский)

## English

### Project overview
An interactive Power BI report exploring the Brazilian Olist marketplace across four business areas: sales, logistics, payments and customer feedback. Developed during the IT Career Hub Data Analytics training program.

**Tools:** Power BI Desktop, Power Query, DAX, CSV.

### 1. Sales Analysis
![Sales dashboard](olist_screenshots/olist_screenshot_1.png)

Sales and revenue KPIs, average check, active customers, regional and product category rankings, order status and previous-period comparisons with a dynamic metric selector.

### 2. Logistics Analysis
![Logistics dashboard](olist_screenshots/olist_screenshot_2.png)

Delivery performance, processing and carrier time, freight costs, geographic distribution and regional delivery duration.

### 3. Payments Analysis
![Payments dashboard](olist_screenshots/olist_screenshot_3.png)

Payment methods, total and net payments, average payment amounts and purchase behavior by installment group.

### 4. Feedback Analysis
![Feedback dashboard](olist_screenshots/olist_screenshot_4.png)

Review scores, comment types, delivery-delay groups and product category ratings.

### Key findings
The following figures reflect the 2018 selection in the report.

| Metric | Reported value |
|---|---:|
| Sales | R$ 8.64M |
| Revenue | R$ 8.86M |
| Average check | R$ 160.34 |
| On-time delivery rate | 89.73% |
| Average full delivery cycle | 12.06 days |
| Total payments | R$ 8.70M |
| Average review score | 4.09 / 5 |
| Five-star reviews | 58.21% |
| Negative reviews | 14.79% |

- São Paulo leads customer-state sales at approximately R$ 3.4M; health and beauty leads product categories at R$ 0.89M.
- Carrier time represents approximately nine of the twelve days in the displayed delivery cycle.
- Credit cards account for 78.81% of payment value, making payment reliability an important operational priority.
- Orders delivered four or more days late have an average review score of 1.8 versus 4.3 for early deliveries. This is a descriptive association, not proof of causation.
- Lower-rated reviews are more frequently accompanied by comments, suggesting an opportunity to investigate customer complaints.

### Data model
![Data model](olist_screenshots/olist_screenshot_data_model.png)

The relational model connects Orders, Order_Items, Customers, Sellers, Products, Payments, Reviews and Calendar, with auxiliary tables for installment groups, metric selection, delivery stages and order status. Dedicated DAX measure tables organize calculations by analytical area. Active and inactive relationships support multiple date contexts.

### Files and instructions
- [Power BI report](project.pbix)
- [Eight source CSV files](data_olist/)
- [Dashboard screenshots](olist_screenshots/)

Download the PBIX file and open it in Power BI Desktop. For data refresh, download the source CSV files and update Power Query paths if necessary. Map visuals may require enabling them in security settings.

Source datasets were supplied by IT Career Hub for training; publication was authorized by the school.

**Validation note:** Findings are based on dashboard screenshots, not an independent audit of DAX calculations. The displayed conversion exceeds 100% and requires validation of its definition, date context and denominator. It is excluded from the business conclusions.

---

## Русский

### О проекте
Интерактивный отчёт Power BI для комплексного анализа бразильского маркетплейса Olist по четырём направлениям: продажи, логистика, платежи и клиентский опыт. Проект выполнен в рамках обучения аналитике данных в IT Career Hub.

**Инструменты:** Power BI Desktop, Power Query, DAX, CSV.

### Страницы отчёта
- [Sales Analysis](olist_screenshots/olist_screenshot_1.png) — продажи, выручка, средний чек, активные клиенты, анализ регионов и товарных категорий, статусы заказов и сравнение с предыдущим периодом.
- [Logistics Analysis](olist_screenshots/olist_screenshot_2.png) — своевременность доставки, этапы обработки и перевозки, стоимость доставки, географический анализ.
- [Payments Analysis](olist_screenshots/olist_screenshot_3.png) — способы оплаты, общая и чистая сумма платежей, средний платёж, анализ рассрочки.
- [Feedback Analysis](olist_screenshots/olist_screenshot_4.png) — оценки, типы комментариев, связь сроков доставки с оценками и рейтинг товарных категорий.

### Основные результаты
Показатели отчёта при выборе 2018 года:

| Показатель | Значение |
|---|---:|
| Продажи | 8,64 млн R$ |
| Выручка | 8,86 млн R$ |
| Средний чек | 160,34 R$ |
| Своевременная доставка | 89,73% |
| Средний полный цикл доставки | 12,06 дня |
| Общая сумма платежей | 8,70 млн R$ |
| Средняя оценка | 4,09 из 5 |
| Доля оценок 5 | 58,21% |
| Доля негативных отзывов | 14,79% |

- Штат Сан-Паулу лидирует по продажам (около 3,4 млн R$), а среди товарных категорий лидирует health_beauty (0,89 млн R$).
- На перевозку приходится около девяти из двенадцати дней полного цикла доставки.
- Кредитные карты формируют 78,81% суммы платежей.
- При задержке доставки на четыре дня и более средняя оценка составляет 1,8 против 4,3 при досрочной доставке. Это наблюдаемая связь, а не доказанная причинность.
- Низкие оценки чаще сопровождаются комментариями, что создаёт возможность для дополнительного исследования жалоб клиентов.

### Модель данных
[Посмотреть модель данных](olist_screenshots/olist_screenshot_data_model.png)

Реляционная модель объединяет Orders, Order_Items, Customers, Sellers, Products, Payments, Reviews и Calendar. Использованы вспомогательные таблицы групп рассрочки, переключения показателей, этапов доставки и статусов заказов, отдельные таблицы DAX-мер, активные и неактивные связи для работы с различными датами.

### Файлы и запуск
- [Отчёт Power BI](project.pbix)
- [Восемь исходных CSV-файлов](data_olist/)
- [Скриншоты](olist_screenshots/)

Скачайте PBIX и откройте его в Power BI Desktop. Для обновления данных скачайте CSV-файлы и при необходимости измените пути к источникам в Power Query. Для отображения карт может потребоваться разрешить их в настройках безопасности.

Исходные данные предоставлены IT Career Hub в рамках обучения. Публикация разрешена школой.

**Примечание о проверке:** выводы основаны на скриншотах отчёта, независимый аудит DAX-расчётов не проводился. Показатель конверсии превышает 100% и требует проверки определения, контекста дат и знаменателя; он исключён из бизнес-выводов.
