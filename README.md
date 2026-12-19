Student-Course-Management System (SQL)

A relational database project that models a small school/training-centre environment: students, instructors, courses, enrollments and grades. It includes the database schema, sample data, and a set of analytical SQL queries that answer real management questions, such as who is top-performing, who needs academic support, which course performs best, and which instructor gets the best results.

Table of Contents
Project Overview
Objectives
Database Schema
Dataset Summary
Business Questions Answered
SQL Query Catalogue
SQL Skills Demonstrated
Data Quality Notes
How to Run
Repository Structure
Future Improvements

Project Overview

This project builds a database called STUDENT_MANAGEMENT and uses SQL to manage and analyse student, course and performance data. It covers the full workflow:

Create the database and tables
Populate the tables with sample records
Query the data to produce reports and insights (joins, aggregations, subqueries, sorting and filtering)

Dialect: MySQL (uses CONCAT, LIMIT and CREATE DATABASE).

Objectives
Design a normalised relational schema for a student management system.
Practise multi-table joins across students, courses, instructors, enrollments and grades.
Produce reports on student performance, course quality and instructor effectiveness.
Identify students who need academic support and highlight top performers.
Generate a one-row summary report for management.

Table	Description	Key Columns
STUDENTS	Student personal records	STUDENT_ID (Primary Key), FIRST_NAME, LAST_NAME, EMAIL, DATE_OF_BIRTH, GENDER
INSTRUCTORS	Instructor records	INSTRUCTOR_ID (Primary Key), INSTRUCTOR_NAME, EMAIL
COURSES	Courses offered and who teaches them	COURSE_ID (Primary Key), COURSE_NAME, INSTRUCTOR_ID (FK)
ENROLLMENTS	Links students to courses	ENROLLMENT_ID (Primary Key), STUDENT_ID (FK), COURSE_ID (FK), ENROLLMENT_DATE
GRADES	Score earned for each enrollment	GRADE_ID (Primary Key), ENROLLMENT_ID (FK), SCORE
How the tables connect
INSTRUCTORS - COURSES - ENROLLMENTS - STUDENTS - GRADES

Important: ENROLLMENTS is the bridge table. To connect a student to a course, an instructor or a score.
(see the queries below).

Dataset Summary
Table	Rows
STUDENTS	20
INSTRUCTORS	10
COURSES	10 (political_ideology, library, political, language, book_keeping, sociology, accounting, management, nursing, economics)
ENROLLMENTS	40
GRADES	40

Business Questions Answered
#	Question	Tables Used
1	Display all students with their enrolled courses	Students, Enrollments, Courses
2	Show each instructor and the courses they teach	Instructors, Courses
3	List students who scored above 80	Students, Enrollments, Grades
4	Find the average score for each course	Courses, Enrollments, Grades
5	Find the total number of students in each course	Courses, Enrollments
6	List the top 5 highest-scoring students	Students, Enrollments, Grades
7	Show students who failed (score below 50)	Students, Enrollments, Grades
8	Find the youngest student	Students
9	Find the oldest student	Students
10	Show students who are not enrolled in any course	Students, Enrollments
11	Count how many students each instructor is teaching	Instructors, Courses, Enrollments
12	Full report: student, course, instructor and score	All tables
13	Summary report: total students, courses, instructors, average score	All tables
14	Identify students who need academic support (score below 50)	Students, Enrollments, Grades
15	Recommend the best-performing course (by average score)	Courses, Enrollments, Grades
16	Recommend the best-performing instructor (by student results)	Instructors, Courses, Enrollments, Grades

## 🖼️ queries Preview

## 🖼️ Query Results Preview

## 🖼️ Query Results Preview

### Page 1: Average Score
![Average score per course](images/page1-average-score.png)

### Page 2: Instructors Table
![Instructors table](images/page2-instructors-table.png)

### Page 3: Students Table
![Students table](images/page3-students-table.png)

### Page 4: Queries Output (1)
![Output of the first set of SQL queries](images/page4-queries-output-1.png)

### Page 5: Queries Output (2)
![Output of the second set of SQL queries](images/page5-queries-output-2.png)

SQL Query Catalogue
1. Students and their enrolled courses
sql
SELECT CONCAT(STUDENTS.FIRST_NAME, ' ',LAST_NAME) AS STUDENT_NAME,COURSES.COURSE_NAME
FROM STUDENTS
INNER JOIN COURSES
ON STUDENTS.STUDENT_ID = COURSES.COURSE_ID;
2. Instructors and the courses they teach
sql
SELECT INSTRUCTORS.INSTRUCTOR_NAME,COURSES.COURSE_NAME
FROM INSTRUCTORS
INNER JOIN COURSES
ON INSTRUCTORS.INSTRUCTOR_ID = COURSES.COURSE_ID;
3. Students who scored above 80
sql
SELECT CONCAT(STUDENTS.FIRST_NAME, ' ',LAST_NAME) AS STUDENTS_NAME,GRADES.SCORE
FROM GRADES
INNER JOIN STUDENTS
ON STUDENTS.STUDENT_ID = GRADES.GRADE_ID
WHERE SCORE > 80;
4. Average score per course
sql
SELECT AVG(SCORE) AS AVERAGE_SCORE,COURSES.COURSE_NAME
FROM GRADES 
INNER JOIN COURSES
ON GRADES.GRADE_ID = COURSES.COURSE_ID
GROUP BY COURSES.COURSE_ID
ORDER BY AVERAGE_SCORE DESC;
5. Total number of students in each course
sql
SELECT count(STUDENTS.FIRST_NAME) AS NUMBER_OF_STUDENTS,COURSES.COURSE-NAME
FROM COURSES
INNER JOIN STUDENTS
ON STUDENTS.STUDENT_ID = COURSES.COURSE_ID
GROUP BY STUDENT_ID;
6. Top 5 highest-scoring students
sql
SELECT CONCAT(STUDENTS.FIRST_NAME, ' ',LAST_NAME) AS STUDENTS_NAME,GRADES.SCORE
FROM GRADES
INNER JOIN STUDENTS
ON STUDENTS.STUDENT_ID = GRADES.GRADE_ID
ORDER BY SCORE DESC
LIMIT 5;
7. Students who failed (score below 50)
sql
SELECT CONCAT(STUDENTS.FIRST_NAME, ' ',LAST_NAME) AS STUDENT_NAME,GRADES.SCORE
FROM GRADES
INNER JOIN STUDENTS
ON STUDENTS.STUDENT_ID = GRADES.GRADE_ID
WHERE g.SCORE < 50
ORDER BY SCORE;
8. Youngest student

The youngest student has the latest date of birth.

sql
SELECT CONCAT(FIRST_NAME, ' ', LAST_NAME) AS YOUNGEST_STUDENT,
       DATE_OF_BIRTH
FROM STUDENTS
ORDER BY DATE_OF_BIRTH DESC
LIMIT 1;
9. Oldest student

The oldest student has the earliest date of birth.

sql
SELECT CONCAT(FIRST_NAME, ' ', LAST_NAME) AS OLDEST_STUDENT,
       DATE_OF_BIRTH
FROM STUDENTS
ORDER BY DATE_OF_BIRTH ASC
LIMIT 1;
10. Students not enrolled in any course
sql
SELECT CONCAT(s.FIRST_NAME, ' ', s.LAST_NAME) AS STUDENT_NAME
FROM STUDENTS s
LEFT JOIN ENROLLMENTS e ON e.STUDENT_ID = s.STUDENT_ID
WHERE e.ENROLLMENT_ID IS NULL;
11. Number of students each instructor is teaching
sql
SELECT i.INSTRUCTOR_NAME,
       COUNT(DISTINCT e.STUDENT_ID) AS NUMBER_OF_STUDENTS
FROM INSTRUCTORS i
LEFT JOIN COURSES c     ON c.INSTRUCTOR_ID = i.INSTRUCTOR_ID
LEFT JOIN ENROLLMENTS e ON e.COURSE_ID     = c.COURSE_ID
GROUP BY i.INSTRUCTOR_ID, i.INSTRUCTOR_NAME;
12. Full report: student, course, instructor and score
sql
SELECT CONCAT(s.FIRST_NAME, ' ', s.LAST_NAME) AS STUDENT_NAME,
       c.COURSE_NAME,
       i.INSTRUCTOR_NAME,
       g.SCORE
FROM ENROLLMENTS e
INNER JOIN STUDENTS s    ON s.STUDENT_ID    = e.STUDENT_ID
INNER JOIN COURSES c     ON c.COURSE_ID     = e.COURSE_ID
INNER JOIN INSTRUCTORS i ON i.INSTRUCTOR_ID = c.INSTRUCTOR_ID
INNER JOIN GRADES g      ON g.ENROLLMENT_ID = e.ENROLLMENT_ID
ORDER BY STUDENT_NAME, c.COURSE_NAME;
13. Summary report
sql
SELECT
    (SELECT COUNT(*) FROM STUDENTS)              AS TOTAL_STUDENTS,
    (SELECT COUNT(*) FROM COURSES)               AS TOTAL_COURSES,
    (SELECT COUNT(*) FROM INSTRUCTORS)           AS TOTAL_INSTRUCTORS,
    (SELECT ROUND(AVG(SCORE), 2) FROM GRADES)    AS AVERAGE_SCORE;
14. Students who need academic support (score below 50)
sql
SELECT CONCAT(s.FIRST_NAME, ' ', s.LAST_NAME) AS STUDENT_NAME,
       g.SCORE
FROM GRADES g
INNER JOIN ENROLLMENTS e ON e.ENROLLMENT_ID = g.ENROLLMENT_ID
INNER JOIN STUDENTS s    ON s.STUDENT_ID    = e.STUDENT_ID
WHERE g.SCORE < 50
ORDER BY g.SCORE ASC;
15. Best-performing course (by average score)
sql
SELECT c.COURSE_NAME,
       ROUND(AVG(g.SCORE), 2) AS AVERAGE_SCORE
FROM COURSES c
INNER JOIN ENROLLMENTS e ON e.COURSE_ID     = c.COURSE_ID
INNER JOIN GRADES g      ON g.ENROLLMENT_ID = e.ENROLLMENT_ID
GROUP BY c.COURSE_ID, c.COURSE_NAME
ORDER BY AVERAGE_SCORE DESC
LIMIT 1;
16. Best-performing instructor (by student results)
sql
SELECT i.INSTRUCTOR_NAME,
       ROUND(AVG(g.SCORE), 2) AS AVERAGE_STUDENT_SCORE
FROM INSTRUCTORS i
INNER JOIN COURSES c     ON c.INSTRUCTOR_ID = i.INSTRUCTOR_ID
INNER JOIN ENROLLMENTS e ON e.COURSE_ID     = c.COURSE_ID
INNER JOIN GRADES g      ON g.ENROLLMENT_ID = e.ENROLLMENT_ID
GROUP BY i.INSTRUCTOR_ID, i.INSTRUCTOR_NAME
ORDER BY AVERAGE_STUDENT_SCORE DESC
LIMIT 1;

SQL Skills Demonstrated
DDL: CREATE DATABASE, CREATE TABLE, primary keys
DML: INSERT INTO ... VALUES (bulk inserts)
Joins: INNER JOIN, LEFT JOIN, multi-table (up to 5-table) joins
Aggregations: COUNT, AVG,GROUP BY
Filtering and sorting: WHERE, ORDER BY, LIMIT
Subqueries: scalar subqueries for the summary report
String functions: CONCAT

Analytical thinking: turning business questions into SQL
Data Quality Notes

While analysing the sample data, the following issues were identified. They are useful talking points about real-world data cleaning:

SOURCE: No external dataset was used for this project.
All data in this project is synthetic data created by me for learning and practice purposes.

Prosper Nwaeze. prospernwaeze098@gmail.com🔗 linkedin.com/in/prosper-nwaeze-561273406  | github.com/NWAEZE19
