# 1-14 SELECT learning stage

Здесь представлены решения первых четырнадцати заданий с сайта [SQL-EX](https://sql-ex.ru/)

---

## Задание 1 (Serge I: 2002-09-30)

**Найдите номер модели, скорость и размер жесткого диска для всех ПК стоимостью менее 500 дол. Вывести: model, speed и hd**

### Решение

```sql
SELECT model, speed, hd
FROM PC
WHERE price < 500;
```

### Результат

| model | speed | hd   |
|-------|-------|------|
| 1232  | 500   | 10.0 |
| 1232  | 450   | 8.0  |
| 1232  | 450   | 10.0 |
| 1260  | 500   | 10.0 |

---

## Задание 2 (Serge I: 2002-09-21)

**Найдите производителей принтеров. Вывести: maker**

### Решение

```sql
SELECT DISTINCT maker
FROM Product
WHERE type = 'Printer';
```

### Результат

| maker |
|-------|
| A     |
| D     |
| E     |

---

## Задание 3 (Serge I: 2002-09-30)

**Найдите номер модели, объем памяти и размеры экранов ноутбуков, цена которых превышает 1000 дол.**

### Решение

```sql
SELECT model, ram, screen
FROM Laptop
WHERE price > 1000;
```

### Результат

| model | ram | screen |
|-------|-----|--------|
| 1750  | 128 | 14     |
| 1298  | 64  | 15     |
| 1752  | 128 | 14     |

---

## Задание 4 (Serge I: 2002-09-21)

**Найдите все записи таблицы Printer для цветных принтеров.**

### Решение

```sql
SELECT *
FROM Printer
WHERE color = 'y';
```

### Результат

| code | model | color | type | price   |
|------|-------|-------|------|---------|
| 3    | 1434  | y     | Jet  | 290.000 |
| 2    | 1433  | y     | Jet  | 270.000 |

---

## Задание 5 (Serge I: 2002-09-30)

**Найдите номер модели, скорость и размер жесткого диска ПК, имеющих 12x или 24x CD и цену менее 600 дол.**

### Решение

```sql
SELECT model, speed, hd
FROM PC
WHERE (cd = '12x' OR cd = '24x')
  AND price < 600;
```

### Результат

| model | speed | hd   |
|-------|-------|------|
| 1232  | 500   | 10.0 |
| 1232  | 450   | 8.0  |
| 1232  | 450   | 10.0 |
| 1260  | 500   | 10.0 |

---

## Задание 6 (Serge I: 2002-10-28)

**Для каждого производителя, выпускающего ноутбуки с объёмом жесткого диска не менее 10 Гбайт, найти скорости таких ноутбуков. Вывод: производитель, скорость.**

### Решение

```sql
SELECT DISTINCT pr.maker, l.speed
FROM Product pr
JOIN Laptop l ON pr.model = l.model
WHERE l.hd >= 10;
```

### Результат

| maker | speed |
|-------|-------|
| A     | 450   |
| A     | 600   |
| A     | 750   |
| B     | 750   |

---

## Задание 7 (Serge I: 2002-11-02)

**Найдите номера моделей и цены всех имеющихся в продаже продуктов (любого типа) производителя B (латинская буква).**

### Решение

```sql
SELECT DISTINCT pc.model, pc.price
FROM pc
JOIN product ON product.model = pc.model
WHERE product.maker = 'B'

UNION

SELECT DISTINCT laptop.model, laptop.price
FROM laptop
JOIN product ON product.model = laptop.model
WHERE product.maker = 'B'

UNION

SELECT DISTINCT printer.model, printer.price
FROM printer
JOIN product ON product.model = printer.model
WHERE product.maker = 'B';
```

### Результат

| model | price   |
|-------|---------|
| 1121  | 850.0000|
| 1750  | 1200.0000|

---

## Задание 8 (Serge I: 2003-02-03)

**Найдите производителя, выпускающего ПК, но не ноутбуки.**

### Решение

```sql
SELECT DISTINCT maker
FROM product
WHERE product.type = 'PC'
EXCEPT
SELECT DISTINCT maker
FROM product
WHERE product.type = 'Laptop';
```

### Результат

| maker |
|-------|
| E     |

---

## Задание 9 (Serge I: 2002-11-02)

**Найдите производителей ПК с процессором не менее 450 Мгц. Вывести: Maker**

### Решение

```sql
SELECT DISTINCT pr.maker
FROM Product pr
JOIN PC pc ON pr.model = pc.model
WHERE pc.speed >= 450;
```

### Результат

| maker |
|-------|
| A     |
| B     |
| E     |

---

## Задание 10 (Serge I: 2002-09-23)

**Найдите модели принтеров, имеющих самую высокую цену. Вывести: model, price**

### Решение

```sql
SELECT model, price
FROM Printer
WHERE price = (SELECT MAX(price) FROM Printer);
```

### Результат

| model | price   |
|-------|---------|
| 1288  | 400.0000|
| 1276  | 400.0000|

---

## Задание 11 (Serge I: 2002-11-02)

**Найдите среднюю скорость ПК.**

### Решение

```sql
SELECT AVG(speed) AS Avg_speed
FROM PC;
```

### Результат

| Avg_speed |
|-----------|
| 608       |

---

## Задание 12 (Serge I: 2002-11-02)

**Найдите среднюю скорость ноутбуков, цена которых превышает 1000 дол.**

### Решение

```sql
SELECT AVG(speed) AS Avg_speed
FROM Laptop
WHERE price > 1000;
```

### Результат

| Avg_speed |
|-----------|
| 700       |

---

## Задание 13 (Serge I: 2002-11-02)

**Найдите среднюю скорость ПК, выпущенных производителем А.**

### Решение

```sql
SELECT AVG(pc.speed) AS Avg_speed
FROM PC pc
JOIN Product pr ON pc.model = pr.model
WHERE pr.maker = 'A';
```

### Результат

| Avg_speed |
|-----------|
| 606       |

---

## Задание 14 (Serge I: 2002-11-05)

**Найдите класс, имя и страну для кораблей из таблицы Ships, имеющих не менее 10 орудий.**

### Решение

```sql
SELECT s.class, s.name, c.country
FROM Ships s
JOIN Classes c ON s.class = c.class
WHERE c.numGuns >= 10;
```

### Результат

| class          | name           | country |
|----------------|----------------|---------|
| Tennessee      | California     | USA     |
| North Carolina | North Carolina | USA     |
| North Carolina | South Dakota   | USA     |
| Tennessee      | Tennessee      | USA     |
| North Carolina | Washington     | USA     |

---