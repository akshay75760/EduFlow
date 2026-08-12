# Fee Service

The Fee Service manages school fee structures, student fees, payments and receipts.

## Responsibilities

- Fee structure.
- Class-level fee assignment.
- Student fee records.
- Outstanding balance.
- Payment records.
- Receipts.
- Due reminders.
- Payment events.

## Core Entities

### FeeStructure

```text
id
schoolId
academicYearId
classId
feeType
amount
dueDate
frequency
```

Fee types:

```text
TUITION
EXAMINATION
TRANSPORT
LIBRARY
LABORATORY
OTHER
```

### StudentFee

```text
id
studentId
feeStructureId
amount
discount
finalAmount
dueDate
status
```

### Payment

```text
id
studentFeeId
studentId
amount
paymentMethod
transactionReference
status
paidAt
```

## Fee Flow

```text
Principal / Accountant
        |
        v
Create Fee Structure
        |
        v
Assign to Class
        |
        v
Student Fee Records
        |
        v
Student Dashboard
```

## Payment Flow

```text
Student
   |
   v
Payment
   |
   v
Payment Gateway / Manual Payment
   |
   v
Fee Service
   |
   v
Payment SUCCESS
   |
   v
Receipt
   |
   v
FEE_PAID event
   |
   v
Notification Service
```

The first version can support:

```text
CASH
BANK_TRANSFER
ONLINE
```

Actual payment gateway integration can be added later.

## Main Dependencies

- Spring Web
- Spring Data JPA
- Spring Validation
- Spring Kafka
- Spring Actuator
- MySQL
- Flyway

