# Examination Service

The Examination Service manages examinations, schedules, marks and published results.

## Responsibilities

- Create examinations.
- Schedule subject exams.
- Publish exam schedules.
- Enter marks.
- Calculate results.
- Publish results.
- Student result viewing.

## Core Entities

### Exam

```text
id
schoolId
name
academicYearId
startDate
endDate
status
```

### ExamSubject

```text
id
examId
classId
subjectId
examDate
startTime
endTime
maximumMarks
passingMarks
roomNumber
```

### ExamResult

```text
id
examSubjectId
studentId
marksObtained
grade
remarks
publishedAt
```

## Exam Flow

```text
Principal
   |
   v
Create Exam
   |
   v
Add Classes / Subjects
   |
   v
Set Dates and Times
   |
   v
Publish Schedule
   |
   v
Students receive notification
```

## Result Flow

```text
Teacher
   |
   v
Enter Marks
   |
   v
Validate Marks
   |
   v
Save Result
   |
   v
Publish Results
   |
   v
Student Dashboard
```

## Business Rules

- Marks cannot exceed maximum marks.
- Student must belong to the exam class.
- Only authorized teachers can enter marks.
- Results should not become visible until published.
- Published results should be auditable.

## Main Dependencies

- Spring Web
- Spring Data JPA
- Spring Validation
- Spring Kafka
- Spring Actuator
- MySQL
- Flyway
