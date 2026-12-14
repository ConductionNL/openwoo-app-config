## 1. Machine API

- [ ] 1.1 JWT check for `/api/v1/*` (D1). Verify: tests for good token, wrong audience, wrong role, expired, and proxy login refused.
- [ ] 1.2 `POST /api/v1/tenant`, `GET /api/v1/tenant/<name>/status`, `GET /api/v1/tenant/inventory` (D2). Verify: route tests; the tenant file has no contact data.
- [ ] 1.3 Generic apps list with pins (lifts `KNOWN_APPS` / `PINNABLE_APPS`). Verify: render test with a fourth app.

## 2. Named admin and deposit

- [ ] 2.1 Ready poll and OCS user creation (D3). Verify: test against a stubbed tenant; password never in logs.
- [ ] 2.2 RSA-OAEP fill of the keepiq secret request (D4). Verify: decrypt in the test with the matching key; second fill refused by keepiq.

## 3. Platform

- [ ] 3.1 NetworkPolicy egress (D5) and Keycloak client `stackiq-provisioner`. Verify: Robert applies; documented in docs/.
- [ ] 3.2 Retire burnstore after the first real order (D6).
