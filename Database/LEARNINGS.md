# File to list all learning done using leetcode problems

## Geric Guideline

- Always use indentation to write SQL query
- Make sure all SQL keywords are in capital like SELECT, OR, HAVING, FROM...
- do not use as after tablename and tabelname_denotation 
    - ex. use Employee e instead of Employee as e
- Always use SELF JOIN when we have to compare same column of single table to find result
- LIMIT N -> Limits N number of row to output
- OFFSET N -> Skips first N number of row to output
- To use reserve key words in as part use `` like `rank`
- EXPLAIN ANALYZE : To debug and understand behaviour of query

## OPERATIONS

- SELF JOIN
    - Time Complexity: O(nlogn)
    - Space Complexity: O(1)

- Subquery with indexing to find 2nd highest
    - Time Complexity: O(n)
    - Space Complexity: O(1)

- LIMIT/OFFSET + DISTINCT to find nth highest
    - Time Complexity: O(nlogn)
    - Space Complexity: O(n) cause desc sorting require 

- DENSE_RANK() OVER (ORDER BY <column> <DESC/ASC>) as <rank_column_name>
    - Time Complexity: O(nlogn)
    - Space Complexity: O(n)

    - Use when you want details of nth entity with SELECT query
    - Quicker than LIMIT/OFFSET + DISTINCT concept for row -> ∞
    - Gives same rank to duplicate values and do not skip rank
        - RANK() skips the rank when duplicate values found
