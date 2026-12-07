# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
Create a table named Attendance with the following constraints:
AttendanceID as INTEGER should be the primary key.
EmployeeID as INTEGER should be a foreign key referencing Employees(EmployeeID).
AttendanceDate as DATE.
Status as TEXT should be one of 'Present', 'Absent', 'Leave'.
```sql
create table Attendance(
AttendanceID integer primary key,
EmployeeID integer,
AttendanceDate date,
Status text check(Status in('Present','Absent','Leave')),
foreign key(EmployeeID) references Employees(EmployeeID)
);

```

**Output:**

<img width="937" height="150" alt="image" src="https://github.com/user-attachments/assets/756f7e43-e51d-4120-951a-2a528535df01" />



**Question 2**
---
Write a SQL query to add birth_date attribute as timestamp (datatype) in the table customer 

Sample table: customer

 customer_id |   cust_name    |    city    | grade | salesman_id 
-------------+----------------+------------+-------+-------------
        3002 | Nick Rimando   | New York   |   100 |        5001
        3007 | Brad Davis     | New York   |   200 |        5001
        3005 | Graham Zusi    | California |   200 |        5002

```sql

alter table customer
add column birth_date timestamp;

```

**Output:**

<img width="941" height="217" alt="image" src="https://github.com/user-attachments/assets/feee5543-3e04-407a-b959-4d36f779bcb8" />


**Question 3**
---
Create a table named Tasks with the following columns:

TaskID as INTEGER
TaskName as TEXT
DueDate as DATE
For example:

Test	Result
pragma table_info('Tasks');
cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           TaskID      INTEGER     0                       0
1           TaskName    TEXT        0                       0
2           DueDate     DATE        0                       0

```sql
create table Tasks(
TaskID INTEGER,
TaskName TEXT,
DueDate DATE
);

```

**Output:**

<img width="942" height="303" alt="image" src="https://github.com/user-attachments/assets/7c6e188c-465d-4852-b3ab-9ac0819a8d66" />



**Question 4**
---
Create a table named Invoices with the following constraints:

InvoiceID as INTEGER should be the primary key.
InvoiceDate as DATE.
DueDate as DATE should be greater than the InvoiceDate.
Amount as REAL should be greater than 0.
For example:

Test	Result
INSERT INTO Invoices (InvoiceID, InvoiceDate)
VALUES (1, '2024-08-08'),(1,'2024-09-08');
Error: UNIQUE constraint failed: Invoices.InvoiceID


 

```sql
create table Invoices(
InvoiceID INTEGER primary key,
InvoiceDate DATE,
DueDate DATE check (DueDate > InvoiceDate),
Amount REAL check (Amount > 0)
);
```

**Output:**

<img width="947" height="212" alt="image" src="https://github.com/user-attachments/assets/befe2f83-9676-48fb-89b7-553875f83b58" />


**Question 5**
---
Create a table named Invoices with the following constraints:
InvoiceID as INTEGER should be the primary key.
InvoiceDate as DATE.
Amount as REAL should be greater than 0.
DueDate as DATE should be greater than the InvoiceDate.
OrderID as INTEGER should be a foreign key referencing Orders(OrderID).

```sql
create table Invoices(
InvoiceID INTEGER primary key,
InvoiceDate DATE,
Amount REAL check(Amount > 0),
DueDate DATE check(DueDate > InvoiceDate),
OrderID INTEGER,
foreign key(OrderID) references Orders(OrderID)
);

```

**Output:**

<img width="933" height="185" alt="image" src="https://github.com/user-attachments/assets/4a551f82-acd0-4757-a743-3b50cf40910a" />


**Question 6**
---
Insert all books from Out_of_print_books into Books

Table attributes are ISBN, Title, Author, Publisher, YearPublished

For example:

Test	Result
select * from Books;
ISBN            Title           Author              Publisher      YearPublished
--------------  --------------  ------------------  -------------  -------------
978-1234567890  The Lost World  Arthur Conan Doyle  Vintage Books  1912
978-0987654321  Gone with the   Margaret Mitchell   Macmillan      1936
978-1122334455  Moby Dick       Herman Melville     Harper & Brot  1851

 

```sql
insert into Books select * from Out_of_print_books;

```

**Output:**

<img width="968" height="216" alt="image" src="https://github.com/user-attachments/assets/1d087275-34d3-4a4d-979e-889463fd7610" />



**Question 7**
---
Create a table named Orders with the following constraints:
OrderID as INTEGER should be the primary key.
OrderDate as DATE should be not NULL.
CustomerID as INTEGER should be a foreign key referencing Customers(CustomerID).


```sql
create table Orders(
OrderID INTEGER primary key,
OrderDate DATE not null,
CustomerID INTEGER,
foreign key(CustomerID) references Customers(CustomerID)
);

```

**Output:**

<img width="951" height="207" alt="image" src="https://github.com/user-attachments/assets/a70e3533-1af5-425e-a159-1f86e5cb06dd" />

**Question 8**
---
Write a SQL query to Add a new column Country as text in the Student_details table.

Sample table: Student_details

 cid              name             type   notnull     dflt_value  pk
---------------  ---------------  -----  ----------  ----------  ----------
0                RollNo           int    0                       1
1                Name             VARCH  1                       0
2                Gender           TEXT   1                       0
3                Subject          VARCH  0                       0
4                MARKS            INT (  0                       0


```sql
alter table Student_details add column Country TEXT;

```

**Output:**

<img width="942" height="246" alt="image" src="https://github.com/user-attachments/assets/264aaf20-12c9-4d24-96df-a17caf3c9a51" />


**Question 9**
---
Insert a student with RollNo 201, Name David Lee, Gender M, Subject Physics, and MARKS 92 into the Student_details table.

For example:

Test	Result
SELECT * FROM Student_details WHERE RollNo = 201;
RollNo      Name        Gender      Subject     MARKS
----------  ----------  ----------  ----------  ----------
201         David Lee   M           Physics     92

```sql

insert into Student_details values (201,'David Lee','M','Physics',92);

```

**Output:**

<img width="938" height="131" alt="image" src="https://github.com/user-attachments/assets/befe1d5b-501b-40a2-a0dd-09539fdb993e" />



**Question 10**
---
In the Employee table, insert a record where some fields are NULL, another record where all fields are filled without any NULL values, and a third record where some fields are filled, and others are left as NULL.

EmployeeID  Name          Position    Department  Salary
----------  ------------  ----------  ----------  ----------
5           George Clark  Consultant
7           Noah Davis    Manager     HR          60000
8           Ava Miller    Consultant  IT

```sql
insert into Employee(EmployeeID,Name,Position,Department,Salary)
values (5,'George Clark','Consultant',Null,Null);
insert into Employee(EmployeeID,Name,Position,Department,Salary)
values (7,'Noah Davis','Manager','HR',60000);
insert into Employee(EmployeeID,Name,Position,Department,Salary)
values (8,'Ava Miller','Consultant','IT',Null);
```

**Output:**
<img width="937" height="157" alt="image" src="https://github.com/user-attachments/assets/d5e3ac4f-bb8b-456e-a6f2-b867e36eaa90" />

SEB GRADES:
<img width="1105" height="71" alt="image" src="https://github.com/user-attachments/assets/f32835db-687c-4364-b929-dc940d774111" />


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
