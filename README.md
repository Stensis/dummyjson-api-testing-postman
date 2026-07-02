# DummyJSON Ecommerce API Testing Project

This project contains API tests for the DummyJSON ecommerce API using Postman and Newman.

## Test Report Screenshot

Below is a screenshot of the Newman HTML test report generated after running the API tests.

![Newman HTML Report](screenshots/newman-report.png)

## Project Goal

The goal of this project is to demonstrate API testing skills including:

- Creating Postman collections
- Using environment variables
- Testing GET, POST, PUT/PATCH and DELETE requests
- Validating status codes
- Validating response body structure
- Validating data types
- Testing positive and negative scenarios
- Running API tests using Newman
- Generating HTML test reports

## Tools Used

- Postman
- Newman
- JavaScript assertions
- DummyJSON API
- GitHub

## API Areas Covered

- Products
- Carts
- Authentication
- Users
- Negative test scenarios

## Example Test Validations

The tests validate:

- Status code is correct
- Response time is within expected limits
- Required fields are present
- Field data types are correct
- Cart totals match expected values
- Product IDs exist in cart responses
- Invalid requests return error messages


## How to Run Tests

Install dependencies:

```bash
npm install
```

Run API tests:
```bash
npm run test:api
```
Run API tests and generate HTML report:
```bash
npm run test:api:report
```
The generated HTML report will be available at:
```
reports/newman-report.html
```