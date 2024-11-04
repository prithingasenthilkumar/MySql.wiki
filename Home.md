CREATE database sqls;
USE sqls;

CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY AUTO_INCREMENT,  
    Name VARCHAR(50) NOT NULL,              
    Salary DECIMAL(10, 2),                       
    Email VARCHAR(100) UNIQUE,                   
    Phone VARCHAR(15),                         
    Address VARCHAR(255));    

 alter table Employee drop Email;
 ALTER TABLE Employee add HireDate date;
