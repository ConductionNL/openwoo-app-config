## Context

The portal already opens `add-tenant/<name>` PRs with a maintainer PAT (`gitlib.py`), reports `/tenant/pr-status` and `/tenant/argo-status`, and reveals the `admin` password once (`burnstore.py`). Every screen sits behind the proxy login. Stackiq never gets a GitHub credential (stackiq `environment-provisioning` D1).

## Decisions

### D1. JWT for one client, one role

`/api/v1/*` accepts only `Authorization: Bearer <jwt>` issued by the Keycloak realm for client `stackiq-provisioner`, with audience `platform-portal` and role `provisioner`. The signature is checked against the realm's JWKS (cached, refreshed on unknown `kid`). The proxy login does not grant `/api/v1/`, and the JWT does not grant the operator screens. Errors are 401 without detail.

### D2. Routes

| Route | Does |
|---|---|
| `POST /api/v1/tenant` | validate the order (org slug, env, host, apps plus pins, size, mail, contact, keepiq fill URL plus certificate), open the PR as `/tenant` does, answer `{pr}` |
| `GET /api/v1/tenant/<name>/status` | PR state, Argo health and sync, probe result, admin created yes or no, deposit done yes or no |
| `GET /api/v1/tenant/inventory` | per tenant: host, Nextcloud version, apps, Argo health and sync |

Contact name and mail are kept only in the portal's own state for the time of the order. They are never written to the tenant file, because Nextcloud-base is public.

### D3. Named admin after ready

A background step per order polls until Argo is Healthy and Synced and `https://{host}/status.php` answers `installed: true`, for at most 2 hours. It then reads `nextcloud-password` from the tenant's `nextcloud-secrets` and calls `POST /ocs/v2.php/cloud/users` (userid from the contact, `groups[]=admin`, random 24-character password, email). It sets the first-login password change where the environment supports it. The admin call is retried, never logged with its body, and the password is held only in memory until the deposit.

### D4. Deposit by RSA-OAEP

The fields go through `openssl pkeyutl -encrypt -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256` under the requester's certificate, in the shape keepiq's secret-request fill expects. One POST to the fill URL. On failure the order shows `deposit failed` and keeps no password: customer service resets the account and asks again. The fill URL is single use on keepiq's side.

### D5. Egress

The NetworkPolicy adds 443 to keepiq's host and to tenant hosts under the platform's domains. Keycloak is already reachable.

### D6. Retire burnstore last

The reveal routes stay until the deposit flow has worked on a real order. Then `secret-link`, `reveal`, `burnstore.py` and its tests are removed in one PR.

## Risks

- The JWT check is a new door into the writer of Nextcloud-base. Mitigation: one client, one role, three routes, the same validation as the screen, and PR review stays with humans (CODEOWNERS proposal in stackiq).
- A deposit that fails after the admin is made leaves a login nobody knows. Mitigation: D4's reset path, and the status shows it.

## Open questions

- Which Keycloak realm issues `stackiq-provisioner`?
- Does every tenant image honour the first-login password change?
