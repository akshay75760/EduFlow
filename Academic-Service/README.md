# Academic Service

The Academic Service manages academic configuration, subjects, teacher-subject relationships and weekly timetable.

## Responsibilities

- Subject management.
- Class-subject mapping.
- Teacher-subject mapping.
- Timetable management.
- Timetable conflict detection.

## Core Entities

### Subject

```text
id
schoolId
name
code
description
status
```

### ClassSubject

```text
id
classId
subjectId
academicYearId
```

### TeacherSubject

```text
id
teacherId
subjectId
classId
academicYearId
```

### TimetableEntry

```text
id
classId
subjectId
teacherId
dayOfWeek
startTime
endTime
roomNumber
academicYearId
```

## Timetable Flow

```text
Principal
   |
   v
Select Class
   |
   v
Select Subject
   |
   v
Select Teacher
   |
   v
Select Day / Time
   |
   v
Validate Conflicts
   |
   +--> Conflict -> Reject
   |
   +--> Valid    -> Save
```

Conflict checks should cover:

- Teacher already occupied.
- Class already occupied.
- Room already occupied, if rooms are enforced.

## Main Dependencies

- Spring Web
- Spring Data JPA
- Spring Validation
- Spring Actuator
- MySQL
- Flyway
