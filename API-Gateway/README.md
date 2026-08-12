# API Gateway

The API Gateway is the single public entry point for the EduFlow backend.

## Responsibilities

- Route client requests to internal services.
- Apply gateway-level authentication filters.
- Handle CORS.
- Generate/propagate correlation and tracing identifiers.
- Apply rate limiting where required.
- Prevent direct public access to internal services.
- Provide a consistent API entry point.

## Routing

```text
/api/v1/auth/**          -> Auth Service
/api/v1/schools/**       -> School Service
/api/v1/academic/**      -> Academic Service
/api/v1/attendance/**    -> Attendance Service
/api/v1/assignments/**   -> Assignment Service
/api/v1/exams/**         -> Examination Service
/api/v1/fees/**          -> Fee Service
/api/v1/notifications/** -> Notification Service
/api/v1/files/**         -> File Service
```

## Main Dependencies

- Spring Cloud Gateway
- Spring Boot Actuator
- Spring Security
- Redis (for rate limiting when enabled)

## Key Flow

```text
React
  |
  v
API Gateway
  |
  +--> Authentication / gateway filters
  |
  +--> Route request
  |
  v
Internal Service
```

The gateway should not contain business logic.

## Future Enhancements

- Redis rate limiting.
- Centralized request tracing.
- Circuit breaker.
- Service discovery if required.
- API versioning policies.
