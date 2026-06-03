# ER图速成攻略

> 考试占比：25分

## 一、ER图基本概念

### 1.1 ER图的组成元素

| 元素 | 图形 | 含义 |
|------|------|------|
| **实体集** | 矩形 | 现实世界中的对象集合（如学生、课程） |
| **属性** | 椭圆 | 实体或联系的特征（如姓名、学号） |
| **联系** | 菱形 | 实体集之间的关系（如选课、授课） |
| **主键** | 下划线 | 唯一标识实体的属性组合 |

### 1.2 联系类型

| 类型 | 含义 | 示例 |
|------|------|------|
| **1:1** | 一对一 | 班级与班长 |
| **1:n** | 一对多 | 系与教师 |
| **m:n** | 多对多 | 学生与课程 |

---

## 二、ER图绘制步骤

### 2.1 标准流程

```
1. 确定所有实体集
2. 选择实体集应包含的属性
3. 确定实体集之间的联系
4. 确定实体集的关键字（下划线标明）
5. 确定联系的类型（1:1, 1:n, m:n）
```

### 2.2 示例：大学数据库ER图

**实体集**：
- `student`（学号, 姓名, 院系）
- `course`（课程号, 课程名, 学分）
- `instructor`（工号, 姓名, 院系）
- `department`（院系名, 地址）

**联系**：
- `student` —— `takes` —— `course`（m:n）
- `instructor` —— `teaches` —— `course`（1:n）
- `instructor` —— `advisor` —— `student`（1:n）
- `department` —— `belongs_to` —— `instructor`（1:n）

**ER图表示**：
```
┌─────────┐    m    ┌─────┐    n    ┌─────────┐
│ student │───────│takes│───────│ course  │
└─────────┘        └─────┘        └─────────┘
     │                                  │
     │ n                                │ n
     │                                  │
┌─────────┐    1    ┌─────┐    1    ┌─────────┐
│instructor│───────│teaches│───────│ course  │
└─────────┘        └─────┘        └─────────┘
     │
     │ 1
     │
┌─────────┐
│department│
└─────────┘
```

---

## 三、ER图转换为关系模式

### 3.1 实体集转换

**规则**：实体集直接转换为关系，属性不变，主键不变。

```
student(ID, name, dept_name)
course(course_id, title, credits)
instructor(ID, name, dept_name, salary)
```

### 3.2 1:1 联系转换

**方法一：独立关系**
```
联系转换为独立关系，属性 = 两端实体的码 + 联系属性
主码：任选一端实体的码
```

**方法二：合并到一端**（推荐）
```
将联系属性和另一端的码合并到某一端实体的关系中
```

**示例**：`instructor` —— `advisor` —— `student`（1:1，假设一个教师只指导一个学生）

独立关系：
```
advisor(ID_instructor, ID_student, since_date)
主码：ID_instructor 或 ID_student
```

合并到 `instructor`：
```
instructor(ID, name, dept_name, salary, student_id, since_date)
```

### 3.3 1:n 联系转换

**方法一：独立关系**
```
属性 = 两端实体的码 + 联系属性
主码：n端实体的码
```

**方法二：合并到n端**（推荐）
```
将联系属性和1端的码加入n端实体的关系中
```

**示例**：`department` —— `belongs_to` —— `instructor`（1:n）

独立关系：
```
belongs_to(dept_name, inst_ID)
主码：inst_ID（n端）
```

合并到 `instructor`（n端）：
```
instructor(ID, name, dept_name, salary)
dept_name 已经在 instructor 中，无需额外操作
```

### 3.4 m:n 联系转换

**规则**：必须转换为独立关系。

```
属性 = 两端实体的码 + 联系属性
主码：两端实体码的组合（组合码）
```

**示例**：`student` —— `takes` —— `course`（m:n）

```
takes(ID, course_id, sec_id, semester, year, grade)
主码：(ID, course_id, sec_id, semester, year)
```

---

## 四、转换规则速查表

| 联系类型 | 转换方法 | 主码 |
|----------|----------|------|
| **1:1** | 独立关系 或 合并到一端 | 任选一端的码 |
| **1:n** | 独立关系 或 合并到n端 | n端的码 |
| **m:n** | 必须独立关系 | 两端码的组合（组合码） |

---

## 五、常见错误与注意事项

### 5.1 联系类型判断错误

**易错点**：混淆 1:n 和 m:n。

**判断方法**：
- 1:n：n端的每个实体最多与1端的一个实体关联
- m:n：两端的实体都可以与多个实体关联

**示例**：
- 学生选课：一个学生可选多门课，一门课可被多个学生选 → m:n
- 系与教师：一个教师只属于一个系，一个系有多个教师 → 1:n

### 5.2 属性归属错误

**易错点**：将联系属性放在错误的实体上。

**原则**：
- 联系属性属于联系本身，不是实体
- 转换时，联系属性随联系一起处理

### 5.3 关键字标注遗漏

**易错点**：忘记标注主键。

**要求**：每个实体集必须标注主键（下划线）。

### 5.4 转换时遗漏联系属性

**易错点**：转换后丢失了联系的属性。

**示例**：
```
student —— takes —— course
联系属性：grade（成绩）

转换后：takes(ID, course_id, ..., grade)  ← 不要忘记 grade
```

---

## 六、关系模式图 vs 数据库模型图

### 6.1 关系模式（集合）

**定义**：关系的结构描述，表示为 $R(A_1, A_2, ..., A_n)$

**示例**：
```
student(ID, name, dept_name)
takes(ID, course_id, sec_id, semester, year, grade)
course(course_id, title, credits)
```

### 6.2 关系模式图

**定义**：用图形表示关系模式之间的联系，标注外键关系。

**示例**：
```
┌─────────┐       ┌─────────┐
│ student │──────│  takes   │
│ ID (PK) │       │ ID (FK)  │
│ name    │       │course_id(FK)│
│dept_name│       │ grade    │
└─────────┘       └─────────┘
```

### 6.3 数据库模型图

**定义**：完整的ER图，包含所有实体、属性、联系和约束。

**注意**：考试时看清要求，区分三种图的侧重点。

---

## 七、解题策略速查表

| 步骤 | 内容 |
|------|------|
| 1 | 读题，识别所有实体集 |
| 2 | 为每个实体集确定属性和主键 |
| 3 | 识别实体集之间的联系 |
| 4 | 判断联系类型（1:1, 1:n, m:n） |
| 5 | 绘制ER图，标注主键和联系类型 |
| 6 | 按规则转换为关系模式 |
| 7 | 检查是否遗漏属性或联系 |

---

## 八、典型例题

### 例题1：图书馆管理系统

**需求**：
- 读者：借书证号、姓名、单位
- 图书：书号、书名、出版社、作者
- 一个读者可借多本书，一本书可被多个读者借阅（m:n）
- 借阅属性：借阅日期、归还日期

**ER图**：
```
┌────────┐    m    ┌────────┐    n    ┌────────┐
│ 读者   │───────│ 借阅   │───────│ 图书   │
└────────┘        └────────┘        └────────┘
```

**关系模式**：
```
reader(card_no, name, unit)
book(book_no, title, publisher, author)
borrow(card_no, book_no, borrow_date, return_date)
主码：(card_no, book_no)
```

### 例题2：工厂管理系统

**需求**：
- 工厂：厂号、厂名、地址
- 产品：产品号、产品名、价格
- 仓库：仓库号、仓库名、地址
- 一个工厂生产多种产品，一种产品可由多个工厂生产（m:n）
- 一个仓库可存放多种产品，一种产品可存放在多个仓库（m:n）
- 生产属性：产量
- 存储属性：库存量

**关系模式**：
```
factory(factory_no, factory_name, address)
product(product_no, product_name, price)
warehouse(warehouse_no, warehouse_name, address)
produce(factory_no, product_no, quantity)
主码：(factory_no, product_no)

store(product_no, warehouse_no, amount)
主码：(product_no, warehouse_no)
```
