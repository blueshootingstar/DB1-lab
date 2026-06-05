# 数据库原理（一）实验 SQL 命令

- 除特殊说明外，以下命令默认使用 `school` 数据库。

## 实验二：查询部分，第 2 周

### 1. 验证 1000 万条以上记录时有索引和无索引的查询时间区别

该实验单独使用 `index_test` 测试数据库。记录尽量简单，只保留一个主键列和一个用于测试的普通整数列。记录简单会让插入和全表扫描更快一些，但无索引查询仍然需要扫描大量记录，所以 1000 万条数据依然可能耗时较长。

```sql
DROP DATABASE IF EXISTS index_test;
CREATE DATABASE index_test;
USE index_test;

CREATE TABLE digit (
    n INT PRIMARY KEY
);

INSERT INTO digit (n) VALUES
(0), (1), (2), (3), (4), (5), (6), (7), (8), (9);

CREATE TABLE simple_record (
    id INT PRIMARY KEY,
    v INT NOT NULL
);

INSERT INTO simple_record (id, v)
SELECT
    d6.n * 1000000 + d5.n * 100000 + d4.n * 10000 + d3.n * 1000 + d2.n * 100 + d1.n * 10 + d0.n + 1 AS id,
    d6.n * 1000000 + d5.n * 100000 + d4.n * 10000 + d3.n * 1000 + d2.n * 100 + d1.n * 10 + d0.n + 1 AS v
FROM digit d0, digit d1, digit d2, digit d3, digit d4, digit d5, digit d6;

SELECT COUNT(*) AS total_rows
FROM simple_record;

SELECT *
FROM simple_record
WHERE v = 9876543;

CREATE INDEX idx_simple_record_v ON simple_record (v);

SELECT *
FROM simple_record
WHERE v = 9876543;
```

### 2. 查询 2011 年这个时间点年龄大于 20 岁的男学生的学号与姓名

这里把时间点取为 `2011-01-01`，即进入 2011 年时已经大于 20 岁的男学生。

```sql
USE school;

SELECT student_id, name
FROM student
WHERE sex = '男'
  AND date_of_birth < '1991-01-01';
```

### 3. 检索刘晓明不学的课程的课程号

```sql
SELECT c.course_id
FROM course c
WHERE c.course_id NOT IN (
    SELECT cs.course_id
    FROM course_selection cs
    WHERE cs.student_id = (
        SELECT s.student_id
        FROM student s
        WHERE s.name = '刘晓明'
    )
);
```

### 4. 检索马小红老师所授课程的学年、学期、课程号、上课时间

```sql
SELECT
    CONCAT(c.semester DIV 100, '-', c.semester DIV 100 + 1) AS school_year,
    st.term,
    c.course_id,
    c.class_time
FROM class c, (
    SELECT 1 AS term_no, '秋季学期' AS term
    UNION
    SELECT 2 AS term_no, '春季学期' AS term
) st
WHERE c.staff_id = (
    SELECT t.staff_id
    FROM teacher t
    WHERE t.name = '马小红'
)
  AND c.semester MOD 100 = st.term_no;
```

### 5. 查询计算机学院男生总评成绩及格、教授开设的课程的课程号、课名、开课教师姓名

按开课教师升序，课程号降序排序。

```sql
SELECT DISTINCT
    c.course_id,
    c.course_name,
    t.name AS teacher_name
FROM student s, course_selection cs, course c, class cl, teacher t
WHERE s.student_id = cs.student_id
  AND cs.course_id = c.course_id
  AND cs.semester = cl.semester
  AND cs.course_id = cl.course_id
  AND cs.staff_id = cl.staff_id
  AND cl.staff_id = t.staff_id
  AND s.dept_id = (
      SELECT d.dept_id
      FROM department d
      WHERE d.dept_name = '计算机学院'
  )
  AND s.sex = '男'
  AND cs.score >= 60
  AND t.professional_ranks = '教授'
ORDER BY t.name ASC, c.course_id DESC;
```

### 6. 检索学号比张颖同学大，年龄比张颖同学小的同学学号、姓名

年龄更小等价于出生日期更晚。

```sql
SELECT student_id, name
FROM student
WHERE student_id > (
    SELECT student_id
    FROM student
    WHERE name = '张颖'
)
  AND date_of_birth > (
      SELECT date_of_birth
      FROM student
      WHERE name = '张颖'
  );
```

## 实验二：查询部分，第 3 周

### 1. 检索同时选修了 08305001 和 08305002 的学生学号和姓名

```sql
SELECT DISTINCT s.student_id, s.name
FROM student s, course_selection cs1, course_selection cs2
WHERE s.student_id = cs1.student_id
  AND s.student_id = cs2.student_id
  AND cs1.course_id = '08305001'
  AND cs2.course_id = '08305002';
```

### 2. 查询每个学生选课情况，包括没有选修课程的学生

```sql
SELECT
    s.student_id,
    s.name,
    cs.semester,
    cs.course_id,
    cs.staff_id,
    cs.score
FROM student s
LEFT JOIN course_selection cs
    ON s.student_id = cs.student_id
ORDER BY
    s.student_id,
    cs.semester,
    cs.course_id;
```

### 3. 检索所有课程都选修的学生的学号与姓名

```sql
SELECT s.student_id, s.name
FROM student s
WHERE NOT EXISTS (
    SELECT c.course_id
    FROM course c
    WHERE NOT EXISTS (
        SELECT cs.student_id
        FROM course_selection cs
        WHERE cs.student_id = s.student_id
          AND cs.course_id = c.course_id
    )
);
```

### 4. 检索选修课程包含 1106 同学所学全部课程的学生学号和姓名

思路：不存在这样一门课，这门课是 1106 学过的，但当前学生没有学过。只要找不到这种“缺少的课”，就说明当前学生包含了 1106 所学的全部课程。

```sql
SELECT s.student_id, s.name
FROM student s
WHERE NOT EXISTS (
    SELECT cs_1106.course_id
    FROM course_selection cs_1106
    WHERE cs_1106.student_id = '1106'
      AND NOT EXISTS (
          SELECT cs.student_id
          FROM course_selection cs
          WHERE cs.student_id = s.student_id
            AND cs.course_id = cs_1106.course_id
      )
);
```

### 5. 查询每门课程中分数最高的学生学号和学生姓名

```sql
SELECT
    cs.course_id,
    s.student_id,
    s.name,
    cs.score
FROM course_selection cs, student s
WHERE cs.student_id = s.student_id
  AND cs.score = (
      SELECT MAX(cs2.score)
      FROM course_selection cs2
      WHERE cs2.course_id = cs.course_id
  );
```

### 6. 查询年龄小于本学院平均年龄，且所有课程成绩都高于所选课程平均成绩的学生

输出学生学号、姓名和平均总评成绩，按年龄排序。这里年龄按当前日期计算，年龄小的排在前面。

```sql
SELECT
    s.student_id,
    s.name,
    ROUND(AVG(cs.score), 2) AS avg_score
FROM student s, course_selection cs
WHERE s.student_id = cs.student_id
  AND cs.score IS NOT NULL
  AND TIMESTAMPDIFF(YEAR, s.date_of_birth, CURRENT_DATE) < (
      SELECT AVG(TIMESTAMPDIFF(YEAR, s2.date_of_birth, CURRENT_DATE))
      FROM student s2
      WHERE s2.dept_id = s.dept_id
  )
  AND NOT EXISTS (
      SELECT cs1.student_id
      FROM course_selection cs1
      WHERE cs1.student_id = s.student_id
        AND cs1.score IS NOT NULL
        AND cs1.score <= (
            SELECT AVG(cs2.score)
            FROM course_selection cs2
            WHERE cs2.course_id = cs1.course_id
              AND cs2.score IS NOT NULL
        )
  )
GROUP BY s.student_id, s.name, s.date_of_birth
ORDER BY s.date_of_birth DESC;
```

## 实验二：视图和数据操作部分，第 4 周

### 1. 建立计算机学院总评不及格成绩学生的视图

包括学生学号、姓名、性别、手机、所选课程和成绩。

```sql
CREATE VIEW v_computer_failed_student AS
SELECT
    s.student_id,
    s.name,
    s.sex,
    s.mobile_phone,
    c.course_name,
    cs.score
FROM student s, course_selection cs, course c
WHERE s.student_id = cs.student_id
  AND cs.course_id = c.course_id
  AND s.dept_id = (
      SELECT d.dept_id
      FROM department d
      WHERE d.dept_name = '计算机学院'
  )
  AND cs.score < 60;

SELECT *
FROM v_computer_failed_student;
```

### 2. 在选课表中插入记录，使每个学生都选修每门已开课程

对每门课程选择一条已有开课记录作为插入来源，新增记录成绩为 `NULL`。

```sql
INSERT INTO course_selection (student_id, semester, course_id, staff_id, score)
SELECT
    s.student_id,
    (
        SELECT cl.semester
        FROM class cl
        WHERE cl.course_id = c.course_id
        ORDER BY cl.semester, cl.staff_id
        LIMIT 1
    ) AS semester,
    c.course_id,
    (
        SELECT cl.staff_id
        FROM class cl
        WHERE cl.course_id = c.course_id
        ORDER BY cl.semester, cl.staff_id
        LIMIT 1
    ) AS staff_id,
    NULL AS score
FROM student s, course c
WHERE EXISTS (
    SELECT cl.course_id
    FROM class cl
    WHERE cl.course_id = c.course_id
)
  AND NOT EXISTS (
      SELECT cs.student_id
      FROM course_selection cs
      WHERE cs.student_id = s.student_id
        AND cs.course_id = c.course_id
  );
```

### 3. 求年龄大于所有女同学年龄的男学生姓名和年龄

```sql
SELECT
    name,
    TIMESTAMPDIFF(YEAR, date_of_birth, CURRENT_DATE) AS age
FROM student
WHERE sex = '男'
  AND date_of_birth < ALL (
      SELECT date_of_birth
      FROM student
      WHERE sex = '女'
  );
```

### 4. 修改 08305001 课程成绩

若成绩小于等于 75 分时提高 5%，若成绩大于 75 分时提高 4%。

```sql
UPDATE course_selection
SET score = LEAST(100, ROUND(score * 1.04, 2))
WHERE course_id = '08305001'
  AND score > 75;

UPDATE course_selection
SET score = LEAST(100, ROUND(score * 1.05, 2))
WHERE course_id = '08305001'
  AND score <= 75
  AND score IS NOT NULL;

SELECT *
FROM course_selection
WHERE course_id = '08305001'
ORDER BY student_id;
```

### 5. 删除没有开课的学院

先找出没有任何开课记录的学院，再删除这些学院下没有被开课引用的课程，最后删除没有学生、教师、课程引用的学院。

```sql
CREATE TEMPORARY TABLE tmp_no_class_dept AS
SELECT d.dept_id
FROM department d
WHERE NOT EXISTS (
    SELECT c.course_id
    FROM course c, class cl
    WHERE c.dept_id = d.dept_id
      AND c.course_id = cl.course_id
);

DELETE FROM course
WHERE dept_id IN (
    SELECT dept_id
    FROM tmp_no_class_dept
);

DELETE FROM department
WHERE dept_id IN (
    SELECT dept_id
    FROM tmp_no_class_dept
)
  AND NOT EXISTS (
      SELECT s.student_id
      FROM student s
      WHERE s.dept_id = department.dept_id
  )
  AND NOT EXISTS (
      SELECT t.staff_id
      FROM teacher t
      WHERE t.dept_id = department.dept_id
  );

DROP TEMPORARY TABLE tmp_no_class_dept;

SELECT *
FROM department;
```

### 6. 查询优、良、中、及格、不及格学生人数

这里先计算每个学生的平均成绩，再按平均成绩划分等级。

```sql
SELECT
    COUNT(IF(avg_score >= 90, 1, NULL)) AS 优,
    COUNT(IF(avg_score >= 80 AND avg_score < 90, 1, NULL)) AS 良,
    COUNT(IF(avg_score >= 70 AND avg_score < 80, 1, NULL)) AS 中,
    COUNT(IF(avg_score >= 60 AND avg_score < 70, 1, NULL)) AS 及格,
    COUNT(IF(avg_score < 60, 1, NULL)) AS 不及格
FROM (
    SELECT student_id, AVG(score) AS avg_score
    FROM course_selection
    WHERE score IS NOT NULL
    GROUP BY student_id
) student_avg_score;
```
