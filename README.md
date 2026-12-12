# Restful-Booker-API-Testing
PI Testing Project using Postman – Functional, Positive, Negative, CRUD and Authentication Testing.
# Restful Booker API Testing Project

## Project Overview

This project focuses on testing the Restful Booker API using Postman. The purpose is to validate API functionality, verify responses, identify potential issues, and ensure that the API behaves as expected under different testing scenarios.

The project covers manual API testing, positive testing, negative testing, CRUD operations, authentication, and response validation.

## Project Information

- **Project Name:** Restful Booker API Testing
- **Project Type:** Software Quality Assurance (SQA)
- **Testing Type:** Manual API Testing
- **Testing Tool:** Postman
- **API:** Restful Booker
- **API Documentation:** https://restful-booker.herokuapp.com/apidoc/index.html

## Objectives

- Understand REST API functionality.
- Perform API testing using Postman.
- Validate HTTP methods and status codes.
- Test CRUD operations.
- Verify request and response data.
- Perform positive and negative testing.
- Identify and document unexpected behaviour.
- Understand API authentication.

## Tools and Technologies

- Postman
- REST API
- JSON
- HTTP Methods
- GitHub

## API Testing Scope

The following HTTP methods are covered:

| HTTP Method | Purpose |
|---|---|
| GET | Retrieve booking information |
| POST | Create a new booking |
| PUT | Update an existing booking |
| PATCH | Partially update a booking |
| DELETE | Delete a booking |

## Test Scenarios

### 1. Booking Retrieval (GET)
- Retrieve all booking IDs.
- Retrieve a booking using a valid booking ID.
- Retrieve a booking using an invalid ID.
- Verify response status codes.

### 2. Create Booking (POST)
- Create a booking with valid information.
- Create a booking with missing fields.
- Test invalid data types.
- Verify the generated booking ID.
- Validate the response body.

### 3. Update Booking (PUT)
- Update the first name.
- Update the last name.
- Update the booking price.
- Update booking dates.
- Verify updated information.

### 4. Partial Update (PATCH)
- Update only the first name.
- Update only the last name.
- Verify unchanged fields.

### 5. Delete Booking (DELETE)
- Delete an existing booking.
- Verify successful deletion.
- Attempt to retrieve the deleted booking.

### 6. Authentication Testing
- Test valid authentication credentials.
- Test invalid credentials.
- Test requests without authentication.
- Verify authorization behaviour.

## Test Case Categories

- Positive Testing
- Negative Testing
- Functional Testing
- API Validation
- Boundary Value Testing
- Authentication Testing
- CRUD Testing

## Test Execution

All API requests are executed using Postman.

For each test, the following are verified:

- HTTP status code
- Response body
- Response time
- Data accuracy
- Expected versus actual results

## Project Structure

```text
Restful-Booker-API-Testing/
│
├── README.md
├── Test-Cases/
│   └── API-Test-Cases.xlsx
│
├── Postman-Collection/
│   └── Restful-Booker-Collection.json
│
├── Bug-Reports/
│   └── Bug-Report.xlsx
│
└── Screenshots/
    ├── GET-Request.png
    ├── POST-Request.png
    ├── PUT-Request.png
    └── DELETE-Request.png
```

## Learning Outcomes

Through this project, I aim to develop practical knowledge of:

- Manual API testing.
- REST API architecture.
- HTTP methods and status codes.
- JSON request and response validation.
- Positive and negative test scenarios.
- CRUD operations.
- API authentication.
- Test documentation and reporting.

## Conclusion

This project demonstrates practical learning and hands-on experience in Software Quality Assurance, with a focus on manual API testing using Postman.

**Project developed as part of my SQA learning and professional portfolio.**
