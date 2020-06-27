Joints:
- The columns you use to relate tables must represent the same object, such as id
- The tables you are considering need not be logically adjacent

INNER JOIN

SELECT
 table_1.column_name(s), table_2.column_name(s)
FROM
 table_1
JOINT
 table_2 ON table_1.column_name = table_2.column_name;

<>
SELECT 
    m.dept_no, m.emp_no, d.dept_name
FROM
    dept_manager_dup m
       INNER JOIN
    departments_dup d ON m.dept_no = d.dept_no
ORDER BY m.dept_no;
