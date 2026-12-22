# Order Sync (MuleSoft)

API-led integration project built with Mule 4 on Anypoint Studio.
Mock data only. No real client or company data.

## Goal
Expose order data through a REST API, evolving from a single
API into a 3-layer design (System / Process / Experience).

## Current status
- [x] GET /orders returns transformed order data (DataWeave 2.0)
- [x] Correlation ID logging (START/END per request)
- [x] Query filter: GET /orders?status=SHIPPED (SHIPPED, PENDING or CANCELLED, case sensitive)
- [x] Error handling in JSON with a correlationId: 400, 429 and 500
- [x] MUnit tests (5)
- [x] RAML contract in src/main/resources/api, published to Exchange as 1.0.1 (Stable, private)
- [x] Managed API instance in API Manager (Sandbox), paired through Autodiscovery
- [x] Process and Experience APIs (separate repositories, ports 8082 and 8083)
- [x] Contract 1.0.1 with the gateway 429 and 401 bodies, published and used by the API Manager instance

## How to run
This app contains an Autodiscovery element, so it needs an API instance in
API Manager to start. Running it without an Anypoint account is not covered here.

1. Import the project into Anypoint Studio (Mule 4 EE runtime).
   
2. In Studio, open Preferences > Anypoint Studio > API Manager, enter the Client ID
   and Client Secret of your Anypoint environment, and press Validate.

3. In Run Configurations, add this to the VM arguments:
   `-M-DapiId=<your API instance ID>`

4. Start the app from the Run Configurations dialog, then call
   `http://localhost:8081/orders`

5. To run the tests, right-click the src/test/munit folder > Run As > MUnit.
   The tests do not need the API ID.

Never commit the API instance ID, the Client ID or the Client Secret.

## Architecture

Three Mule 4 apps, each in its own repository. This repository is the System API.

| Layer | Port | Endpoint | What it does |
|---|---|---|---|
| System API (this repo) | 8081 | GET /orders | Returns orders, optional status filter |
| Process API (order-process-api) | 8082 | GET /process/orders | Calls the System API, adds isHighValue (total over 40) |
| Experience API | 8083 | GET /orders | Calls the Process API, removes email |

## API contract

`src/main/resources/api/order-system-api.raml` describes GET /orders, the status

filter (SHIPPED, PENDING, CANCELLED) and the 200, 400, 401, 429 and 500 responses.

It is published in Exchange as Order System API 1.0.1 (Stable, private). Version

1.0.0 stays in Exchange, because a Stable version cannot be removed or overwritten.

Nothing checks the code against the contract automatically.

## Error responses

Errors raised inside the flow return JSON with `error`, `message` and `correlationId`:

| Status | error | When |
|---|---|---|
| 400 | BAD_REQUEST | Invalid status value |
| 429 | TOO_MANY_REQUESTS | Backend or simulated rate limit |
| 500 | INTERNAL_SERVER_ERROR | Any other failure, generic message |

Responses written by an API Manager policy are different. The contract describes
them as the `GatewayError` type: only an `error` field, no correlationId, and the
rejected call never reaches the flow:

- Rate Limiting: 429, `{"error": "Quota has been exceeded"}`
  
- Client ID Enforcement: 401, `{"error": "Authentication denied."}`

## Design decisions
- Null-safe transform: null/missing items produce total 0
- Placeholder emails use the reserved example.com domain
- Errors return JSON with a correlationId and no internal details
  
## Bug found and fixed: 429 returned as 500
A backend rate-limit error (429) was being caught by the catch-all
handler and returned to the caller as a 500.

1. Wrote a failing MUnit test (mocked HTTP:TOO_MANY_REQUESTS)
   -> expected 429, actual 500
2. Added a dedicated handler above the catch-all
   -> 429 preserved, with a JSON body and correlationId
3. Test passes; each assertion was verified to fail before being trusted.

Note: the backend call is simulated with a mock, since this API has no
real outbound HTTP request yet.

### Testing a 429 locally
The flow has a test switch, `orders.simulateError` in
`src/main/resources/schemas/config.yaml`. The default is `"none"`.
Setting it to `"429"` makes the flow raise `APP:TOO_MANY_REQUESTS`, which returns the
429 JSON body. Set it back to `"none"` afterwards and check `git diff` before committing.

### Testing a real 429 with a gateway policy
1. In API Manager, add a Rate Limiting policy to the instance
   (for a quick test, 2 requests per minute with Expose Headers ticked).

2. Wait about two minutes, then call `GET /orders` three times.
   
3. The third call returns 429 from the gateway: `{"error": "Quota has been exceeded"}`.
   The flow never runs for that call, so there is no START line in the log.

4. Switch the policy off with its Policy enabled toggle.

Through the Process and Experience APIs, the same 429 comes back as
`{error, message, correlationId}`, because their handlers rebuild the body.

## Tech

Mule 4 EE (runtime 4.13.2), DataWeave 2.0, MUnit, RAML 1.0, Anypoint Exchange,
API Manager (Mule Gateway, Autodiscovery), Git feature-branch workflow
