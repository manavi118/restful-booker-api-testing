
# Restful Booker API Testing

## Project Overview

This project demonstrates REST API testing using Postman and JavaScript. It validates the functionality, authentication, response accuracy and error handling of the Restful Booker API through positive and negative test scenarios.

## Tools and Technologies

- Postman
- JavaScript
- REST API
- JSON
- Postman Collection Runner
- Visual Studio Code

## API Under Test

- API: Restful Booker
- Base URL: https://restful-booker.herokuapp.com
- Documentation: https://restful-booker.herokuapp.com/apidoc/

## Testing Scope

- API health check
- Token-based authentication
- Booking creation, retrieval, updating and deletion
- HTTP status code validation
- Response body and data validation
- Positive and negative testing
- Invalid credential and token validation
- Missing required field validation
- Data integrity verification after unauthorised requests
- End-to-end booking lifecycle testing

## HTTP Methods Covered

| Method | Purpose |
|--------|---------|
| GET | Retrieve booking information and check API health |
| POST | Generate authentication tokens and create bookings |
| PUT | Fully update an existing booking |
| PATCH | Partially update an existing booking |
| DELETE | Delete an existing booking |

## Test Execution Results

| Metric | Result |
|--------|--------|
| API Requests | 15 |
| Test Assertions | 53 |
| Passed | 53 |
| Failed | 0 |
| Skipped | 0 |
| Execution Errors | 0 |
| Pass Rate | 100% |

### Test Execution Screenshot

![Postman Test Execution Results](screenshots/test-run-results.png)

The exported test execution results are available in the [reports folder](reports/Restful-Booker.test-results.json).

## Project Structure

```text
restful-booker-api-testing/
├── postman/
│   ├── Restful-Booker.postman_collection.json
│   └── Restful-Booker.postman_environment.json
├── reports/
│   └── Restful-Booker.test-results.json
├── screenshots/
│   └── test-run-results.png
└── README.md
```

## How to Run the Tests

1. Install and open Postman.
2. Import the collection and environment JSON files from the `postman` folder.
3. Select the Restful Booker Environment.
4. Ensure the `baseUrl` variable is set to `https://restful-booker.herokuapp.com`.
5. Open the collection using Collection Runner.
6. Select all 15 requests and maintain the original execution order.
7. Set the number of iterations to 1.
8. Start the collection run and review the test results.

The authentication token and booking ID are generated dynamically during test execution.

## Key QA Skills Demonstrated

- REST API functional testing
- Automated test assertions using JavaScript
- Positive and negative test scenario design
- Authentication and authorisation validation
- Environment variable management
- Request chaining and dynamic data handling
- End-to-end test execution
- Test result reporting

