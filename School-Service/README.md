# School Service

The School Service owns the organizational structure of the school.

## Responsibilities

- School management.
- Academic year management.
- Classes.
- Sections.
- Student profiles.
- Teacher profiles.
- Student-class assignment.
- Teacher-class relationships.

## Core Entities

### School

```text
id
name
code
address
phone
email
principalId
status
createdAt
```

### AcademicYear

```text
id
schoolId
name
startDate
endDate
status
```

### SchoolClass

```text
id
schoolId
name
grade
academicYearId
```

### Section

```text
id
classId
name
capacity
```

### StudentProfile

```text
id
userId
admissionNumber
firstName
lastName
dateOfBirth
gender
phone
address
classId
sectionId
academicYearId
status
```

### TeacherProfile

```text
id
userId
employeeNumber
firstName
lastName
phone
qualification
joiningDate
status
```

## Flow

```text
Principal
   |
   +--> Create Academic Year
   |
   +--> Create Classes
   |
   +--> Create Sections
   |
   +--> Manage Teachers
   |
   +--> Manage Students
```

## Main Dependencies

- Spring Web
- Spring Data JPA
- Spring Validation
- Spring Actuator
- MySQL
- Flyway

## Rules

- A student belongs to a valid class/section for an academic year.
- A teacher profile references the authenticated user identity from Auth Service.
- Cross-service database foreign keys should not be used.
- Backend authorization must verify school ownership.
