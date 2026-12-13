# T-SQL
My First T-SQL (TEST)
CREATE DATABASE UniversityDB;
GO

USE UniversityDB;
GO

CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    FullName NVARCHAR(100),
    Age INT
);
GO