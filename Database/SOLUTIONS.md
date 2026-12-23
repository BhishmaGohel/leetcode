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


## Hard