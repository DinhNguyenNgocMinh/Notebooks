# DDL (Data Definition Language)
## Create command
#### Definition
>To create a new table
#### Syntax
```postgresql
CREATE TABLE table_name (
    column1_name datatype constraint,
    column2_name datatype constraint,
    column3_name datatype constraint
);
```
#### Example
```postgresql
CREATE TABLE customer (
    customer_id SMALLINT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    phonenumber TEXT NOT NULL,
    email VARCHAR(30)
)
```
#### Result
| customer_id | first_name | last_name | phonenumber | email |
| --- | --- | --- | --- | --- |
## Alter command
#### Definition
>To add or remove column
#### Syntax
```postgresql
ALTER TABLE table_name
ADD COLUMN column_name datatype constraint;

ALTER TABLE table_name
DROP COLUMN column_name;
```
#### Example
```postgresql
ALTER TABLE customer
ADD COLUMN city VARCHAR(20);

ALTER TABLE customer
DROP COLUMN city;
```
## Drop command
#### Definition
>To drop an entire table
#### Syntax
```postgresql
DROP TABLE table_name;
```
#### Example
```postgresql
DROP TABLE customer;
```

# DML (Data Manipulation Language)
## Insert command
#### Definition
>To insert records into table
#### Syntax
```postgresql
INSERT INTO table_name (column1_name, column2_name, column3_name)
VALUES
    (value1, value2, value3),
    (value4, value5, value6);
```
#### Example
```postgresql
INSERT INTO customer (customer_id, first_name, last_name, phonenumber, email, active)
VALUES
    (1, "Clara", "Bennett", 012345678, NULL, 0),
    (2, "Marcus", "Hayes", 012345679, "marcus.hayes@example.com", 1);
```
#### Result
| customer_id | first_name | last_name | phonenumber | email | active |
| --- | --- | --- | --- | --- | --- |
| 1 | Clara | Bennett | 012345678 | NULL | 0 |
| 2 | Marcus | Hayes | 012345679 | marcus.hayes@example.com | 1 |

## Update command
#### Definiion
>To change the value in specific rows
#### Syntax
```postgresql
UPDATE table_name
SET column_name = new_value
WHERE conditional;
```
#### Example
```postgresql
UPDATE customer
SET active = 1
WHERE customer_id = 1;
```
#### Result
| customer_id | first_name | last_name | phonenumber | email | active |
| --- | --- | --- | --- | --- | --- |
| 1 | Clara | Bennett | 012345678 | NULL | 1 |
| 2 | Marcus | Hayes | 012345679 | marcus.hayes@example.com | 1 |

## Delete command
#### Definition
>To delete an existing row
#### Syntax
```postgresql
DELETE FROM table_name WHERE conditional;
```
#### Example
```postgresql
DELETE FROM customer WHERE customer_id = 1;
```
#### Result
| customer_id | first_name | last_name | phonenumber | email | active |
| --- | --- | --- | --- | --- | --- |
| 2 | Marcus | Hayes | 012345679 | marcus.hayes@example.com | 1 |
## Truncate command
#### Definition
>To delete and entire table
#### Syntax
```postgresql
TRUNCATE table_name;
```
#### Example
```postgresql
TRUNCATE customer;
```
#### Result
| customer_id | first_name | last_name | phonenumber | email | active |
| --- | --- | --- | --- | --- | --- |