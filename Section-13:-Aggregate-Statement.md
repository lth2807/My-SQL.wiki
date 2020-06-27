COUNT()
SUM()
MIN()
MAX()
AVG()
ROUND()
COALESCE()
IFNULL (expression_1, expression_2): return the first of the two indicated value if the data value found in the table is not null, and returns the second value if there is a null value

COALESCE(expression_1, expression_2..., expression_n)
<>
SELECT 
    dept_no,
    dept_name,
    COALESCE(dept_no, dept_name) AS dept_info
FROM
    departments_dup
ORDER BY dept_no ASC;


