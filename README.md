# Практическое задание с самопроверкой "Индексы"
## Задание 1
Получение процентного отношения общего размера всех индексов к общему размеру всех таблиц в учебной базе данных (**sakila**), используя системную таблицу *information_schema.TABLES*:

<img width="672" height="286" alt="изображение" src="https://github.com/user-attachments/assets/8f0cab04-cdef-49a8-970b-60958c00c758" />

## Задание 2
Замер **исходного** запроса (*до* оптимизации):

<img width="1565" height="883" alt="изображение" src="https://github.com/user-attachments/assets/97b890f2-b3c8-425c-94e9-7a7d865d752a" />


Замер **результирующего** запроса (*после* оптимизации):

<img width="1561" height="528" alt="изображение" src="https://github.com/user-attachments/assets/6a15dd5b-5b0d-4e7b-9ba8-ec66b4839baa" />

• Было: `cost=23.3e+6, actual time=4750..4750` (4.75 секунды)`, Inner hash join (no condition)` на 642 000 строк и полное сканирование `Table scan on p`. \n
• Стало: `cost=1618, actual time=5.32..5.38` (5.38 миллисекунды), точечный поиск `Index range scan on p using idx_payment_date` на 634 строки и быстрые соединения по первичным ключам `PRIMARY`.
