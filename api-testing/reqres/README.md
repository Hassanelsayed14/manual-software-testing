
# API Testing: Reqres

Postman collection for the [Reqres](https://reqres.in) REST API: 15 requests with 54 automated tests.

## What I tested

| Group | Requests |
|-------|----------|
| Users | List users, Single user, User not found (404), Create user (201), Update (PUT), Update (PATCH), Delete user (204), Delayed response |
| Resources | List resource, Single resource, Resource not found (404) |
| Auth | Register (success), Register (no password, 400), Login (success), Login (no password, 400) |

## What the tests check

- Status codes (200, 201, 204, 400, 404)
- Response time
- Content-Type is JSON
- Response structure: required fields and their types
- Error messages for negative cases (for example "Missing password")
- Dynamic test data for Create user, generated in a pre-request script

## Result

Latest run in the Postman Collection Runner: 54 tests, 54 passed, 0 failed.

## How to run

1. Import `Reqres.postman_collection.json` into Postman.
2. Create an environment with two variables: `base_url` = `https://reqres.in` and `x-api-key` = your own free key from reqres.in.
3. Run the collection with the Collection Runner.

The collection does not contain any API key.
