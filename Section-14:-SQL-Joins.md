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

left joins can deliver a list with all records from the left table that do not match any rows from the right table

<>
SELECT

    e.emp_no,  

    e.first_name,  

    e.last_name,  

    dm.dept_no,  

    dm.from_date  

FROM  

    employees e  

        LEFT JOIN   

   

dept_manager dm ON e.emp_no = dm.emp_no  

WHERE  

    e.last_name = 'Markovitch'  

ORDER BY dm.dept_no DESC, e.emp_no;


Right join: when applying a RIGHT JOIN, all the records from the right table will be included in the result set. Value from the left table will be included only if their linking column contains a value coinciding, or matching, with a value from the linking column of the right table.


