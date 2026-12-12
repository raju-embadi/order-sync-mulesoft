# Order Sync (MuleSoft)

API-led integration project built with Mule 4 on Anypoint Studio.
Mock data only. No real client or company data.

## Goal
Expose order data through a REST API, evolving from a single
API into a 3-layer design (System / Process / Experience).

## Current status
- [x] GET /orders returns transformed order data (DataWeave 2.0)
- [x] Correlation ID logging (START/END per request)
- [ ] Query filter: GET /orders?status=SHIPPED
- [ ] Global error handling (400 / 404 / 500 in JSON)
- [ ] MUnit tests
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

## Tech
Mule 4 EE, DataWeave 2.0, Git feature-branch workflow
