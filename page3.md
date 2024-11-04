CREATE TABLE Authors (
    author_id INT PRIMARY KEY AUTO_INCREMENT,
    author_name VARCHAR(255) NOT NULL,
    birth_date DATE
);

CREATE TABLE Books (
    book_id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    author_id INT,
    publication_year YEAR,
    FOREIGN KEY (author_id) REFERENCES Authors(author_id)
);
INSERT INTO Authors (author_name, birth_date) VALUES 
('william', '1990-07-31'),
('George', '1948-09-20'),
('Mary', '1976-09-12');
INSERT INTO Authors (author_name, birth_date) VALUES 
('John','1957-08-24'),
('Scott','1886-08-24');

describe authors;
INSERT INTO books(title, author_id, publication_year) VALUES 
('Harry Potter', 1,1997),
('A Game of Thrones',2,1996),
('The Hobbit',2,1937),
('Murder Express',2,1934);
INSERT INTO books(title, author_id, publication_year) VALUES 
('Foundation',5,1951),
('The Shining',4,1977),
('The Great Gatsby',5,1925),
('Adventures',3,1945);
INSERT INTO books(title, author_id, publication_year) VALUES 
('Pride and Prejudice',3,1999),
('A Tale of Two Cities',5,1920);
describe books;
![Screenshot (24)](https://github.com/user-attachments/assets/bc0a3a5a-a279-4959-ac5d-bc6ef44fbc54)


SELECT a.author_id,a.author_name,b.title 
FROM Authors as a 
INNER JOIN Books as b ON a.author_id = b.author_id;
SELECT a.author_id,a.author_name,b.title FROM Authors as a INNER JOIN Books as b ON a.author_id = b.author_id;
![Screenshot (25)](https://github.com/user-attachments/assets/80a8e008-9c05-49eb-a27b-690391451c1a)


SELECT a.author_id,b.title 
FROM Authors as a 
LEFT JOIN Books as b ON a.author_id = b.author_id;
![Screenshot (26)](https://github.com/user-attachments/assets/c31c3556-1605-4efb-9553-416ad3afb632)

SELECT a.author_id,a.author_name,b.title 
FROM Authors as a 
RIGHT JOIN Books as b ON a.author_id = b.author_id;
![Screenshot (27)](https://github.com/user-attachments/assets/e217c970-41bf-4150-8581-ea4a5db3c9e0)

CREATE VIEW AuthorBookDetails AS SELECT a.author_id,a.author_name,b.title,b.publication_year FROM Authors as a LEFT JOIN books as b ON a.author_id = b.author_id;

select * from AuthorBookDetails;
![Screenshot (28)](https://github.com/user-attachments/assets/b5201faa-5d2e-4d71-bc1f-01d753d97929)

SELECT Name, Salary FROM Employees WHERE Salary = ANY (SELECT Salary FROM Employees where Salary > 55000.00);
![Screenshot (29)](https://github.com/user-attachments/assets/d9dde341-7836-4d2a-a3cb-8760d64b9ffc)

SELECT title FROM Books as b WHERE EXISTS (SELECT 1 FROM Authors as a WHERE a.author_id = b.author_id AND a.birth_date > '1955-01-01');
![Screenshot (30)](https://github.com/user-attachments/assets/942b453c-fce9-47e1-96b4-4e6d2f88d91b)

SELECT a.author_id,a.author_name, (SELECT COUNT(*) FROM Books b WHERE b.author_id = a.author_id) AS book_count FROM Authors a;
![Screenshot (31)](https://github.com/user-attachments/assets/9fbe4445-a032-47ec-a68c-9676e825e046)

SELECT author_id,author_name FROM Authors WHERE birth_date < '1940-01-01' AND author_id IN (SELECT author_id FROM Books);
![Screenshot (32)](https://github.com/user-attachments/assets/0c69f179-b6d7-4994-820c-92031a62f04a)
