# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
<img width="802" height="506" alt="image" src="https://github.com/user-attachments/assets/711eef1a-3fd0-439e-8334-f6e218f47afc" />


```sql
 SELECT 
      Medication,
      COUNT(*) AS TotalPrescriptions
FROM Prescriptions
GROUP BY Medication;
```

**Output:**

<img width="643" height="562" alt="image" src="https://github.com/user-attachments/assets/4fe27e72-53be-48d1-b0b2-5a57e00677dd" />


**Question 2**
---
<img width="842" height="387" alt="image" src="https://github.com/user-attachments/assets/ab62822d-ca1d-41ea-8010-57978fb12e5d" />


```sql
SELECT
     PatientID,
     AVG(1 + (LENGTH(Medications) - LENGTH(REPLACE(Medications, ',','')))) AS AvgMedications
FROM MedicalREcords
GROUP BY PatientID;
```

**Output:**

<img width="506" height="446" alt="image" src="https://github.com/user-attachments/assets/5a96b28e-77f0-4d5c-adfb-83fe7ab2ed60" />


**Question 3**
---
<img width="523" height="498" alt="image" src="https://github.com/user-attachments/assets/ef95b3bf-eb64-44c0-b064-a07fe7081a68" />


```sql
SELECT
      DATE(AppointmentDateTime) AS AppointmentDate,
      COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY DATE(AppointmentDateTime);
```

**Output:**

<img width="662" height="497" alt="image" src="https://github.com/user-attachments/assets/2b322123-6ea1-4996-95b9-57ccb71e071b" />


**Question 4**
---
<img width="778" height="356" alt="image" src="https://github.com/user-attachments/assets/fb7ec7ed-4935-45c7-bc45-cccd52e2424f" />


```sql
SELECT
     AVG(LENGTH(email)) AS avg_email_length_below_30
FROM customer
WHERE city = 'Mumbai';
```

**Output:**

<img width="482" height="202" alt="image" src="https://github.com/user-attachments/assets/48f591a1-c509-4889-9a1c-1608d12649ee" />


**Question 5**
---
<img width="532" height="390" alt="image" src="https://github.com/user-attachments/assets/fee2b3cf-c984-49ab-b94c-36360a186e55" />


```sql
SELECT
      name AS "Employee_Name",
      age AS "Age"
FROM employee
ORDER BY age ASC
LIMIT 1;
```

**Output:**

<img width="493" height="203" alt="image" src="https://github.com/user-attachments/assets/e761b22c-d6ac-483e-a9ef-bf6ef777ee9a" />


**Question 6**
---
<img width="642" height="377" alt="image" src="https://github.com/user-attachments/assets/a6011bb0-13a4-44fd-8d19-c36fbbee5ee9" />


```sql
<img width="642" height="377" alt="image" src="https://github.com/user-attachments/assets/afd1ca40-cfae-4782-9957-0fedbb15e90a" />

```

**Output:**

<img width="345" height="226" alt="image" src="https://github.com/user-attachments/assets/71e4f0f7-5019-4f22-8c54-4d4786bd80b6" />


**Question 7**
---
<img width="757" height="357" alt="image" src="https://github.com/user-attachments/assets/bb046962-f8ae-4c7b-bad9-bcfe9da4caef" />


```sql
SELECT SUM(purch_amt) AS TOTAL
FROM orders;
```

**Output:**

<img width="390" height="210" alt="image" src="https://github.com/user-attachments/assets/1d4c8f9c-d2a2-4a50-94f3-309e8b13bee8" />


**Question 8**
---
<img width="966" height="393" alt="image" src="https://github.com/user-attachments/assets/ea7d6584-a986-4bc6-aa74-5e62dce80941" />


```sql
SELECT (age / 5) * 5 AS age_group, SUM(salary)
FROM customer1
GROUP BY (age / 5) * 5
HAVING SUM(salary) > 5000;
```

**Output:**

<img width="482" height="252" alt="image" src="https://github.com/user-attachments/assets/3e46f897-4522-4993-92c2-b6f7fc35c5b8" />


**Question 9**
---
<img width="787" height="446" alt="image" src="https://github.com/user-attachments/assets/cd539926-74b4-4819-9719-2e1005e5561e" />


```sql
SELECT address, AVG(salary)
FROM customer1
GROUP BY address
HAVING AVG(salary) < 15000;
```

**Output:**

<img width="510" height="486" alt="image" src="https://github.com/user-attachments/assets/94f504ae-b77c-4b4b-a5ba-dcfa7ce09971" />


**Question 10**
---
<img width="982" height="417" alt="image" src="https://github.com/user-attachments/assets/2e60e111-cf2e-4baf-89ee-ba62571e66e7" />


```sql
SELECT city, AVG(income)
FROM employee
GROUP BY city
HAVING AVG(income) > 500000;
```

**Output:**

<img width="473" height="306" alt="image" src="https://github.com/user-attachments/assets/f5712a87-93f3-4a6b-9c5c-fb03522220e5" />

GRADE : <img width="1152" height="197" alt="image" src="https://github.com/user-attachments/assets/fa01beac-52cd-4192-a0fc-917b4deb57c4" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
