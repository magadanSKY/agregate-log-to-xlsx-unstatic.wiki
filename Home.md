Данный скрипт предназначен для агрегации access.log в формат .xlsx вида:  
![image](https://github.com/magadanSKY/log-to-xlsx-unstatic/assets/102679857/37254a4e-d6e5-463f-bfe3-3dee4dd520cc)

Скрипт построчно проверяет записи лога и группирует их по дням(Date) и часам(Hour). Повторяющиеся методы записываются в operation_counter, что позволяет увидеть, как много раз был вызван метод в определенный час и в определенный день.  

Пример:

![image](https://github.com/magadanSKY/log-to-xlsx-unstatic/assets/102679857/1ac4f401-73a4-44c4-9dc7-975b037eeb73)

На данном скриншоте мы видим, что операция /confirmation/sendByPhone выполнялась 19/Aug/2023 31 раз в промежуток с 00.00 по 00.59.
