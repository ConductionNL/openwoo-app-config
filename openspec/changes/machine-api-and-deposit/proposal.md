## Why

Ruben decided on 14 Dec 2026 that customer environments are ordered from stackiq, and that platform.commonground.nu stays the single writer to Nextcloud-base. Today only a person in a browser can use the portal. It offers three apps, and the one way to get a first login to the customer is the one-time reveal of the platform `admin` password (`/tenant/<name>/secret-link`, burnstore). Stackiq needs a machine API. The customer needs a login of their own, made for them. The platform `admin` must stay with Conduction.

Related changes: stackiq `environment-provisioning` (stackiq#2729), keepiq `client-admin-handover` (keepiq#2236).

## What Changes

- **A machine client.** Stackiq, through integriq, signs in with Keycloak client credentials. The portal accepts a bearer JWT from that client on a small `/api/v1/` surface, next to the existing proxy login. The client has its own role (`provisioner`) and cannot use the operator screens.
- **Generic apps.** The `KNOWN_APPS` / `PINNABLE_APPS` limit of three is lifted. The order carries any app id with an optional pin, checked against the app store id format, and the tenant file renders them as today.
- **An inventory endpoint.** `GET /api/v1/tenant/inventory` gives per tenant: host, Nextcloud version, apps, and Argo health and sync. Stackiq's status feed (S1) reads it. Nextcloud-base has no read-only API of its own.
- **A named client admin.** Once a tenant is Healthy, Synced and `status.php` says installed, the portal creates the customer's administrator over that tenant's OCS provisioning API, as the platform `admin` it reads from `nextcloud-secrets`. The password is random, and the account must change it at first login where supported.
- **The keepiq deposit.** The order carries a keepiq secret-request fill URL and the requester's public certificate. The portal encrypts username, password and url with RSA-OAEP (`openssl pkeyutl`, in process) and posts the fill once. No plaintext goes to the tenant file, the PR, Argo, logs or the response.
- **Egress policy.** The portal pod may reach keepiq's host and the tenants' hosts on 443. Nothing else is added.
- **Burnstore is retired.** The platform `admin` password is never revealed again. `/tenant/<name>/secret-link` and `/reveal/<token>` go once the deposit flow is live.

## Impact

- webgui: `server.py` (machine routes and JWT check), `tenants.py` (generic apps), `gitlib.py` (unchanged writer), new `provisioning.py` (named admin plus deposit), `burnstore.py` removed in the last task.
- deploy: NetworkPolicy egress, Keycloak client `stackiq-provisioner`.
- Nextcloud-base: nothing in this change. A separate proposal (CODEOWNERS, required review, GitHub App) is in the stackiq change for Robert.
- Review: Robert Zondervan. This PR adds the change only and is not merged by an agent.
