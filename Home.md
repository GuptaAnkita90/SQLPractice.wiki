# Welcome to the SQLPractice

**## 1. Computed Columns in SQL**
This column can be added while creating the table or after the creation of the table. This column is dependent on other columns.
a. Computed from an expression that uses other columns from the same table
b. can be a non-computed column name, constant, function with one or more operators
c. Computed column - persisted(will do the calculations the time column is added and save the data physically in the table), not persisted (will always do the calculations at run time and will never physically save the values in the table from beginning)
Based on complexity and performances scenarios we can switch between persistent and non-persistent storage of computed columns

### Limitations of computed columns:
a. can not be a subquery
b. can not be used as DEFAULT, FOREIGN KEY CONSTRAINT or NOT NULL constraint but can be used as CHECK, FOREIGN KEY, NOT NULL constraint only if marked as persistent
c. can not be used in insert or update statement

Syntax for computed column:
Alter table Table1
Add Column_Name Column_Type AS (Comp1*Comp2) PERSISTED(optional - if wants to make it as persisted column or not)

 
