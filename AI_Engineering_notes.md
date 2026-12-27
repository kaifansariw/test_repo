
# Field Notes: Building a Reliable API

A practical reference for designing, implementing, and maintaining a small HTTP API.

## 1. Purpose

An API provides a stable contract between clients and services. A good contract is predictable, documented, secure, and straightforward to test.

This guide uses a fictional reading-list service as its running example.

## 2. Define the Resources

Start by identifying the nouns in the domain:

- **Book** — a title saved by a user.
- **Collection** — a named group of books.
- **Member** — an authenticated account.
- **Review** — a member's notes and rating for a book.

Keep resource names consistent and use plural nouns in collection paths.

## 3. Example Routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/books` | List books |
| POST | `/api/books` | Add a book |
| GET | `/api/books/:id` | Read a book |
| PATCH | `/api/books/:id` | Update selected fields |
| DELETE | `/api/books/:id` | Delete a book |
| GET | `/api/collections` | List collections |
| POST | `/api/collections` | Create a collection |

Use the HTTP method to communicate the operation. Avoid creating a separate route for every possible action.

## 4. Request Validation

Never assume that incoming data is valid. Validate:

- Required fields.
- String lengths.
- Numeric ranges.
- Supported enum values.
- Identifier formats.
- Relationships between resources.

Return a useful client error when validation fails. Do not expose stack traces or internal database messages.

## 5. Response Shape

A successful response should have a consistent structure.

Example:

```json
{
  "data": {
    "id": "book_104",
    "title": "The Long Way Home",
    "status": "planned"
  }
}
```

An error response can include a stable code and a readable message:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The title field is required."
  }
}
```

Do not return private fields such as password hashes or internal access tokens.

## 6. Status Codes

| Code | Meaning | Typical use |
|---|---|---|
| 200 | OK | Successful read or update |
| 201 | Created | Resource created |
| 204 | No Content | Successful deletion |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Insufficient permission |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Duplicate or conflicting state |
| 422 | Unprocessable Content | Semantic validation failure |
| 500 | Internal Server Error | Unexpected server failure |

Choose status codes consistently and document any application-specific conventions.

## 7. Authentication and Authorization

Authentication answers, "Who is making this request?" Authorization answers, "What may this person do?"

A secure implementation should:

1. Verify credentials using a trusted password-hashing algorithm.
2. Issue short-lived access credentials where appropriate.
3. Validate credentials on protected routes.
4. Check resource ownership or role permissions.
5. Revoke sessions when users sign out or credentials are compromised.

Do not rely on a hidden button in the interface as an authorization control. Enforce permissions on the server.

## 8. Database Practices

- Use parameterized queries or a reputable ORM.
- Add indexes for common lookup patterns.
- Use transactions for multi-step changes.
- Define foreign-key relationships.
- Back up important data.
- Test migrations before production use.

Avoid storing values that can be derived reliably from existing records unless there is a clear performance reason.

## 9. Pagination and Filtering

Large collections should not be returned in a single response.

A simple query might look like:

```text
GET /api/books?page=2&limit=20&status=planned
```

Document the maximum page size and the meaning of each filter. For rapidly changing datasets, cursor pagination can provide more stable navigation than page numbers.

## 10. Logging and Monitoring

Useful logs help explain what happened without collecting unnecessary personal data.

Record:

- Request identifier.
- Route and HTTP method.
- Response status.
- Duration.
- Relevant service errors.

Never log passwords, session cookies, authorization headers, or complete payment details.

Monitor error rates, latency, availability, and database health. Set alerts for conditions that require action.

## 11. Testing Checklist

- [ ] A valid request succeeds.
- [ ] Missing required fields are rejected.
- [ ] Invalid identifiers are handled.
- [ ] Unknown resources return the documented error.
- [ ] Unauthorized requests are rejected.
- [ ] Users cannot access another user's private records.
- [ ] Duplicate operations are handled safely.
- [ ] Pagination boundaries work.
- [ ] Database failures do not expose secrets.
- [ ] Response formats remain consistent.

## 12. Versioning

Prefer additive changes when possible. If a change breaks existing clients, introduce a new API version and publish a migration plan.

A version can be represented in the path, such as `/api/v2/books`, or through a documented media-type strategy. Pick one approach and apply it consistently.

## 13. Release Process

Before releasing:

1. Review the change list.
2. Run formatting, linting, and tests.
3. Apply migrations in a staging environment.
4. Verify environment configuration.
5. Deploy a small release.
6. Check logs and health endpoints.
7. Keep a rollback plan available.

## 14. Documentation

Document the purpose of each endpoint, required permissions, parameters, request examples, response examples, and error cases. Keep documentation close to the code so it can be updated during review.

## 15. Final Principle

Reliable APIs are built through clear contracts and careful handling of failure. Keep the design small, validate at boundaries, enforce permissions on the server, and test behavior that matters to users.
