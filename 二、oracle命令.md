# 1.查看系统字符集
`select * from nls_database_parameters where parameter='NLS_CHARACTERSET';`
# 2.查看执行计划
`explain plan for select * from student where student_name = 'luzhiqing'` <br>
`select * from table(dbms_xplan.display)`
# 3.distint 去重
`distint id`去掉重复的id<br>
## 4.distint应用
取同一部门薪资前三的人
```
SELECT P2.Name AS Department,P3.Name AS Employee,P3.Salary AS Salary
FROM Employee AS P3
INNER JOIN Department AS P2
ON P2.Id = P3.DepartmentId 
WHERE (
    SELECT COUNT(DISTINCT Salary)
    FROM Employee AS P4
    WHERE P3.DepartmentId = P4.DepartmentId
    AND P4.Salary >= P3.Salary
) <= 3
ORDER BY DepartmentId,Salary DESC
```
## 5.connect by