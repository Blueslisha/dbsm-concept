# SQL语句速成攻略

> 考试占比：50分（重中之重）

---

## 一、SQL基础回顾

### 1.1 基本查询结构

```sql
SELECT [DISTINCT] 列名1, 列名2, ...
  FROM 表名
 WHERE 条件
 GROUP BY 分组列
HAVING 分组条件
 ORDER BY 排序列 [ASC/DESC];
```

**执行顺序**：FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY

### 1.2 常用运算符

| 运算符 | 含义 | 示例 |
|--------|------|------|
| `=` | 等于 | `WHERE dept_name = 'CS'` |
| `<>` 或 `!=` | 不等于 | `WHERE salary <> 50000` |
| `BETWEEN ... AND ...` | 范围内 | `WHERE salary BETWEEN 50000 AND 80000` |
| `IN (...)` | 在集合中 | `WHERE dept_name IN ('CS', 'Math')` |
| `LIKE` | 模糊匹配 | `WHERE name LIKE 'S%'` |
| `IS NULL` | 为空 | `WHERE grade IS NULL` |
| `AND` / `OR` / `NOT` | 逻辑运算 | `WHERE a AND b OR NOT c` |

---

## 二、聚集函数与分组查询（最高频）

### 2.1 核心聚集函数

| 函数 | 功能 | 示例 |
|------|------|------|
| `COUNT(*)` | 统计元组数 | `SELECT COUNT(*) FROM takes` |
| `COUNT(属性)` | 统计非空值数 | `SELECT COUNT(DISTINCT course_id) FROM takes` |
| `SUM(属性)` | 求和 | `SELECT SUM(credits) FROM course` |
| `AVG(属性)` | 求平均 | `SELECT AVG(salary) FROM instructor` |
| `MAX(属性)` | 求最大值 | `SELECT MAX(GPA) FROM student_grades` |
| `MIN(属性)` | 求最小值 | `SELECT MIN(GPA) FROM student_grades` |

**关键规则**：使用聚集函数时，`SELECT` 中非聚集属性必须出现在 `GROUP BY` 中。

### 2.2 GROUP BY + HAVING

```sql
-- 查询选修某院课程超过3门的学生
SELECT a.id, a.name, a.dept_name
  FROM student a
       JOIN takes b ON (a.id = b.id)
       JOIN course c ON (b.course_id = c.course_id)
 GROUP BY a.id, a.name, a.dept_name, c.dept_name
HAVING COUNT(DISTINCT b.course_id) > 3;
```

**语法顺序**：`WHERE → GROUP BY → HAVING → ORDER BY`

> **注意**：`WHERE` 在分组前过滤，`HAVING` 在分组后过滤。`WHERE` 中不能使用重命名的表达式。

### 2.3 嵌套子查询找最值

**题型**：找 xx 属性出现次数的最值 / 找出现最多次的 xx

```sql
-- 找2010年秋季学期最多的选课人数
SELECT MAX(cnt)
  FROM (SELECT COUNT(*) cnt
          FROM takes
         WHERE year = 2010 AND semester = 'Fall'
      GROUP BY (course_id, sec_id));
```

**变型**：找拥有最多选课人数的课程段（使用 `WITH AS`）

```sql
WITH tmp AS (
    SELECT course_id, sec_id, COUNT(*) cnt
      FROM takes
     WHERE year = 2010 AND semester = 'Fall'
   GROUP BY course_id, sec_id
)
SELECT course_id, sec_id
  FROM tmp
 WHERE cnt = (SELECT MAX(cnt) FROM tmp);
```

> **技巧**：涉及"最值"时，优先考虑 `WITH AS` + 子查询。

---

## 三、集合操作（高频）

### 3.1 差集实现（A - B）

**题型**：找出在表A中出现但在表B中未出现的元组

**方法一：LEFT JOIN**
```sql
-- 找出从未开设过的课程
SELECT *
  FROM course a LEFT JOIN section b ON (a.course_id = b.course_id)
 WHERE b.course_id IS NULL;
```

**方法二：MINUS（差运算）**
```sql
SELECT *
  FROM course
 WHERE course_id IN (
     SELECT course_id FROM course
     MINUS
     SELECT course_id FROM section
 );
```

**方法三：NOT EXISTS**
```sql
SELECT *
  FROM course a
 WHERE NOT EXISTS (
     SELECT 1
       FROM section b
      WHERE a.course_id = b.course_id
 );
```

### 3.2 全称量词（双重 NOT EXISTS）

**题型**：涉及"全部"、"所有"

**核心思想**：将"选修了全部课程"转化为"不存在没有选修过的课程"

```sql
-- 查询选修了全部课程的学生姓名
SELECT name
  FROM student a
 WHERE NOT EXISTS (
     -- 不存在一门课程...
     SELECT 1
       FROM course b
      WHERE NOT EXISTS (
          -- ...该学生没有选修
          SELECT 1
            FROM takes c
           WHERE a.id = c.id AND b.course_id = c.course_id
      )
 );
```

**套公式**：
```
SELECT ... FROM A a
 WHERE NOT EXISTS (
     SELECT 1 FROM B b
      WHERE NOT EXISTS (
          SELECT 1 FROM C c
           WHERE a.码 = c.码 AND b.码 = c.码
      )
 );
```

---

## 四、CASE WHEN 统计（中频）

**题型**：统计各属性各取值出现的次数

```sql
-- 找出各课程段各评级（A、B、C）的总人数
SELECT course_id,
       sec_id,
       SUM(CASE WHEN grade LIKE 'A%' THEN 1 ELSE 0 END) AS A,
       SUM(CASE WHEN grade LIKE 'B%' THEN 1 ELSE 0 END) AS B,
       SUM(CASE WHEN grade LIKE 'C%' THEN 1 ELSE 0 END) AS C
  FROM takes
 GROUP BY course_id, sec_id;
```

**核心要点**：
1. 先分组（`GROUP BY`）
2. 再用 `CASE WHEN` + `SUM` 统计

---

## 五、高级聚集 RANK（中频）

### 5.1 RANK() OVER (ORDER BY)

```sql
-- 按GPA降序排名
SELECT id, GPA, RANK() OVER (ORDER BY GPA DESC) AS RANK
  FROM student_grades
 ORDER BY RANK;
```

- `RANK()`：排名有空档（如 1, 1, 3）
- `DENSE_RANK()`：排名无空档（如 1, 1, 2）

### 5.2 PARTITION BY 分区排名

```sql
-- 各院按GPA降序排名
SELECT ID, dept_name, GPA,
       RANK() OVER (PARTITION BY dept_name ORDER BY GPA DESC) AS rk
  FROM student NATURAL JOIN student_grades;
```

### 5.3 TOP N 查询

```sql
-- 查询各院排名前5的学生
SELECT *
  FROM (SELECT ID, dept_name, GPA,
               RANK() OVER (PARTITION BY dept_name ORDER BY GPA DESC) AS rk
          FROM student NATURAL JOIN student_grades)
 WHERE rk <= 5;
```

```sql
-- 使用ROWNUM实现TOP 10
SELECT *
  FROM (SELECT id, GPA, RANK() OVER (ORDER BY GPA DESC)
          FROM student_grades)
 WHERE ROWNUM <= 10;
```

---

## 六、增删改操作（必考）

### 6.1 INSERT（插入）

```sql
-- 逐行插入
INSERT INTO instructor(ID, name, dept_name, salary)
VALUES ('10211', 'Smith', 'Biology', 66000);

-- 从查询结果插入
INSERT INTO instructor(ID, name, dept_name, salary)
SELECT ID, name, dept_name, 0
  FROM professor;
```

### 6.2 DELETE（删除）

```sql
-- 删除满足条件的元组
DELETE FROM instructor
 WHERE dept_name = 'Finance';

-- 带子查询的删除
DELETE FROM takes
 WHERE course_id IN (
     SELECT course_id FROM course WHERE dept_name = 'Finance'
 );
```

### 6.3 UPDATE（修改）

```sql
-- 基本更新
UPDATE instructor
   SET salary = salary * 1.05;

-- 带条件的更新
UPDATE instructor
   SET salary = salary * 1.03
 WHERE salary < 70000;
```

### 6.4 UPDATE + CASE

```sql
-- 对未授课的教师，工资低于10万降1%，否则降2%
UPDATE instructor a
   SET salary = CASE
                  WHEN salary < 100000 THEN salary * 0.99
                  ELSE salary * 0.98
                END
 WHERE NOT EXISTS (
     SELECT 1 FROM teaches b WHERE a.id = b.id
 );
```

### 6.5 CREATE VIEW（视图）

```sql
CREATE OR REPLACE VIEW s_gpa AS
WITH ta AS (
    SELECT id, SUM(credits * points) / SUM(credits) AS GPA
      FROM takes NATURAL JOIN grade_points NATURAL JOIN course
     GROUP BY id
)
SELECT a.id, a.name, a.dept_name, b.GPA
  FROM student a LEFT JOIN ta b ON (a.id = b.id);
```

---

## 七、连接查询详解

### 7.1 内连接（INNER JOIN）

```sql
-- 只返回匹配的行
SELECT a.id, a.name, b.grade
  FROM student a
  JOIN takes b ON (a.id = b.id);
```

### 7.2 外连接（OUTER JOIN）

```sql
-- 左外连接：保留左表所有行
SELECT a.id, a.name, b.grade
  FROM student a
  LEFT JOIN takes b ON (a.id = b.id);

-- 右外连接：保留右表所有行
SELECT a.id, a.name, b.grade
  FROM takes b
  RIGHT JOIN student a ON (a.id = b.id);

-- 全外连接：保留两边所有行
SELECT a.id, a.name, b.grade
  FROM student a
  FULL JOIN takes b ON (a.id = b.id);
```

### 7.3 自然连接（NATURAL JOIN）

```sql
-- 自动匹配同名属性
SELECT * FROM student NATURAL JOIN takes;

-- 等价于
SELECT *
  FROM student a JOIN takes b
    ON (a.id = b.id AND a.name = b.name ...);
```

> **注意**：自然连接可能产生意外结果，建议明确使用 `JOIN ON`。

---

## 八、子查询详解

### 8.1 标量子查询

返回单个值的子查询，可用于 `SELECT`、`WHERE`、`HAVING` 中。

```sql
-- 查询每个学生的姓名及其所在系的平均工资
SELECT name,
       (SELECT AVG(salary)
          FROM instructor
         WHERE dept_name = s.dept_name) AS avg_salary
  FROM student s;
```

### 8.2 相关子查询

子查询依赖于外层查询的表。

```sql
-- 查询选修了至少一门课程的学生
SELECT name
  FROM student a
 WHERE EXISTS (
     SELECT 1 FROM takes b WHERE b.id = a.id
 );
```

### 8.3 多行子查询

使用 `IN`、`ANY`、`ALL` 等运算符。

```sql
-- 查询选修了'CS101'或'CS102'的学生
SELECT name
  FROM student
 WHERE id IN (
     SELECT id FROM takes WHERE course_id IN ('CS101', 'CS102')
 );

-- 查询工资高于所有'Finance'系教师的员工
SELECT name
  FROM instructor
 WHERE salary > ALL (
     SELECT salary FROM instructor WHERE dept_name = 'Finance'
 );
```

---

## 九、其他注意事项

### 9.1 外连必须加 ON

```sql
-- 正确
SELECT * FROM student a LEFT JOIN takes b ON (a.id = b.id);

-- 错误（缺少ON）
SELECT * FROM student a LEFT JOIN takes b;
```

### 9.2 NVL 函数处理空值

```sql
-- NVL(表达式1, 表达式2)：表达式1为空返回表达式2，否则返回表达式1
SELECT NVL(grade, '未选课') FROM takes;
```

### 9.3 WITH AS 语法

```sql
-- 可以链式定义多个临时表
WITH ta AS (...),
     tb AS (...),
     tc AS (...)
SELECT ... FROM ta NATURAL JOIN tb NATURAL JOIN tc;
```

### 9.4 重命名表达式的限制

重命名后的名字**不能**用在 `WHERE` 中，但可以用在 `HAVING` 或外层查询中。

```sql
-- 错误：rate是重命名，不能在WHERE中使用
SELECT course_id, (cnt2 - cnt1) / cnt2 AS rate
  FROM ...
 WHERE rate = 0.5;  -- ❌

-- 正确：放在外层查询的WHERE中
SELECT * FROM (
    SELECT course_id, (cnt2 - cnt1) / cnt2 AS rate FROM ...
) WHERE rate = 0.5;  -- ✅
```

### 9.5 自然连接 vs JOIN ON

- `NATURAL JOIN`：自动匹配同名属性
- `JOIN ON`：手动指定连接条件
- 涉及多次连接时，优先使用 `JOIN ON` 避免歧义

---

## 十、综合例题精讲

### 例题1：嵌套子查询 + 聚集函数

**题目**：找出选修了"Database"课程且成绩最高的学生姓名

```sql
-- 方法一：WITH AS + 子查询
WITH db_grades AS (
    SELECT a.id, a.name, c.grade
      FROM student a
           JOIN takes b ON (a.id = b.id)
           JOIN course c ON (b.course_id = c.course_id)
     WHERE c.title = 'Database'
)
SELECT name
  FROM db_grades
 WHERE grade = (SELECT MAX(grade) FROM db_grades);

-- 方法二：多层嵌套
SELECT name
  FROM student
 WHERE id IN (
     SELECT id
       FROM takes
      WHERE course_id = (
          SELECT course_id FROM course WHERE title = 'Database'
      )
        AND grade = (
            SELECT MAX(grade)
              FROM takes
             WHERE course_id = (
                 SELECT course_id FROM course WHERE title = 'Database'
             )
        )
 );
```

### 例题2：双重否定 + 分组限定

**题目**：查询至少选修了"Computer Science"系所有课程的学生姓名

```sql
SELECT name
  FROM student a
 WHERE NOT EXISTS (
     -- 不存在CS系的一门课程...
     SELECT 1
       FROM course b
      WHERE b.dept_name = 'Computer Science'
        AND NOT EXISTS (
            -- ...该学生没有选修
            SELECT 1
              FROM takes c
             WHERE a.id = c.id AND b.course_id = c.course_id
        )
 );
```

### 例题3：CASE WHEN 条件统计

**题目**：统计每个院系男生和女生的人数

```sql
SELECT dept_name,
       SUM(CASE WHEN gender = 'M' THEN 1 ELSE 0 END) AS male_count,
       SUM(CASE WHEN gender = 'F' THEN 1 ELSE 0 END) AS female_count
  FROM student
 GROUP BY dept_name;
```

### 例题4：RANK 分区排名

**题目**：查询每个院系工资排名前3的教师姓名和工资

```sql
SELECT name, dept_name, salary
  FROM (
      SELECT name, dept_name, salary,
             RANK() OVER (PARTITION BY dept_name ORDER BY salary DESC) AS rk
        FROM instructor
  )
 WHERE rk <= 3;
```

### 例题5：多表连接 + 聚集

**题目**：查询选课人数超过10人的课程名称和选课人数，按人数降序排列

```sql
    SELECT b.title, COUNT(*) AS stu_count
      FROM takes a
           JOIN course b ON (a.course_id = b.course_id)
  GROUP BY b.course_id, b.title
    HAVING COUNT(*) > 10
  ORDER BY stu_count DESC;
```

### 例题6：UPDATE + 子查询

**题目**：将"Finance"系所有教师的工资提高5%

```sql
UPDATE instructor
   SET salary = salary * 1.05
 WHERE dept_name = 'Finance';
```

### 例题7：DELETE + EXISTS

**题目**：删除没有选修任何课程的学生记录

```sql
DELETE FROM student a
 WHERE NOT EXISTS (
     SELECT 1 FROM takes b WHERE a.id = b.id
 );
```

### 例题8：CREATE VIEW + 复杂查询

**题目**：创建视图，显示每个学生的姓名、院系和已修学分总数

```sql
CREATE OR REPLACE VIEW student_credits AS
SELECT a.id, a.name, a.dept_name,
       NVL(SUM(c.credits), 0) AS total_credits
  FROM student a
       LEFT JOIN takes b ON (a.id = b.id)
       LEFT JOIN course c ON (b.course_id = c.course_id)
 GROUP BY a.id, a.name, a.dept_name;
```

### 例题9：HAVING 双重限定

**题目**：查询至少重修过3门课程且每门课程至少重修过2次的学生ID

```sql
  SELECT id
    FROM (  SELECT id, course_id
              FROM takes
          GROUP BY id, course_id
            HAVING COUNT(*) > 2)
GROUP BY id
  HAVING COUNT(*) >= 3;
```

### 例题10：综合查询（WITH AS + 多表连接 + 条件）

**题目**：查询每个院系中GPA最高的学生姓名和GPA

```sql
WITH stu_gpa AS (
    SELECT a.id, a.name, a.dept_name,
           SUM(c.credits * d.points) / SUM(c.credits) AS gpa
      FROM student a
           JOIN takes b ON (a.id = b.id)
           JOIN course c ON (b.course_id = c.course_id)
           JOIN grade_points d ON (b.grade = d.grade)
  GROUP BY a.id, a.name, a.dept_name
)
SELECT name, dept_name, gpa
  FROM stu_gpa a
 WHERE gpa = (
     SELECT MAX(gpa)
       FROM stu_gpa b
      WHERE a.dept_name = b.dept_name
 );
```

---

## 十一、更多例题练习

### 例题11：查询没有选修任何课程的学生

```sql
-- 方法一：NOT EXISTS
SELECT id, name
  FROM student a
 WHERE NOT EXISTS (
     SELECT 1 FROM takes b WHERE a.id = b.id
 );

-- 方法二：LEFT JOIN
SELECT a.id, a.name
  FROM student a LEFT JOIN takes b ON (a.id = b.id)
 WHERE b.id IS NULL;

-- 方法三：NOT IN
SELECT id, name
  FROM student
 WHERE id NOT IN (SELECT id FROM takes);
```

### 例题12：查询选修了至少两门课程的学生

```sql
SELECT a.id, a.name
  FROM student a JOIN takes b ON (a.id = b.id)
 GROUP BY a.id, a.name
HAVING COUNT(DISTINCT b.course_id) >= 2;
```

### 例题13：查询每门课程的选修人数和平均成绩

```sql
SELECT c.course_id, c.title,
       COUNT(t.id) AS stu_count,
       AVG(t.grade) AS avg_grade
  FROM course c LEFT JOIN takes t ON (c.course_id = t.course_id)
 GROUP BY c.course_id, c.title;
```

### 例题14：查询工资高于其所在院系平均工资的教师

```sql
SELECT a.name, a.salary, b.avg_sal
  FROM instructor a
  JOIN (SELECT dept_name, AVG(salary) AS avg_sal
          FROM instructor
         GROUP BY dept_name) b
    ON (a.dept_name = b.dept_name)
 WHERE a.salary > b.avg_sal;
```

### 例题15：创建视图显示每门课程的不及格人数

```sql
CREATE OR REPLACE VIEW fail_count AS
SELECT course_id, COUNT(*) AS fail_num
  FROM takes
 WHERE grade IN ('F', 'D', 'D+')
 GROUP BY course_id;
```

### 例题16：将'History'系所有教师的工资降低10%

```sql
UPDATE instructor
   SET salary = salary * 0.9
 WHERE dept_name = 'History';
```

### 例题17：删除'CS'系所有学生的选课记录

```sql
DELETE FROM takes
 WHERE id IN (
     SELECT id FROM student WHERE dept_name = 'CS'
 );
```

### 例题18：查询选修了'CS101'和'CS102'两门课的学生

```sql
SELECT a.name
  FROM student a
 WHERE a.id IN (SELECT id FROM takes WHERE course_id = 'CS101')
   AND a.id IN (SELECT id FROM takes WHERE course_id = 'CS102');
```

### 例题19：查询各院系教师人数和最高工资

```sql
SELECT dept_name,
       COUNT(*) AS teacher_count,
       MAX(salary) AS max_salary
  FROM instructor
 GROUP BY dept_name;
```

### 例题20：使用CASE WHEN统计各成绩段人数

```sql
SELECT course_id,
       SUM(CASE WHEN grade >= 90 THEN 1 ELSE 0 END) AS excellent,
       SUM(CASE WHEN grade >= 80 AND grade < 90 THEN 1 ELSE 0 END) AS good,
       SUM(CASE WHEN grade >= 70 AND grade < 80 THEN 1 ELSE 0 END) AS medium,
       SUM(CASE WHEN grade < 70 THEN 1 ELSE 0 END) AS poor
  FROM takes
 GROUP BY course_id;
```

---

## 十二、解题策略速查表

| 题型特征 | 解题思路 |
|----------|----------|
| 涉及"最值" | `WITH AS` + 子查询 |
| 涉及"全部"、"所有" | 双重 `NOT EXISTS` |
| 涉及"统计各取值" | `CASE WHEN` + `SUM` |
| 涉及"差集" | `LEFT JOIN` / `MINUS` / `NOT EXISTS` |
| 涉及"排名" | `RANK() OVER (PARTITION BY ... ORDER BY ...)` |
| 涉及"分组后限定" | `GROUP BY` + `HAVING` |
| 涉及"重修/重复选课" | `GROUP BY` + `HAVING COUNT(*) > 1` |
| 涉及"空值处理" | `NVL(表达式, 默认值)` |

---

## 十三、常见错误与避坑指南

### 13.1 GROUP BY 遗漏属性

```sql
-- 错误：SELECT中有name但GROUP BY中没有
SELECT name, COUNT(*)
  FROM student
 GROUP BY dept_name;  -- ❌

-- 正确：所有非聚集属性都要在GROUP BY中
SELECT name, COUNT(*)
  FROM student
 GROUP BY name;  -- ✅
```

### 13.2 WHERE 中使用重命名

```sql
-- 错误
SELECT id, salary * 1.1 AS new_salary
  FROM instructor
 WHERE new_salary > 100000;  -- ❌

-- 正确：使用子查询
SELECT * FROM (
    SELECT id, salary * 1.1 AS new_salary
      FROM instructor
) WHERE new_salary > 100000;  -- ✅
```

### 13.3 外连忘记 ON 条件

```sql
-- 错误
SELECT * FROM student LEFT JOIN takes;  -- ❌

-- 正确
SELECT * FROM student LEFT JOIN takes ON (student.id = takes.id);  -- ✅
```

### 13.4 嵌套查询变量名冲突

```sql
-- 错误：内外层都用a
SELECT *
  FROM student a
 WHERE a.id IN (
     SELECT a.id FROM takes a  -- ❌ 内外层都叫a，语义混乱
 );

-- 正确：使用不同别名
SELECT *
  FROM student a
 WHERE a.id IN (
     SELECT b.id FROM takes b  -- ✅
 );
```

### 13.5 语法顺序错误

```sql
-- 错误：HAVING在GROUP BY之前
SELECT dept_name, COUNT(*)
  FROM student
 HAVING COUNT(*) > 5
 GROUP BY dept_name;  -- ❌

-- 正确顺序
SELECT dept_name, COUNT(*)
  FROM student
 GROUP BY dept_name
HAVING COUNT(*) > 5;  -- ✅
```
