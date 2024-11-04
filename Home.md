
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

 # alter table Employees drop Email;
 # ALTER TABLE Employees add HireDate date;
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

SELECT * FROM Employees
LIMIT 3;
describe Employees;
![Screenshot (2)](https://github.com/user-attachments/assets/3eac1b53-ee52-4305-8cd4-f400987159b6)

SELECT * FROM Employees
where Name LIKE '%i';
 describe Employees;
![Screenshot (3)](https://github.com/user-attachments/assets/71434b7c-0020-4fae-98b9-ee1f85a47bb0)
SELECT * FROM Employees where Name LIKE 'V%';
 describe Employees;
![Screenshot (4)](https://github.com/user-attachments/assets/b32a76dd-739a-48c4-8879-db1eaa5ecba6)

SELECT * FROM Employees
Where Address IN ('Erode');
 describe Employees;
![Screenshot (5)](https://github.com/user-attachments/assets/3dbf11d7-49d0-4588-b1a6-81a2b134eb0e)

 SELECT * FROM Employees
 Where Address NOT IN ('Erode');
 describe Employees;
 
![Screenshot (6)](https://github.com/user-attachments/assets/1d5090c9-92cf-4eb1-a691-1fe6ab7612f0)

select distinct Salary from Employees;
  describe Employees;
![Screenshot (7)](https://github.com/user-attachments/assets/27394e3e-24a4-45fa-9947-22671a550368)
 
 select * from Employees order by Name,Salary desc;
  describe Employees;
![Screenshot (8)](https://github.com/user-attachments/assets/bf16c82a-8658-4fd8-8e97-472b2a37129c)
