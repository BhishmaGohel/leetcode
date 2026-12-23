# file to write all solutions of leetcode Database section

## Easy

175. Combine Two Tables: [link](https://leetcode.com/problems/combine-two-tables/)
```mysql
#v1 - 386ms, 0B
#select p.firstName, p.lastName, a.city, a.state
#from Person as p LEFT OUTER JOIN Address as a
#on p.personId=a.personId

#v2 - 354ms, 0B
SELECT p.firstName,
    p.lastName,
    a.city,
    a.state
FROM Person as p
LEFT JOIN Address as a
    ON p.personId = a.personId;
```

181. Employees Earning More Than Their Managers: [link](https://leetcode.com/problems/employees-earning-more-than-their-managers/)

```mysql
#v1 - 440ms, 0B, prefered
-- SELECT e.name AS Employee
-- FROM Employee e
-- JOIN Employee m
-- ON 
--     e.managerId=m.id 
-- WHERE
--     e.salary>m.salary

#v2 - 1142 ms, 0B, slower not optimized
SELECT e.name AS Employee
FROM Employee e
WHERE e.salary > (
    SELECT m.salary
    FROM Employee m
    WHERE e.managerID = m.id
)
```


## Medium

176. Second Highest Salary: [link](https://leetcode.com/problems/second-highest-salary/)
```mysql
#v1 - 276ms, 0B, prefered, best for 2nd highest
-- SELECT max(salary) as SecondHighestSalary
-- FROM Employee
-- WHERE salary < (
--     SELECT max(salary)
--     FROM Employee
-- )

#v2 - 250ms, 0B, best for Nth highest
SELECT (
    SELECT DISTINCT salary
    FROM Employee
    ORDER BY salary DESC
    LIMIT 1 OFFSET 1
) as SecondHighestSalary
```

177. Nth Highest Salary: [link](https://leetcode.com/problems/nth-highest-salary/)
```mysql
# offset is starts with 0 for row 1 and limit gives number of rows to fetch

#v1
-- CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
-- BEGIN
--     DECLARE oset INT; 
--     SET oset = N - 1;
--     RETURN (
--         # Write your MySQL query statement below
--         SELECT DISTINCT salary
--         FROM Employee
--         ORDER BY salary DESC
--         LIMIT 1 OFFSET oset;
--     );
-- END

#v2
-- For v1 Used extra storage
-- CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
-- BEGIN
--     SET N = N-1;
--     RETURN (
--         # Write your MySQL query statement below
--         SELECT DISTINCT salary
--         FROM Employee
--         ORDER BY salary DESC
--         LIMIT 1 OFFSET N;
--     );
-- END

#v3
-- For better post calculation or if want first n salary
CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
BEGIN
    RETURN (
        # Write your MySQL query statement below
        WITH ranked_salaries AS (
            # add all cloumn require in post calculations here in select
            SELECT salary,
            DENSE_RANK() OVER (ORDER BY salary DESC) as rnk
            FROM Employee
        )
        # Remove distinct if want all the raw ranked N
        SELECT DISTINCT salary
        FROM ranked_salaries
        WHERE rnk = N
    );
END
```

178. Rank Scores: [link](https://leetcode.com/problems/rank-scores/)
```mysql
# Write your MySQL query statement below
#V1 - Optimized, using dense_rank()
-- SELECT score,
-- DENSE_RANK() OVER (ORDER BY score DESC) AS `rank`
-- FROM Scores

#V2 - Using subquery
SELECT s.score,
    (
        SELECT COUNT(DISTINCT c.score) + 1
        FROM Scores c
        WHERE c.score > s.score
    ) AS `rank`
FROM Scores s
ORDER BY s.score DESC;
```

## Hard

185. Department Top Three Salaries: [link](https://leetcode.com/problems/department-top-three-salaries/)
```mysql
-- # Write your MySQL query statement below

#v1
-- WITH ranked_employee AS (
--     SELECT e.name AS 'Employee',
--         e.salary AS 'Salary',
--         d.name AS 'Department',
--     DENSE_RANK() OVER (PARTITION BY d.id ORDER BY e.salary DESC) AS rnk
--     FROM Employee e
--     JOIN Department d
--     ON e.departmentId = d.id
-- )
-- SELECT Department,
--     Employee,
--     Salary
-- FROM ranked_employee
-- WHERE rnk <= 3
-- ORDER BY 'Department'

#v2 - Removed natural join to left join as we need all possible employee also not assigned to org
WITH ranked_employee AS (
    SELECT e.name AS 'Employee',
        e.salary AS 'Salary',
        d.name AS 'Department',
    DENSE_RANK() OVER (PARTITION BY d.id ORDER BY e.salary DESC) AS rnk
    FROM Employee e
    LEFT JOIN Department d
    ON e.departmentId = d.id
)
SELECT Department,
    Employee,
    Salary
FROM ranked_employee
WHERE rnk <= 3
ORDER BY 'Department'
```