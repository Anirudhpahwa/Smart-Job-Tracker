# Smart Job Tracker (Backend)

A production-style backend system for tracking job applications and generating analytics insights. Built using Django REST Framework with authentication, filtering, and asynchronous background processing.

---

## Overview

Smart Job Tracker allows users to:

* Track job applications
* Update application status (applied, interview, rejected, offer)
* Filter and search applications
* View analytics such as response rate and interview conversion

This project focuses on building a scalable backend system rather than a user interface.

---

## Tech Stack

* Backend: Django, Django REST Framework
* Database: PostgreSQL
* Authentication: JWT (SimpleJWT)
* Async Processing: Celery (worker and beat)
* Message Broker: Redis
* Containerization: Docker Compose

---

## Features

### Authentication

* User registration and login
* JWT-based authentication
* Protected API routes

---

### Job Management APIs

* Create, update, and delete job applications
* Retrieve user-specific job data
* Pagination support

---

### Filtering and Search

* Filter by status
* Search by company name or role
* Filter by applied date range
* Sorting support

---

### Analytics Engine

* Total applications
* Response rate
* Interview conversion rate
* Average response time

---

### Background Processing

* Manual recompute is queued in Redis and processed by a Celery worker
* Celery beat recomputes weekly analytics for all users daily at 01:00 UTC
* Overall analytics are calculated on request; weekly analytics are stored and refreshed by the tasks above

---

## Project Structure

```
backend/
│
├── users/         # Authentication and user management
├── jobs/          # Job application APIs
├── analytics/     # Analytics engine and background tasks
├── core/          # Main project configuration
│
├── manage.py
└── requirements.txt
```

---

## Getting Started

Requires Docker with Docker Compose.

### 1. Clone the Repository

```
git clone https://github.com/Anirudhpahwa/Smart-Job-Tracker.git
cd Smart-Job-Tracker
```

---

### 2. Start the Services

```
docker compose up -d --build
```

This starts the web server, PostgreSQL, Redis, the Celery worker and Celery beat. Ports 8000 and 6379 must be free.

---

### 3. Run Migrations

```
docker compose exec web python manage.py migrate
```

The API is then available at:

```
http://localhost:8000/api/v1/
```

---

## API Endpoints

### Authentication

* POST /api/v1/auth/register/
* POST /api/v1/auth/login/
* GET /api/v1/auth/me/
* POST /api/v1/auth/token/refresh/

All other endpoints require the header `Authorization: Bearer <access token>`.

---

### Jobs

* GET /api/v1/jobs/
* POST /api/v1/jobs/
* GET /api/v1/jobs/{id}/
* PUT /api/v1/jobs/{id}/
* PATCH /api/v1/jobs/{id}/
* DELETE /api/v1/jobs/{id}/

---

### Analytics

* GET /api/v1/analytics/
* POST /api/v1/analytics/recompute/ (returns 202 Accepted)

---

## Example Workflow

1. Register user
2. Login to get JWT token
3. Create job application
4. Fetch jobs
5. View analytics

---

## Example Analytics Output

Response from `GET /api/v1/analytics/`. Rates are percentages and response time is in days.

```json
{
  "overall": {
    "total_applications": 2,
    "total_responses": 1,
    "total_interviews": 1,
    "response_rate": 50.0,
    "interview_conversion_rate": 50.0,
    "average_response_time": 7.0
  },
  "weekly": [
    {
      "week_start_date": "2026-11-30",
      "total_applications": 2,
      "total_responses": 1,
      "total_interviews": 1,
      "response_rate": 50.0,
      "interview_conversion_rate": 50.0,
      "average_response_time": 7.0
    }
  ]
}
```

---

## What This Project Demonstrates

* REST API design
* Authentication and authorization
* Database modeling and relationships
* Database indexing
* Data aggregation and analytics
* Asynchronous background processing

---

## Future Improvements

* Add frontend dashboard (React)
* Deploy to cloud platforms (Render, AWS)
* Add notifications (email or SMS)
* Improve analytics visualization

---

## Author

Anirudh Pahwa

---

## License

This project is for educational purposes.
