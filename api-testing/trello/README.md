# API Testing: Trello

Postman collection for the [Trello REST API](https://developer.atlassian.com/cloud/trello/rest/): 27 requests and 78 automated tests, chained into one full flow.

## The flow

Board → List → Card → Checklist, then update, delete, archive, and check that deleted items return 404.

| Resource | Requests |
|----------|----------|
| Board | Create, Get, Update, Delete, Get after delete (404) |
| List | Create, Get, Update, Archive, Unarchive, Get after archive and unarchive, Get after delete (404) |
| Card | Create, Get, Update, Delete, Get after delete (404) |
| Checklist | Create, Get, Update, Delete, Get after delete (404) |

## How the requests are chained

Each request saves the ID it receives in a collection variable (`boardid`, `listid`, `Cardid`, `checklist`) and the next requests use it.

The request order and dependencies were planned in Excel before building the collection: [Trello_API_test_plan.xlsx](Trello_API_test_plan.xlsx).

## What the tests check

- Status codes (200 and 404)
- Response time below 1100 ms on every request
- Response fields (for example board name and description, list name and position, card dates and `dueComplete`)
- IDs in the response match the IDs saved in the collection variables
- State after each action: archived and unarchived list, updated values, and 404 after delete

## Result

Latest run in the Postman Collection Runner: 78 tests, 78 passed, 0 failed, average response time 385 ms.

## How to run

1. Import `Trello_APIs.postman_collection.json` into Postman.
2. Create an environment with `trello_apis` = `https://api.trello.com`, plus your own `key` and `token` from Trello.
3. Run the collection with the Collection Runner.

The collection does not contain any API key or token.
