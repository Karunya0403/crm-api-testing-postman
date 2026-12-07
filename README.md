## Project Objective
To understand how REST APIs enable applications to communicate and manage structured data through standard HTTP methods.
# CRM API Testing & Data Management with Postman

## Project Overview
This project demonstrates practical REST API testing using Postman and JSONPlaceholder, a public simulated REST API.

The project explores how applications retrieve, create, update, and delete data through HTTP requests.

## Tools & Technologies
- Postman
- REST APIs
- JSON
- HTTP Methods
- JSONPlaceholder

- API Base URL: https://jsonplaceholder.typicode.com

## API Operations Practised

| HTTP Method | Endpoint | Purpose | Result |
|---|---|---|---|
| GET | `/users` | Retrieve all users | 200 OK |
| GET | `/users/1` | Retrieve a specific user | 200 OK |
| POST | `/users` | Simulate creating a user | 201 Created |
| PATCH | `/users/1` | Simulate updating a user | 200 OK |
| DELETE | `/users/1` | Simulate deleting a user | 200 OK |

## Key Concepts Learned
- REST API request-response cycle
- HTTP methods and their purposes
- JSON request bodies and responses
- HTTP status codes
- API endpoint structure
- Testing API operations using Postman

## Practical Implementation
- Retrieved a collection of user records.
- Retrieved an individual user using a resource ID.
- Sent a POST request with a JSON payload.
- Updated user information using PATCH.
- Tested DELETE functionality.

## Important Note
JSONPlaceholder is a simulated REST API. POST, PATCH, and DELETE requests demonstrate API behaviour but do not permanently modify a real database.

This project did not establish a live integration with HubSpot.

## Learning Outcome
Developed foundational practical experience in REST API testing and understanding how API operations support CRM data management and application integrations.

## Testing Evidence
Postman screenshots demonstrating GET, POST, and DELETE requests are included in this repository.


