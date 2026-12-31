# Employee Management System

A desktop app in Java Swing for managing employees, departments, projects and hours worked, with data stored in MySQL.

![Main window](docs/main.png)

## Features

- **Department:** add, edit and delete departments
- **Registration:** record each employee's ID, name, phone, gender, department and address
- **Project:** add, edit and delete projects
- **Work on:** record the hours an employee spends on a project
- Drop-down lists filled from the database, so employees are linked to existing departments and projects
- Tables that refresh after every change

| Registration | Work on |
|---|---|
| ![Registration window](docs/registration.png) | ![Work on window](docs/work-on.png) |

## Design

```mermaid
erDiagram
    DEPARTMENT ||--o{ REGISTRATION : has
    REGISTRATION ||--o{ WORK_ON : logs
    PROJECT ||--o{ WORK_ON : "is worked on in"
    DEPARTMENT {
        int s_no
        string DeptID
        string DeptName
    }
    REGISTRATION {
        int s_no
        string emp_id
        string name
        string phoneno
        string gender
        string deptID
        string address
    }
    PROJECT {
        int s_no
        string ProjectID
        string ProjectName
    }
    WORK_ON {
        int s_no
        string emp_id
        string ProjectID
        string No_of_hours
    }
```

- Each window is its own class (`Main`, `Department`, `Registration`, `Project`, `Work_on`), designed in NetBeans.
- Windows talk to MySQL through JDBC. All queries use prepared statements.

## Tech stack

Java, Swing, JDBC, MySQL, NetBeans

## Run it

1. Create a MySQL database called `employeemanagement` with the four tables above. Make `s_no` an auto-increment primary key.
2. Open the project in NetBeans and add the MySQL JDBC driver.
3. If your MySQL login isn't `root` with an empty password, change it in each window's `connection` code.
4. Run `Main.java`.
