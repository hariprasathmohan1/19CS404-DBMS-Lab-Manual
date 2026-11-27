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
<img width="777" height="482" alt="Screenshot 2026-11-27 131724" src="https://github.com/user-attachments/assets/9983d145-bc15-4751-8a55-1fe913993e58" />

```sql
SELECT 
      Medication,
      COUNT(*) AS TotalPrescriptions
FROM Prescriptions
GROUP BY Medication;
```

**Output:**

<img width="626" height="588" alt="Screenshot 2026-11-27 131733" src="https://github.com/user-attachments/assets/418161c0-5908-4c77-8420-09c35e0e672c" />


**Question 2**
---
<img width="811" height="386" alt="Screenshot 2026-11-27 131849" src="https://github.com/user-attachments/assets/ea376c0b-607e-4d17-8bc4-f0894b89fd2e" />


```sql
SELECT
     PatientID,
     AVG(1 + (LENGTH(Medications) - LENGTH(REPLACE(Medications, ',','')))) AS AvgMedications
FROM MedicalREcords
GROUP BY PatientID;
```

**Output:**

<img width="952" height="517" alt="Screenshot 2026-11-27 131901" src="https://github.com/user-attachments/assets/f4a0bbc5-6e96-4b20-861b-102f9b2db5c5" />


**Question 3**
---
<img width="662" height="527" alt="Screenshot 2026-11-27 132010" src="https://github.com/user-attachments/assets/376b17a8-057c-46c7-b15d-a838e37ccd9f" />


```sql
SELECT
      DATE(AppointmentDateTime) AS AppointmentDate,
      COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY DATE(AppointmentDateTime);
```

**Output:**

<img width="737" height="501" alt="image" src="https://github.com/user-attachments/assets/b1742717-f0d1-4051-b3e4-e8aab8d27f24" />


**Question 4**
---
<img width="850" height="362" alt="image" src="https://github.com/user-attachments/assets/e3e8e1fe-454b-49b9-ae07-888f5bf573a6" />


```sql
SELECT
     AVG(LENGTH(email)) AS avg_email_length_below_30
FROM customer
WHERE city = 'Mumbai';
```

**Output:**

<img width="577" height="202" alt="image" src="https://github.com/user-attachments/assets/4db1a8ba-3a80-4b4f-a7fb-50bcfb8651cb" />


**Question 5**
---
<img width="593" height="385" alt="image" src="https://github.com/user-attachments/assets/c173521a-22df-46db-8544-1ecc3a83f8f1" />


```sql
SELECT
      name AS "Employee_Name",
      age AS "Age"
FROM employee
ORDER BY age ASC
LIMIT 1;
```

**Output:**

<img width="552" height="216" alt="image" src="https://github.com/user-attachments/assets/a2bbf39b-0eab-4302-a591-778bea5a8d0d" />


**Question 6**
---
<img width="710" height="372" alt="image" src="https://github.com/user-attachments/assets/e4b5c4d2-a371-43ab-81f1-b054ddb9c3a5" />


```sql
SELECT COUNT(*) AS COUNT
FROM employee
WHERE age > 32;
```

**Output:**

<img width="410" height="235" alt="image" src="https://github.com/user-attachments/assets/c6d8eb61-353a-42de-bb39-dd211420dfa4" />


**Question 7**
---
<img width="742" height="357" alt="image" src="https://github.com/user-attachments/assets/94b6eb55-17f8-44f2-8ade-b1b1a1f68a13" />

```sql
SELECT SUM(purch_amt) AS TOTAL
FROM orders;
```

**Output:**

<img width="462" height="230" alt="image" src="https://github.com/user-attachments/assets/7304d453-fa98-4033-b758-cbed7f196e0a" />


**Question 8**
---
<img width="967" height="381" alt="image" src="https://github.com/user-attachments/assets/4eaabc2b-ab89-45c7-97d1-6c98826bde5a" />


```sql
SELECT (age / 5) * 5 AS age_group, SUM(salary)
FROM customer1
GROUP BY (age / 5) * 5
HAVING SUM(salary) > 5000;
```

**Output:**

<img width="530" height="242" alt="image" src="https://github.com/user-attachments/assets/f12ea96d-8661-4347-8dd2-df6b525bc98e" />


**Question 9**
---
<img width="790" height="453" alt="image" src="https://github.com/user-attachments/assets/d21ce80d-479f-499b-849a-dc6a92b2f269" />


```sql
SELECT address, AVG(salary)
FROM customer1
GROUP BY address
HAVING AVG(salary) < 15000;
```

**Output:**

<img width="553" height="462" alt="image" src="https://github.com/user-attachments/assets/fec9c8f5-d914-48d3-8084-c00b4a34d87d" />


**Question 10**
---
<img width="957" height="545" alt="image" src="https://github.com/user-attachments/assets/cc73c156-0a77-4666-87bf-f0913862dabf" />


```sql
SELECT city, AVG(income)
FROM employee
GROUP BY city
HAVING AVG(income) > 500000;
```

**Output:**

<img width="532" height="317" alt="image" src="https://github.com/user-attachments/assets/e4ec9f12-21ab-47f2-9965-0e90a1b3e3c8" />


## Grade
  <img width="1110" height="230" alt="image" src="https://github.com/user-attachments/assets/45721144-21c5-4a05-9e94-3bbff582d4bc" />




## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
