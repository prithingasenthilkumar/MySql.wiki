select * from Employees
order by (case Address when 'Namakkal' then 1 when 'Erode' then 2 when 'Perundurai' then 3 when 'Dharapuram' then 4 when 'Salem' then 5 when 'Perundurai' then 6 else 100 end),Name;
describe Employees;
![Screenshot (9)](https://github.com/user-attachments/assets/77c580eb-2d7e-4f44-8843-bcd9e27a4e6c)

 select count(*) from Employees;
 describe Employees;
![Screenshot (10)](https://github.com/user-attachments/assets/2b68a464-5755-4b0a-9279-35c19ebb06c5)

 select avg(Salary)from Employees where HireDate>'2023-05-21';
  describe Employees;
![Screenshot (11)](https://github.com/user-attachments/assets/e326210e-22c4-41de-9cc9-8e3a9d9e0ab4)

 select max(Salary) Maximum_Salary from Employees;
  describe Employees;
![Screenshot (12)](https://github.com/user-attachments/assets/c76e4a69-ff47-426a-9306-528334a67f2f)

select UCASE (Name) Name_in_Caps,HireDate from employees;
  describe Employees;
![Screenshot (13)](https://github.com/user-attachments/assets/2f7ef9bb-d4c5-4a8d-a141-d7e31b8eafb7)

select Address,Left(Name,4) First_4letters from Employees;
 describe Employees;
![Screenshot (14)](https://github.com/user-attachments/assets/5be38f58-bccb-406b-8431-dad18f564919)

  select now();
  describe Employees;
![Screenshot (15)](https://github.com/user-attachments/assets/870cdbe4-be0f-4de7-a3d2-195447e3383a)
  select date_add(curdate(),Interval 1 month)Date_after_one_month;
  describe Employees;
![Screenshot (16)](https://github.com/user-attachments/assets/8626e337-08ce-4c9c-ad76-6a65a384c6e5)

  select datediff('2023-04-16','2023-03-26');
  describe Employees;
![Screenshot (17)](https://github.com/user-attachments/assets/9e039106-c03d-4cdc-a1da-db774cfa393e)

  select Address ,avg(Salary) Avg_Salary from employees group by Address;
  describe Employees;
![Screenshot (18)](https://github.com/user-attachments/assets/47f3d6d0-b426-48cf-95f0-6f797e06162a)

 alter table Employees alter Salary set default 250000.00;
 alter table Employees modify Address varchar(255) not null;
alter table employees add constraint Check_salary CHECK (Salary>10000.00);
  describe Employees;
![Screenshot (19)](https://github.com/user-attachments/assets/5313f116-6d34-478a-9878-657be244a7f7)


CREATE TABLE Department (
Department_id INT PRIMARY KEY AUTO_INCREMENT,
Department_name VARCHAR(50) NOT NULL,
Employee_id INT )AUTO_INCREMENT = 1;

ALTER TABLE Department
ADD CONSTRAINT fk_employeeid 
FOREIGN KEY (Employee_id) REFERENCES employees(EmployeeID);
  describe Department;

![Screenshot (20)](https://github.com/user-attachments/assets/2d159672-c35b-4715-aa8f-baf8737bf2a4)

create index INDEXING on Employees(Name); 
  create index Address on Employees(Address); 
  show index from Employees;
  describe employees;
![Screenshot (21)](https://github.com/user-attachments/assets/b39e1890-cea1-4ec3-b917-487b115e1de8)

alter table Employees 
drop index INDEXING; 
show index from Employees;
  describe employees;
![Screenshot (22)](https://github.com/user-attachments/assets/5f4a43cd-6158-4dce-9dde-6a86be366f66)

alter table Employees
add constraint fk_department_id 
foreign key (Department_id) REFERENCES Department(Department_id)
on delete set null;
alter table Employees 
add constraint fk_department_id 
foreign key (Department_id) REFERENCES Department(Department_id) 
on delete cascade;
  describe employees;
![Screenshot (23)](https://github.com/user-attachments/assets/53a6ca41-752e-464a-98b8-6aeadb2e67fe)




