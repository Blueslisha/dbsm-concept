# SQL语句速成攻略

> 考试占比：50分（重中之重）

## 一、聚集函数与分组查询（最高频）

### 1.1 核心聚集函数

| 函数 | 功能 | 示例 |
|------|------|------|
| `COUNT(*)` | 统计元组数 | `SELECT COUNT(*) FROM takes` |
| `COUNT(属性)` | 统计非空值数 | `SELECT COUNT(DISTINCT course_id) FROM takes` |
| `SUM(属性)` | 求和 | `SELECT SUM(credits) FROM course` |
| `AVG(属性)` | 求平均 | `SELECT AVG(salary) FROM instructor` |
| `MAX(属性)` | 求最大值 | `SELECT MAX(GPA) FROM student_grades` |
| `MIN(属性)` | 求最小值 | `SELECT MIN(GPA) FROM student_grades` |

**关键规则**：使用聚集函数时，`SELECT` 中非聚集属性必须出现在 `GROUP BY` 中。

### 1.2 GROUP BY + HAVING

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

### 1.3 嵌套子查询找最值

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

## 二、集合操作（高频）

### 2.1 差集实现（A - B）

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

### 2.2 全称量词（双重 NOT EXISTS）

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

## 三、CASE WHEN 统计（中频）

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

## 四、高级聚集 RANK（中频）

### 4.1 RANK() OVER (ORDER BY)

```sql
-- 按GPA降序排名
SELECT id, GPA, RANK() OVER (ORDER BY GPA DESC) AS RANK
  FROM student_grades
 ORDER BY RANK;
```

- `RANK()`：排名有空档（如 1, 1, 3）
- `DENSE_RANK()`：排名无空档（如 1, 1, 2）

### 4.2 PARTITION BY 分区排名

```sql
-- 各院按GPA降序排名
SELECT ID, dept_name, GPA,
       RANK() OVER (PARTITION BY dept_name ORDER BY GPA DESC) AS rk
  FROM student NATURAL JOIN student_grades;
```

### 4.3 TOP N 查询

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

## 五、增删改操作（必考）

### 5.1 INSERT（插入）

```sql
-- 逐行插入
INSERT INTO instructor(ID, name, dept_name, salary)
VALUES ('10211', 'Smith', 'Biology', 66000);

-- 从查询结果插入
INSERT INTO instructor(ID, name, dept_name, salary)
SELECT ID, name, dept_name, 0
  FROM professor;
```

### 5.2 DELETE（删除）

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

### 5.3 UPDATE（修改）

```sql
-- 基本更新
UPDATE instructor
   SET salary = salary * 1.05;

-- 带条件的更新
UPDATE instructor
   SET salary = salary * 1.03
 WHERE salary < 70000;
```

### 5.4 UPDATE + CASE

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

### 5.5 CREATE VIEW（视图）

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

## 六、其他注意事项

### 6.1 外连必须加 ON

```sql
-- 正确
SELECT * FROM student a LEFT JOIN takes b ON (a.id = b.id);

-- 错误（缺少ON）
SELECT * FROM student a LEFT JOIN takes b;
```

### 6.2 NVL 函数处理空值

```sql
-- NVL(表达式1, 表达式2)：表达式1为空返回表达式2，否则返回表达式1
SELECT NVL(grade, '未选课') FROM takes;
```

### 6.3 WITH AS 语法

```sql
-- 可以链式定义多个临时表
WITH ta AS (...),
     tb AS (...),
     tc AS (...)
SELECT ... FROM ta NATURAL JOIN tb NATURAL JOIN tc;
```

### 6.4 重命名表达式的限制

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

### 6.5 自然连接 vs JOIN ON

- `NATURAL JOIN`：自动匹配同名属性
- `JOIN ON`：手动指定连接条件
- 涉及多次连接时，优先使用 `JOIN ON` 避免歧义

---

## 七、解题策略速查表

| 题型特征 | 解题思路 |
|----------|----------|
| 涉及"最值" | `WITH AS` + 子查询 |
| 涉及"全部"、"所有" | 双重 `NOT EXISTS` |
| 涉及"统计各取值" | `CASE WHEN` + `SUM` |
| 涉及"差集" | `LEFT JOIN` / `MINUS` / `NOT EXISTS` |
| 涉及"排名" | `RANK() OVER (PARTITION BY ... ORDER BY ...)` |
| 涉及"分组后限定" | `GROUP BY` + `HAVING` |
