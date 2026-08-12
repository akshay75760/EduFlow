# Notification Service

The Notification Service provides asynchronous and real-time notifications for EduFlow.

## Responsibilities

- Consume domain events from Kafka.
- Create in-app notifications.
- Deliver WebSocket notifications.
- Deliver WhatsApp notifications.
- Deliver email notifications.
- Track notification status.
- Retry failed deliveries.
- Prevent duplicate notification processing.

## Core Entity

### Notification

```text
id
userId
type
title
message
referenceId
referenceType
channel
status
createdAt
readAt
```

Types:

```text
ASSIGNMENT
ATTENDANCE
EXAM
FEE
TIMETABLE
ANNOUNCEMENT
REGISTRATION
```

Channels:

```text
IN_APP
WEBSOCKET
WHATSAPP
EMAIL
```

## Architecture

```text
Domain Service
      |
      v
Kafka Event
      |
      v
Notification Service
      |
      +--> Database
      |
      +--> WebSocket
      |
      +--> WhatsApp Provider
      |
      +--> Email Provider
```

Business services must not directly depend on WhatsApp or email APIs.

## Provider Abstraction

Use a provider interface:

```text
NotificationProvider
    |
    +--> WebSocketNotificationProvider
    +--> WhatsAppNotificationProvider
    +--> EmailNotificationProvider
```

This keeps external messaging providers replaceable.

## Example Event

```json
{
  "eventId": "uuid",
  "eventType": "ASSIGNMENT_CREATED",
  "timestamp": "2026-08-13T10:00:00Z",
  "source": "assignment-service",
  "version": 1,
  "payload": {
    "assignmentId": 1001,
    "classId": 10,
    "subjectId": 5
  }
}
```

## Reliability

The service should support:

- Idempotent event processing.
- Retry for temporary failures.
- Failed notification tracking.
- Dead-letter handling for unrecoverable events.
- Delivery status tracking.

## WhatsApp

Use an official WhatsApp Business/API integration for production. Keep provider-specific code behind the notification provider interface.

## Main Dependencies

- Spring Web
- Spring Data JPA
- Spring Kafka
- Spring WebSocket
- Spring Actuator
- MySQL
- Flyway
- Provider SDK/API client as required
