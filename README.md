# Order Sync (MuleSoft)

API-led integration project built with Mule 4 on Anypoint Studio.
Mock data only. No real client or company data.

## Goal
Expose order data through a REST API, evolving from a single
API into a 3-layer design (System / Process / Experience).

## Current status
- [x] GET /orders returns transformed order data (DataWeave 2.0)
- [x] Correlation ID logging (START/END per request)
- [x] Query filter: GET /orders?status=SHIPPED
- [x] Global error handling (400 / 404 / 500 in JSON)
- [x] MUnit tests
- [ ] RAML/OAS spec and Exchange publishing
- [ ] Process and System APIs

## How to run
1. Import the project into Anypoint Studio (Mule 4 EE runtime)
2. Run As > Mule Application
3. Call `http://localhost:8081/orders`

## Design decisions
- Null-safe transform: null/missing items produce total 0
  *(add your business reasoning here)*
- Placeholder emails use the reserved example.com domain
- Errors return JSON with a correlationId and no internal details
  
## Bug reproduced from production: 429 returned as 500
A backend rate-limit error (429) was being caught by the catch-all
handler and returned to the caller as a 500.

1. Wrote a failing MUnit test (mocked HTTP:TOO_MANY_REQUESTS)
   -> expected 429, actual 500
2. Added a dedicated handler above the catch-all
   -> 429 preserved, with a JSON body and correlationId
3. Test passes; each assertion was verified to fail before being trusted.

Note: the backend call is simulated with a mock, since this API has no
real outbound HTTP request yet.

Simulator test:

first add simulateError: "none" in cinfig.yaml, then add the below xml after start logger 

<choice doc:name="Simulated failure (local testing only)">
    <when expression="#[p('orders.simulateError') == '429']">
        <raise-error type="APP:TOO_MANY_REQUESTS"
            description="Simulated rate limit (local testing)"/>
    </when>
</choice>

before starting the test , set the simulator in config.yaml to 429 and run the api to test the 429 error return at experience api.

## Tech
Mule 4 EE, DataWeave 2.0, Git feature-branch workflow
