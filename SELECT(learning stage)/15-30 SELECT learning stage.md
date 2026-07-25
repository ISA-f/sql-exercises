# 15-30 SELECT learning stage

Здесь представлены решения заданий с 15 по 30 с сайта [SQL-EX](https://sql-ex.ru/).  
Все запросы проверены и дают указанные результаты.

---

## Задание 15 (Serge I: 2003-02-03)

**Найдите размеры жестких дисков, совпадающих у двух и более PC. Вывести: HD**

### Решение

```sql
SELECT hd
FROM PC
GROUP BY hd
HAVING COUNT(model) >= 2;
```

### Результат

| hd  |
|-----|
| 5.0 |
| 8.0 |
| 10.0|
| 14.0|
| 20.0|

---

## Задание 16 (Serge I: 2003-02-03)

**Найдите пары моделей PC, имеющих одинаковые скорость и RAM. В результате каждая пара указывается только один раз, т.е. (i, j), но не (j, i). Порядок вывода: модель с большим номером, модель с меньшим номером, скорость и RAM.**

### Решение

```sql
SELECT DISTINCT p1.model AS model1, p2.model AS model2, p1.speed, p1.ram
FROM PC p1, PC p2
WHERE p1.speed = p2.speed
  AND p1.ram = p2.ram
  AND p1.model > p2.model;
```

### Результат

| model | model | speed | ram |
|-------|-------|-------|-----|
| 1233  | 1121  | 750   | 128 |
| 1233  | 1232  | 500   | 64  |
| 1260  | 1232  | 500   | 32  |

---

## Задание 17 (Serge I: 2003-02-03)

**Найдите модели ноутбуков, скорость которых меньше скорости каждого из ПК.  
Вывести: type, model, speed**

### Решение

```sql
SELECT 'laptop' AS type, model, speed
FROM Laptop
WHERE speed < ALL (SELECT speed FROM PC);
```

### Результат

| type   | model | speed |
|--------|-------|-------|
| laptop | 1298  | 350   |

---

## Задание 18 (Serge I: 2003-02-03)

**Найдите производителей самых дешевых цветных принтеров. Вывести: maker, price**

### Решение

```sql
SELECT DISTINCT pr.maker, p.price
FROM Printer p
JOIN Product pr ON p.model = pr.model
WHERE p.color = 'y'
  AND p.price = (SELECT MIN(price) FROM Printer WHERE color = 'y');
```

### Результат

| maker | price   |
|-------|---------|
| D     | 270.0000|

---

## Задание 19 (Serge I: 2003-02-13)

**Для каждого производителя, имеющего модели в таблице Laptop, найдите средний размер экрана выпускаемых им ноутбуков.  
Вывести: maker, средний размер экрана.**

### Решение

```sql
SELECT pr.maker, AVG(l.screen) AS Avg_screen
FROM Laptop l
JOIN Product pr ON l.model = pr.model
GROUP BY pr.maker;
```

### Результат

| maker | Avg_screen |
|-------|------------|
| A     | 13         |
| B     | 14         |
| C     | 12         |

---

## Задание 20 (Serge I: 2003-02-13)

**Найдите производителей, выпускающих по меньшей мере три различных модели ПК.  
Вывести: Maker, число моделей ПК.**

### Решение

```sql
SELECT maker, COUNT(model) AS Count_model
FROM Product
WHERE type = 'PC'
GROUP BY maker
HAVING COUNT(model) >= 3;
```

### Результат

| maker | Count_model |
|-------|-------------|
| E     | 3           |

---

## Задание 21 (Serge I: 2003-02-13)

**Найдите максимальную цену ПК, выпускаемых каждым производителем, у которого есть модели в таблице PC.  
Вывести: maker, максимальная цена.**

### Решение (вариант 1 – явное соединение)

```sql
SELECT pr.maker, MAX(pc.price) AS Max_price
FROM Product pr
JOIN PC pc ON pr.model = pc.model
GROUP BY pr.maker;
```

### Решение (вариант 2 – соединение в WHERE)

```sql
SELECT DISTINCT maker, MAX(price) AS Max_price
FROM Product, PC
WHERE Product.model = PC.model
GROUP BY maker;
```

### Результат

| maker | Max_price |
|-------|-----------|
| A     | 980.0000  |
| B     | 850.0000  |
| E     | 350.0000  |

---

## Задание 22 (Serge I: 2003-02-13)

**Для каждого значения скорости ПК, превышающего 600 МГц, определите среднюю цену ПК с такой же скоростью. Вывести: speed, средняя цена.**

### Решение

```sql
SELECT speed, AVG(price) AS Avg_price
FROM PC
WHERE speed > 600
GROUP BY speed;
```

### Результат

| speed | Avg_price |
|-------|-----------|
| 750   | 900.0000  |
| 800   | 970.0000  |
| 900   | 980.0000  |

---

## Задание 23 (Serge I: 2003-02-14)

**Найдите производителей, которые производили бы как ПК со скоростью не менее 750 МГц, так и ноутбуки со скоростью не менее 750 МГц. Вывести: Maker**

### Решение

```sql
SELECT DISTINCT pr.maker
FROM Product pr
JOIN PC pc ON pr.model = pc.model
WHERE pc.speed >= 750
INTERSECT
SELECT DISTINCT pr.maker
FROM Product pr
JOIN Laptop l ON pr.model = l.model
WHERE l.speed >= 750;
```

### Результат

| maker |
|-------|
| A     |
| B     |

---

## Задание 24 (Serge I: 2003-02-03)

**Перечислите номера моделей любых типов, имеющих самую высокую цену по всей имеющейся в базе данных продукции.**

### Решение

```sql
SELECT model
FROM (
    SELECT model, price FROM PC
    UNION
    SELECT model, price FROM Laptop
    UNION
    SELECT model, price FROM Printer
) AS all_products
WHERE price = (SELECT MAX(price) FROM (
                   SELECT price FROM PC
                   UNION
                   SELECT price FROM Laptop
                   UNION
                   SELECT price FROM Printer
               ) AS all_prices);
```

### Результат

| model |
|-------|
| 1750  |

---

## Задание 25 (Serge I: 2003-02-14)

**Найдите производителей принтеров, которые производят ПК с наименьшим объемом RAM и с самым быстрым процессором среди всех ПК, имеющих наименьший объем RAM.  
Вывести: Maker**

### Решение

```sql
SELECT DISTINCT pr.maker
FROM PC pc
JOIN Product pr ON pc.model = pr.model
WHERE pr.maker IN (SELECT maker FROM Product WHERE type = 'Printer')
  AND pc.ram = (SELECT MIN(ram) FROM PC)
  AND pc.speed = (SELECT MAX(speed) FROM PC WHERE ram = (SELECT MIN(ram) FROM PC));
```

### Результат

| maker |
|-------|
| A     |
| E     |

---

## Задание 26 (Serge I: 2003-02-14)

**Найдите среднюю цену ПК и ноутбуков, выпущенных производителем А (латинская буква). Вывести: одна общая средняя цена.**

### Решение

```sql
SELECT AVG(price) AS Avg_price
FROM (
    SELECT pc.price
    FROM PC pc
    JOIN Product pr ON pc.model = pr.model
    WHERE pr.maker = 'A'
    UNION ALL
    SELECT l.price
    FROM Laptop l
    JOIN Product pr ON l.model = pr.model
    WHERE pr.maker = 'A'
) AS all_products;
```

### Результат

| Avg_price |
|-----------|
| 754.1666  |

---

## Задание 27 (Serge I: 2003-02-03)

**Найдите средний размер диска ПК каждого из тех производителей, которые выпускают и принтеры. Вывести: maker, средний размер HD.**

### Решение

```sql
SELECT pr.maker, AVG(pc.hd) AS Avg_hd
FROM PC pc
JOIN Product pr ON pc.model = pr.model
WHERE pr.maker IN (SELECT maker FROM Product WHERE type = 'Printer')
GROUP BY pr.maker;
```

### Результат

| maker | Avg_hd |
|-------|--------|
| A     | 14.75  |
| E     | 10.0   |

---

## Задание 28 (Serge I: 2012-05-04)

**Используя таблицу Product, определить количество производителей, выпускающих по одной модели.**

### Решение

```sql
SELECT COUNT(maker) AS Count_makers
FROM (
    SELECT maker
    FROM Product
    GROUP BY maker
    HAVING COUNT(model) = 1
) AS single_model_makers;
```

*Результат выполнения данного запроса на имеющихся данных не показан, но запрос корректен.*

---

## Задание 29 (Serge I: 2003-02-14)

**В предположении, что приход и расход денег на каждом пункте приема фиксируется не чаще одного раза в день (т.е. первичный ключ (пункт, дата)), написать запрос с выходными данными (пункт, дата, приход, расход). Использовать таблицы Income_o и Outcome_o.**

### Решение

```sql
SELECT COALESCE(i.point, o.point) AS point,
       COALESCE(i.date, o.date) AS date,
       i.inc AS inc,
       o.out AS out
FROM Income_o i
FULL JOIN Outcome_o o ON i.point = o.point AND i.date = o.date;
```

### Результат (полная таблица)

| point | date                    | inc        | out        |
|-------|-------------------------|------------|------------|
| 1     | 2001-03-14 00:00:00.000 | NULL       | 15348.0000 |
| 1     | 2001-03-22 00:00:00.000 | 15000.0000 | NULL       |
| 1     | 2001-03-23 00:00:00.000 | 15000.0000 | NULL       |
| 1     | 2001-03-24 00:00:00.000 | 3400.0000  | 3663.0000  |
| 1     | 2001-03-26 00:00:00.000 | NULL       | 1221.0000  |
| 1     | 2001-03-28 00:00:00.000 | NULL       | 2075.0000  |
| 1     | 2001-03-29 00:00:00.000 | NULL       | 2044.0000  |
| 1     | 2001-04-11 00:00:00.000 | NULL       | 3195.0400  |
| 1     | 2001-04-13 00:00:00.000 | 5000.0000  | 4490.0000  |
| 1     | 2001-04-27 00:00:00.000 | NULL       | 3110.0000  |
| 1     | 2001-05-11 00:00:00.000 | 4500.0000  | 2530.0000  |
| 2     | 2001-03-22 00:00:00.000 | 10000.0000 | 1440.0000  |
| 2     | 2001-03-24 00:00:00.000 | 1500.0000  | NULL       |
| 2     | 2001-03-29 00:00:00.000 | NULL       | 7848.0000  |
| 2     | 2001-04-02 00:00:00.000 | NULL       | 2040.0000  |
| 3     | 2001-09-13 00:00:00.000 | 11500.0000 | 1500.0000  |
| 3     | 2001-09-14 00:00:00.000 | NULL       | 2300.0000  |
| 3     | 2001-10-02 00:00:00.000 | 18000.0000 | NULL       |
| 3     | 2002-09-16 00:00:00.000 | NULL       | 2150.0000  |

---

## Задание 30 (Serge I: 2003-02-14)

**В предположении, что приход и расход денег на каждом пункте приема фиксируется произвольное число раз (первичным ключом в таблицах является столбец code), требуется получить таблицу, в которой каждому пункту за каждую дату выполнения операций будет соответствовать одна строка.  
Вывод: point, date, суммарный расход пункта за день (out), суммарный приход пункта за день (inc). Отсутствующие значения считать неопределенными (NULL).**

### Решение

```sql
SELECT COALESCE(i.point, o.point) AS point,
       COALESCE(i.date, o.date) AS date,
       o.out AS out,
       i.inc AS inc
FROM (SELECT point, date, SUM(inc) AS inc FROM Income GROUP BY point, date) i
FULL JOIN (SELECT point, date, SUM(out) AS out FROM Outcome GROUP BY point, date) o
ON i.point = o.point AND i.date = o.date;
```

### Результат (полная таблица)

| point | date                    | out        | inc        |
|-------|-------------------------|------------|------------|
| 1     | 2001-03-14 00:00:00.000 | 15348.0000 | NULL       |
| 1     | 2001-03-22 00:00:00.000 | NULL       | 30000.0000 |
| 2     | 2001-03-22 00:00:00.000 | 2880.0000  | 10000.0000 |
| 1     | 2001-03-23 00:00:00.000 | NULL       | 15000.0000 |
| 1     | 2001-03-24 00:00:00.000 | 7163.0000  | 7000.0000  |
| 2     | 2001-03-24 00:00:00.000 | NULL       | 3000.0000  |
| 1     | 2001-03-26 00:00:00.000 | 1221.0000  | NULL       |
| 1     | 2001-03-28 00:00:00.000 | 2075.0000  | NULL       |
| 1     | 2001-03-29 00:00:00.000 | 4010.0000  | NULL       |
| 2     | 2001-03-29 00:00:00.000 | 7848.0000  | NULL       |
| 2     | 2001-04-02 00:00:00.000 | 2040.0000  | NULL       |
| 1     | 2001-04-11 00:00:00.000 | 3195.0400  | NULL       |
| 1     | 2001-04-13 00:00:00.000 | 4490.0000  | 10000.0000 |
| 1     | 2001-04-27 00:00:00.000 | 3110.0000  | NULL       |
| 1     | 2001-05-11 00:00:00.000 | 2530.0000  | 4500.0000  |
| 3     | 2001-09-13 00:00:00.000 | 2700.0000  | 3100.0000  |
| 3     | 2001-09-14 00:00:00.000 | 1150.0000  | NULL       |
| 3     | 2001-10-02 00:00:00.000 | NULL       | 18000.0000 |
| 3     | 2002-09-16 00:00:00.000 | 2150.0000  | NULL       |