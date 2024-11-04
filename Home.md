
# CREATE database sqls;
# USE sqls;
![1 create database](https://github.com/user-attachments/assets/9392872c-ccc5-4026-8b2b-18342bcd2d5e)


# CREATE TABLE Employees (
#    EmployeeID INT PRIMARY KEY AUTO_INCREMENT,  
#    Name VARCHAR(50) NOT NULL,              
#  Salary DECIMAL(10, 2),                        
# Email VARCHAR(100) UNIQUE,                   
# Phone VARCHAR(15),                         
# Address VARCHAR(255));    
![Screenshot (2)](https://github.com/user-attachments/assets/85f9136a-c472-4da1-838c-077d546b15f1)

 # alter table Employee drop Email;
 # ALTER TABLE Employee add HireDate date;
 # describe Employees;
![Screenshot (3)](https://github.com/user-attachments/assets/bb0648fc-50e6-4cc2-a99c-808e9d68c10b)
  
INSERT INTO Employees(Name, Salary, HireDate, Phone, Address) 
VALUES ('Prithi',55000.00,'2023-06-15','8363425', 'Namakkal');
INSERT INTO Employees(Name, Salary, HireDate, Phone, Address) 
VALUES ('Mathi',80000.00,'2020-05-26','656534271', 'Dharapuram');
INSERT INTO Employees(Name, Salary, HireDate, Phone, Address) 
VALUES ('Pooja',95000.00,'2020-11-26','1837365271836', 'Erode');
INSERT INTO Employees(Name, Salary, HireDate, Phone, Address) 
VALUES ('Vel',35000.00,'2025-06-26','02979345650297', 'Perundurai');
INSERT INTO Employees(Name, Salary, HireDate, Phone, Address) 
VALUES ('Deeps',58000.00,'2023-08-16','9095970190911', 'Chinnakovil');
![Screenshot (4)](https://github.com/user-attachments/assets/bd8d467c-8d0c-4a8b-96ec-bab7f2fbf002)
SELECT * FROM Employees;
SELECT Name,Address FROM Employees;
![Screenshot (5)](https://github.com/user-attachments/assets/d197eebf-3f93-4687-8c23-f1d51cbe478e)

 