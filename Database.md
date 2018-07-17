```sqlDatabase Name : TPPRO```

```sqlTable Name : tbUsers
+---------------+-------------+------+-----+---------+----------------+
| Field         | Type        | Null | Key | Default | Extra          |
+---------------+-------------+------+-----+---------+----------------+
| rowId         | int(11)     | NO   | PRI | NULL    | auto_increment |
| userId        | varchar(15) | NO   | PRI | NULL    |                |
| userPassword  | varchar(40) | NO   |     | NULL    |                |
| userEXT       | varchar(10) | YES  |     | NULL    |                |
| userFirstname | varchar(50) | YES  |     | NULL    |                |
| userLastname  | varchar(50) | YES  |     | NULL    |                |
| userLevel     | int(11)     | YES  |     | 0       |                |
| supId         | int(11)     | YES  |     | 0       |                |
| pmId          | int(11)     | YES  |     | 0       |                |
| isActive      | int(11)     | YES  |     | 0       |                |
+---------------+-------------+------+-----+---------+----------------+
```