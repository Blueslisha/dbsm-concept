# ER图速成攻略

> 考试占比：25分

---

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

## 八、典型例题精讲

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

---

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

---

### 例题3：学生选课系统

**需求**：
- 学生：学号、姓名、性别、年龄
- 课程：课程号、课程名、学分
- 教师：工号、姓名、职称
- 院系：院系号、院系名、地址
- 一个学生可选多门课，一门课可被多个学生选（m:n），选课属性：成绩
- 一个教师可教多门课，一门课可由多个教师教（m:n），授课属性：学期、年份
- 一个院系有多个教师，一个教师只属于一个院系（1:n）
- 一个学生只属于一个院系，一个院系有多个学生（1:n）

**ER图**：
```
┌─────────┐         ┌─────────┐         ┌─────────┐
│ student │───m:n───│  takes  │───m:n───│ course  │
│ ID (PK) │         └─────────┘         │course_id│
│ name    │              │             │ title   │
│ gender  │              │             │ credits │
│ age     │              │             └─────────┘
└────┬────┘              │
     │ 1:n               │
     │                   │
┌────┴────┐         ┌───┴───┐
│department│         │teaches│
│dept_no  │         │semester│
│dept_name│         │year   │
│address  │         └───┬───┘
└────┬────┘             │
     │ 1:n              │
     │                  │
┌────┴────┐             │
│instructor│◄───────────┘
│ID (PK)  │
│name     │
│title    │
└─────────┘
```

**关系模式**：
```
student(ID, name, gender, age, dept_no)
course(course_id, title, credits)
instructor(ID, name, title, dept_no)
dept(dept_no, dept_name, address)
takes(ID, course_id, semester, year, grade)
teaches(instructor_id, course_id, semester, year)
```

---

### 例题4：医院管理系统

**需求**：
- 科室：科室号、科室名、科室地址
- 医生：工号、姓名、职称
- 病人：病历号、姓名、性别、年龄
- 药品：药品号、药品名、价格
- 一个医生属于一个科室，一个科室有多个医生（1:n）
- 一个医生可看多个病人，一个病人可由多个医生看诊（m:n），看诊属性：看诊日期、诊断结果
- 一个病人可服用多种药品，一种药品可被多个病人服用（m:n），服用属性：剂量、服用天数

**ER图**：
```
┌──────────┐         ┌──────────┐         ┌──────────┐
│  doctor  │───1:n───│department│         │ patient  │
│ ID (PK)  │         │dept_no   │         │record_no │
│ name     │         │dept_name │         │ name     │
│ title    │         │address   │         │ gender   │
└────┬─────┘         └──────────┘         │ age      │
     │                                     └────┬─────┘
     │ m:n                                      │
     │                                          │
┌────┴─────┐                                   │
│  treats  │                                   │
│ date     │                                   │
│ diagnosis│                                   │
└────┬─────┘                                   │
     │ m:n                                      │
     │                                          │
┌────┴─────┐         ┌──────────┐              │
│  takes   │───m:n───│ medicine │◄─────────────┘
│ dosage   │         │ drug_no  │
│ days     │         │ drug_name│
└──────────┘         │ price    │
                     └──────────┘
```

**关系模式**：
```
dept(dept_no, dept_name, address)
doctor(ID, name, title, dept_no)
patient(record_no, name, gender, age)
medicine(drug_no, drug_name, price)
treats(doctor_id, patient_id, date, diagnosis)
takes(patient_id, drug_no, dosage, days)
```

---

### 例题5：电商系统

**需求**：
- 用户：用户ID、用户名、密码、电话、地址
- 商品：商品ID、商品名、价格、库存量
- 订单：订单号、下单时间、总金额
- 一个用户可下多个订单，一个订单只属于一个用户（1:n）
- 一个订单可包含多个商品，一个商品可出现在多个订单中（m:n），包含属性：数量、单价
- 商品有分类：分类ID、分类名，一个分类有多个商品，一个商品属于一个分类（1:n）

**ER图**：
```
┌─────────┐         ┌─────────┐         ┌─────────┐
│  user   │───1:n───│  order  │───m:n───│ product │
│user_id  │         │order_no │         │prod_id  │
│username │         │date    │         │prod_name│
│phone    │         │total   │         │price    │
│address  │         └────┬────┘         │stock    │
└─────────┘              │              └────┬────┘
                         │                   │
                    ┌─────┴─────┐            │
                    │ contains  │            │
                    │ quantity  │            │
                    │ unit_price│            │
                    └───────────┘            │
                                             │
                                        ┌────┴────┐
                                        │category │
                                        │cat_id   │
                                        │cat_name │
                                        └─────────┘
```

**关系模式**：
```
user(user_id, username, password, phone, address)
category(cat_id, cat_name)
product(prod_id, prod_name, price, stock, cat_id)
order(order_no, user_id, date, total)
contains(order_no, prod_id, quantity, unit_price)
```

---

### 例题6：学校教务系统

**需求**：
- 学生：学号、姓名、性别、出生日期
- 班级：班级号、班级名、入学年份
- 课程：课程号、课程名、学分
- 教师：工号、姓名、职称
- 一个学生属于一个班级，一个班级有多个学生（1:n）
- 一个班级有多个课程，一个课程可被多个班级选（m:n），选课属性：学期
- 一个教师可教多门课，一门课可由多个教师教（m:n），授课属性：学期、教室
- 学生选课：一个学生可选多门课，一门课可被多个学生选（m:n），选课属性：成绩

**ER图**：
```
┌─────────┐         ┌─────────┐         ┌─────────┐
│ student │───1:n───│  class  │───m:n───│ course  │
│ ID (PK) │         │class_no │         │course_id│
│ name    │         │name    │         │ title   │
│ gender  │         │year    │         │ credits │
│birthdate│         └────┬────┘         └────┬────┘
└─────────┘              │                   │
                         │ m:n               │ m:n
                    ┌─────┴─────┐        ┌───┴───┐
                    │  selects  │        │teaches│
                    │ semester │        │semester│
                    └──────────┘        │room   │
                                        └───┬───┘
                                            │
                                       ┌────┴────┐
                                       │instructor│
                                       │ID (PK)  │
                                       │name     │
                                       │title    │
                                       └─────────┘
```

**关系模式**：
```
class(class_no, name, year)
student(ID, name, gender, birthdate, class_no)
course(course_id, title, credits)
instructor(ID, name, title)
selects(class_no, course_id, semester)
teaches(instructor_id, course_id, semester, room)
enrolls(ID, course_id, semester, grade)
```

---

### 例题7：图书出版系统

**需求**：
- 作者：作者号、姓名、国籍
- 出版社：出版社号、出版社名、地址
- 图书：书号、书名、出版日期、价格
- 一个作者可写多本书，一本书可由多个作者合写（m:n），写作属性：排名
- 一个出版社可出版多本书，一本书由一个出版社出版（1:n）
- 一个读者可借多本书，一本书可被多个读者借（m:n），借阅属性：借阅日期、归还日期

**ER图**：
```
┌─────────┐         ┌─────────┐         ┌─────────┐
│ author  │───m:n───│  write  │───m:n───│  book   │
│author_id│         │rank     │         │book_no  │
│ name    │         └─────────┘         │ title   │
│country  │                             │ date   │
└─────────┘                             │ price   │
                                        └────┬────┘
                                             │
                                        ┌────┴────┐
                                        │publisher│
                                        │pub_no   │
                                        │pub_name │
                                        │address  │
                                        └─────────┘
```

**关系模式**：
```
author(author_id, name, country)
publisher(pub_no, pub_name, address)
book(book_no, title, date, price, pub_no)
write(author_id, book_no, rank)
reader(reader_id, name, phone)
borrow(reader_id, book_no, borrow_date, return_date)
```

---

### 例题8：酒店管理系统

**需求**：
- 客户：客户ID、姓名、电话、身份证
- 房间：房间号、类型、价格、状态
- 员工：工号、姓名、职位
- 一个客户可预订多个房间，一个房间可被多个客户预订（m:n），预订属性：入住日期、退房日期
- 一个员工可服务多个房间，一个房间可由多个员工服务（m:n），服务属性：服务日期、服务内容
- 房间类型：类型ID、类型名、床位数、描述

**ER图**：
```
┌─────────┐         ┌─────────┐         ┌─────────┐
│ customer│───m:n───│  book   │───m:n───│  room   │
│cust_id  │         │check_in │         │room_no  │
│ name    │         │check_out│         │ type    │
│ phone   │         └─────────┘         │ price   │
│ id_card │                             │ status  │
└─────────┘                             └────┬────┘
                                             │
                                        ┌────┴────┐
                                        │room_type│
                                        │type_id  │
                                        │type_name│
                                        │beds     │
                                        └─────────┘
```

**关系模式**：
```
customer(cust_id, name, phone, id_card)
room_type(type_id, type_name, beds, description)
room(room_no, type_id, price, status)
book(cust_id, room_no, check_in, check_out)
```

---

### 例题9：航空公司系统

**需求**：
- 机场：机场代码、机场名、城市
- 航班：航班号、起飞时间、到达时间
- 飞机：飞机编号、型号、座位数
- 乘客：乘客ID、姓名、电话
- 一个机场有多个航班起飞，一个航班从一个机场起飞（1:n）
- 一个机场有多个航班到达，一个航班到达一个机场（1:n）
- 一个航班由一架飞机执飞，一架飞机可执飞多个航班（1:n）
- 一个乘客可乘坐多个航班，一个航班有多个乘客（m:n），乘坐属性：座位号、票价

**ER图**：
```
┌─────────┐         ┌─────────┐         ┌─────────┐
│ airport │───1:n───│ depart  │───m:n───│ flight  │
│ code    │         │         │         │flight_no│
│ name    │         └─────────┘         │dep_time │
│ city    │                             │arr_time │
└─────────┘                             └────┬────┘
     │                                       │
     │ 1:n                                   │ 1:n
     │                                       │
     │                                  ┌────┴────┐
     │                                  │ airplane│
     │                                  │plane_no │
     │                                  │model   │
     │                                  │seats   │
     │                                  └─────────┘
     │
┌────┴────┐
│ arrive  │
└─────────┘
```

**关系模式**：
```
airport(code, name, city)
airplane(plane_no, model, seats)
flight(flight_no, dep_time, arr_time, dep_airport, arr_airport, plane_no)
passenger(pass_id, name, phone)
ticket(pass_id, flight_no, seat_no, price)
```

---

### 例题10：银行系统

**需求**：
- 客户：客户号、姓名、电话、地址
- 账户：账户号、余额、开户日期
- 支行：支行号、支行名、地址
- 一个客户可拥有多个账户，一个账户属于一个客户（1:n）
- 一个支行有多个账户，一个账户属于一个支行（1:n）
- 一个客户可向另一个客户转账，转账属性：金额、时间

**ER图**：
```
┌─────────┐         ┌─────────┐         ┌─────────┐
│ customer│───1:n───│ account │───1:n───│ branch  │
│cust_id  │         │acc_no   │         │branch_no│
│ name    │         │balance  │         │name    │
│ phone   │         │open_date│         │address │
│ address │         └─────────┘         └─────────┘
└────┬────┘
     │
     │ m:n
     │
┌────┴────┐
│transfer│
│amount  │
│time    │
└─────────┘
```

**关系模式**：
```
customer(cust_id, name, phone, address)
branch(branch_no, name, address)
account(acc_no, balance, open_date, cust_id, branch_no)
transfer(from_acc, to_acc, amount, time)
```
