# Event Booking API

A REST API for managing events and participant registrations, built with Go, Gin, and SQLite.

## Stack

- **Go** + **Gin** — HTTP server and routing
- **SQLite** — database (via `go-sqlite3`)
- **JWT** — authentication

## Project Structure

```
.
├── main.go          # Entry point
├── db/              # Database initialization and connection
├── models/          # Event and User models (SQL queries)
├── routes/          # HTTP route handlers
├── middlewares/     # JWT authentication middleware
├── utils/           # Password hashing, JWT helpers
└── api-test/        # HTTP files for endpoint testing
```

## Getting Started

```bash
go run main.go
```

The server starts at `http://localhost:8080`.

## API

### Authentication

| Method | Path    | Description              |
|--------|---------|--------------------------|
| POST   | /signup | Register a new user      |
| POST   | /login  | Log in, returns a JWT    |

### Events

| Method | Path          | Auth | Description                    |
|--------|---------------|------|--------------------------------|
| GET    | /events       |      | List all events                |
| GET    | /events/:id   |      | Get a single event             |
| POST   | /events       | ✓    | Create an event                |
| PUT    | /events/:id   | ✓    | Update an event (owner only)   |
| DELETE | /events/:id   | ✓    | Delete an event (owner only)   |

### Event Registration

| Method | Path                  | Auth | Description             |
|--------|-----------------------|------|-------------------------|
| POST   | /events/:id/register  | ✓    | Register for an event   |
| DELETE | /events/:id/register  | ✓    | Cancel registration     |

Protected routes require the header:

```
Authorization: <token>
```

## Request Examples

Ready-to-use `.http` files are in the `api-test/` folder, compatible with the JetBrains HTTP Client and VS Code REST Client.

```bash
# Sign up
POST /signup
{"email": "user@example.com", "password": "secret"}

# Create an event
POST /events
Authorization: <token>
{"name": "Go Meetup", "description": "...", "location": "Almaty", "dateTime": "2026-08-01T18:00:00Z"}
```
