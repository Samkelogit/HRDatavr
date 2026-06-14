# HR Dataset
# Project Overview
This project performs a deep-dive analysis into a comprehensive Human Resources dataset containing 311 records of employee data. The goal is to uncover insights regarding salary distribution, recruitment effectiveness, and factors influencing employee satisfaction and turnover.

By utilizing intermediate and advanced SQL techniques, this repository demonstrates how to transform raw, unstructured data into actionable business intelligence.

Tech Stack & SQL Skills
Database:  MySQL

Data Cleaning: Handling non-standard delimiters (semicolons) and string manipulation.

Analysis Techniques: * Filtering & Aggregation: WHERE, GROUP BY, HAVING

Advanced Logic: CASE statements for performance tiering.

Join Operations: Joining normalized tables to analyze manager-employee relationships.

Complex Queries: Subqueries, Common Table Expressions (CTEs), and Window Functions (RANK, DENSE_RANK).

Dataset Description
The dataset includes 36 variables such as:

Demographics: Race, Gender, Marital Status, State.

Employment Details: Department, Position, Salary, Date of Hire/Termination.

Performance Metrics: Engagement Survey scores, Employee Satisfaction, Absences, and Special Project counts.

Note on Data Integrity: The raw CSV uses a semicolon (;) delimiter which is also present in the Employee_Name field. This project includes a specific cleaning script to parse these names correctly without shifting the column data.

Key Business Questions Answered
Salary Benchmarking: Which departments have the highest salary variance?

Recruitment ROI: Which sources (LinkedIn, Indeed, CareerBuilder) provide the highest-performing employees?

Retention Risk: Is there a correlation between Absences or EngagementSurvey scores and employee termination?

Managerial Impact: Identify which managers have the highest employee satisfaction scores within their teams.

Sample Query: Performance Classification
SQL

-- Classifying employee absence levels
SELECT 
    Employee_Name, 
    Absences,
    CASE 
        WHEN Absences <= 5 THEN 'Excellent'
        WHEN Absences BETWEEN 6 AND 10 THEN 'Fair'
        ELSE 'Action Required'
    END AS Attendance_Status
FROM HR_Dataset
ORDER BY Absences
