# Attendance Service

The Attendance Service manages daily and subject-wise student attendance.

## Responsibilities

- Mark attendance.
- Update attendance.
- View student attendance.
- Subject-wise attendance.
- Overall attendance percentage.
- Monthly attendance reports.
- Low-attendance detection.
- Attendance events.

## Core Entity

### Attendance

```text
id
studentId
classId
sectionId
subjectId
teacherId
date
status
markedAt
updatedAt
```

Status:

```text
PRESENT
ABSENT
LATE
EXCUSED
```

## Attendance Flow

```text
Teacher
   |
   v
Select Class
   |
   v
Select Subject
   |
   v
Select Date
   |
   v
Student List
   |
   v
Mark Status
   |
   v
Validate Teacher/Class/Subject
   |
   v
Save Attendance
   |
   v
Publish Attendance Event
```

## Business Rules

- Teacher must be authorized for the class and subject.
- Student must belong to the selected class/section.
- Duplicate attendance for the same student/date/subject should be prevented.
- Attendance updates should be auditable.

## Notifications

If attendance crosses a configured low-attendance threshold:

```text
Attendance Service
      |
      v
Kafka
      |
      v
Notification Service
```

## Main Dependencies

- Spring Web
- Spring Data JPA
- Spring Validation
- Spring Kafka
- Spring Actuator
- MySQL
- Flyway
