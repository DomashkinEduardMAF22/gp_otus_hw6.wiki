Welcome to the gp_otus_hw6 wiki!
Создал таблицу для проверки падения сегмента
``create table t1(id int8, varchar(100)) distributed by (id);``

``insert into t1 (select s, s::varchar from generate_series(1, 100) s)``;


Конфигурация сегментов
<img width="1160" height="226" alt="image" src="https://github.com/user-attachments/assets/c5ed4974-eb24-441e-bcb3-3e4dcdd3c452" />
