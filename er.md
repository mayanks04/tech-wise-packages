ER Diagram Representation:
+----------+ 1--* +---------+
|  USER    |------| ADDRESS |
+----------+      +---------+
| - userId |      | - id    |
| - name   |      | - street|
| - email  |      | - city  |
+----------+      +---------+
     |
     | 1
     |
     | *
+---------+ 1--* +------------+
|  ORDER  |------| ORDER_ITEM |
+---------+      +------------+
| - orderId|      | - id      |
| - date   |      | - quantity|
| - status |      | - price   |
+---------+      +------------+
      |               |
      | 1             | *
      |               |
      | * | 1
+----------+      +---------+
| PRODUCT  |------| ORDER_ITEM|
+----------+      +---------+
| - prodId |      | - orderId|
| - name   |      | - prodId |
| - price  |      +---------+
+----------+
     |
     | 1
     |
     | *
+---------+
| CATEGORY|
+---------+
| - catId |
| - name  |
+---------+
