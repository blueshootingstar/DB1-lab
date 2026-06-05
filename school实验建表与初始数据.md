# school 实验建表与初始数据

下面的 SQL 用于创建 `school` 实验库中的 6 张表、索引，以及插入一组适合文档中实验查询展示的数据。

- 数据在原始文档基础上做了少量调整，目标是让查询不仅查得出结果，还能体现排序、包含未选课学生等要求。
- 默认数据库已经存在：`school`

## 0. 准备与清理

```sql
USE school;

DROP TABLE IF EXISTS course_selection;
DROP TABLE IF EXISTS class;
DROP TABLE IF EXISTS course;
DROP TABLE IF EXISTS teacher;
DROP TABLE IF EXISTS student;
DROP TABLE IF EXISTS department;
```

## 1. 表2：院系表 department

```sql
CREATE TABLE department (
    dept_id CHAR(2) PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL,
    address VARCHAR(100) NOT NULL,
    phone_code VARCHAR(20) NOT NULL
);
```

## 2. 表1：学生表 student

```sql
CREATE TABLE student (
    student_id CHAR(4) PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    sex ENUM('男', '女') NOT NULL,
    date_of_birth DATE NOT NULL,
    native_place VARCHAR(50) NOT NULL,
    mobile_phone VARCHAR(20) NOT NULL,
    dept_id CHAR(2) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT '正常',
    FOREIGN KEY (dept_id) REFERENCES department(dept_id)
);
```

## 3. 表3：教师表 teacher

```sql
CREATE TABLE teacher (
    staff_id CHAR(4) PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    sex ENUM('男', '女') NOT NULL,
    date_of_birth DATE NOT NULL,
    professional_ranks VARCHAR(20) NOT NULL,
    salary DECIMAL(10,2) NOT NULL,
    dept_id CHAR(2) NOT NULL,
    FOREIGN KEY (dept_id) REFERENCES department(dept_id)
);
```

## 4. 表4：课程表 course

```sql
CREATE TABLE course (
    course_id CHAR(8) PRIMARY KEY,
    course_name VARCHAR(50) NOT NULL,
    credit DECIMAL(3,1) NOT NULL DEFAULT 4.0,
    credit_hours INT NOT NULL DEFAULT 40,
    dept_id CHAR(2) NOT NULL,
    FOREIGN KEY (dept_id) REFERENCES department(dept_id)
);
```

## 5. 表5：开课表 class

```sql
CREATE TABLE class (
    semester CHAR(6) NOT NULL,
    course_id CHAR(8) NOT NULL,
    staff_id CHAR(4) NOT NULL,
    class_time VARCHAR(50) NOT NULL,
    PRIMARY KEY (semester, course_id, staff_id),
    FOREIGN KEY (course_id) REFERENCES course(course_id),
    FOREIGN KEY (staff_id) REFERENCES teacher(staff_id)
);
```

## 6. 表6：选课表 course_selection

```sql
CREATE TABLE course_selection (
    student_id CHAR(4) NOT NULL,
    semester CHAR(6) NOT NULL,
    course_id CHAR(8) NOT NULL,
    staff_id CHAR(4) NOT NULL,
    score DECIMAL(5,2) NULL,
    PRIMARY KEY (student_id, semester, course_id, staff_id),
    FOREIGN KEY (student_id) REFERENCES student(student_id),
    FOREIGN KEY (semester, course_id, staff_id)
        REFERENCES class(semester, course_id, staff_id),
    CHECK (score IS NULL OR (score >= 1 AND score <= 100))
);
```

## 7. 索引

```sql
CREATE INDEX idx1 ON student (dept_id ASC, name DESC);
CREATE INDEX idx2 ON course (course_name);
```

## 8. 表2：院系表 department 初始数据

```sql
INSERT INTO department (dept_id, dept_name, address, phone_code) VALUES
('01', '计算机学院', '上大东校区三号楼', '65347567'),
('02', '通讯学院', '上大东校区二号楼', '65341234'),
('03', '材料学院', '上大东校区四号楼', '65347890'),
('04', '外语学院', '上大东校区五号楼', '65340000');
```

## 9. 表1：学生表 student 初始数据

```sql
INSERT INTO student (
    student_id, name, sex, date_of_birth, native_place, mobile_phone, dept_id, status
) VALUES
('1101', '李明',   '男', '1993-03-06', '上海', '13613005486', '02', '正常'),
('1102', '刘晓明', '男', '1992-12-08', '安徽', '18913457890', '01', '正常'),
('1103', '张颖',   '女', '1993-01-05', '江苏', '18826490423', '01', '正常'),
('1104', '刘晶晶', '女', '1994-11-06', '上海', '13331934111', '01', '正常'),
('1105', '刘成刚', '男', '1990-06-07', '上海', '18015872567', '01', '正常'),
('1106', '李二丽', '女', '1993-05-04', '江苏', '18107620945', '01', '正常'),
('1107', '张晓峰', '男', '1992-08-16', '浙江', '13912341078', '01', '正常');
```

## 10. 表3：教师表 teacher 初始数据

```sql
INSERT INTO teacher (
    staff_id, name, sex, date_of_birth, professional_ranks, salary, dept_id
) VALUES
('0101', '陈迪茂', '男', '1983-03-06', '教授', 7567.00, '01'),
('0102', '马小红', '女', '1992-12-08', '教授', 5845.00, '01'),
('0201', '张心颖', '女', '1970-01-05', '教授', 9200.00, '02'),
('0103', '吴宝钢', '男', '1990-11-06', '讲师', 5554.00, '01');
```

## 11. 表4：课程表 course 初始数据

```sql
INSERT INTO course (
    course_id, course_name, credit, credit_hours, dept_id
) VALUES
('08305001', '离散数学',   4.0, 40, '01'),
('08305002', '数据库原理', 4.0, 50, '01'),
('08305003', '数据结构',   4.0, 50, '01'),
('08305004', '系统结构',   6.0, 60, '01'),
('08301001', '分子物理学', 4.0, 40, '03'),
('08302001', '通信学',     3.0, 30, '02');
```

## 12. 表5：开课表 class 初始数据

```sql
INSERT INTO class (
    semester, course_id, staff_id, class_time
) VALUES
('201201', '08305001', '0103', '星期三5-8'),
('201202', '08305002', '0101', '星期三1-4'),
('201202', '08305002', '0102', '星期三1-4'),
('201202', '08305002', '0103', '星期三1-4'),
('201202', '08305003', '0102', '星期五5-8'),
('201301', '08305004', '0101', '星期二1-4'),
('201301', '08305001', '0102', '星期一5-8'),
('201302', '08302001', '0201', '星期一5-8'),
('201302', '08301001', '0201', '星期四1-4');
```

## 13. 表6：选课表 course_selection 初始数据

```sql
INSERT INTO course_selection (
    student_id, semester, course_id, staff_id, score
) VALUES
('1101', '201201', '08305001', '0103', 55.00),

('1102', '201201', '08305001', '0103', 87.00),
('1102', '201202', '08305002', '0101', 82.00),
('1102', '201202', '08305003', '0102', 58.00),
('1102', '201301', '08305004', '0101', 58.00),
('1102', '201301', '08305001', '0102', 88.00),
('1102', '201302', '08302001', '0201', 80.00),

('1103', '201201', '08305001', '0103', 56.00),
('1103', '201202', '08305002', '0102', 75.00),
('1103', '201202', '08305003', '0102', 84.00),
('1103', '201301', '08305001', '0102', NULL),
('1103', '201301', '08305004', '0101', NULL),

('1104', '201201', '08305001', '0103', 88.00),
('1104', '201202', '08305002', '0101', 90.00),
('1104', '201202', '08305003', '0102', 90.00),
('1104', '201301', '08305004', '0101', 95.00),
('1104', '201302', '08302001', '0201', 92.00),
('1104', '201302', '08301001', '0201', 93.00),

('1106', '201201', '08305001', '0103', 85.00),
('1106', '201202', '08305002', '0103', 89.00),

('1107', '201201', '08305001', '0103', 90.00),
('1107', '201202', '08305003', '0102', 79.00),
('1107', '201301', '08305004', '0101', 40.00),
('1107', '201301', '08305001', '0102', 55.00),
('1107', '201302', '08301001', '0201', 60.00);
```
