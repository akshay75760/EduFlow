# Auth Service

The Auth Service owns authentication, authorization and user onboarding.

## Responsibilities

- Principal bootstrap registration.
- Teacher registration.
- Student registration.
- Approver selection and validation.
- Approval/rejection workflow.
- Login.
- JWT access tokens.
- Refresh tokens.
- Password hashing.
- RBAC.
- Registration audit.
- Future ML-DSA authentication/approval features.

## Roles

```text
PRINCIPAL
TEACHER
STUDENT
```

Additional roles can be introduced later.

## Core Entities

### User

```text
id
username
email
passwordHash
role
status
schoolId
createdAt
updatedAt
lastLoginAt
```

### RegistrationRequest

```text
id
fullName
email
phone
requestedRole
schoolId
approverId
status
createdAt
updatedAt
approvedAt
rejectedAt
```

### ApprovalAudit

```text
id
registrationRequestId
approverId
action
timestamp
remarks
```

## Registration Flow

```text
Applicant
   |
   v
Registration Request
   |
   v
Validate role + school + approver
   |
   v
PENDING_APPROVAL
   |
   v
Notification event
   |
   v
Selected Approver
   |
   +--> APPROVE --> Create/activate account
   |
   +--> REJECT  --> Reject request
```

Only the selected authorized approver should be allowed to act on a request.

## Principal Bootstrap

Initial principal onboarding can use a controlled bootstrap credential. The credential should be managed outside source control and treated as a bootstrap mechanism, not a permanent hard-coded secret.

Future security layers:

- ML-DSA challenge/response.
- ML-DSA approval signatures.
- Key rotation.
- MFA.
- Device binding.

## Main Dependencies

- Spring Web
- Spring Security
- Spring Data JPA
- Spring Validation
- Spring Actuator
- Spring Kafka
- MySQL
- Flyway
- JWT library
- Bouncy Castle PQC components for ML-DSA integration

## Important Security Rules

- Never store plaintext passwords.
- Never store private ML-DSA keys in the database.
- Never commit secrets to Git.
- Validate approver authorization on the backend.
- Enforce resource-level authorization in addition to role checks.
- Expire and invalidate temporary registration credentials/tokens.
- Keep authentication and registration audit records.
