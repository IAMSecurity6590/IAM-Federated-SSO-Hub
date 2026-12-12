# Federated Single Sign-On (SSO) & IAM Lab Hub

A hands-on Identity and Access Management (IAM) lab deploying **Keycloak** inside a containerized **Docker** environment to demonstrate Federated Authentication, OpenID Connect (OIDC) token inspection, Time-Based One-Time Password (TOTP) Multi-Factor Authentication, and real-world security troubleshooting.

---

## Architecture Overview

![Federated SSO Architecture Diagram](./Diagrams/architecturediagram.drawio.png)

### Lab Stack & Components
* **Identity Provider (IdP):** Keycloak (`Corp-Identity` Realm) running in Docker
* **Protocol:** OpenID Connect (OIDC) / OAuth 2.0
* **Multi-Factor Authentication:** TOTP Authenticator App (`Configure OTP` enforced via Realm & User Required Actions)
* **Configuration Artifact:** Exported realm policy and client configuration ([`Configs/realm-export.json`](./Configs/realm-export.json))

---

## Security Controls & Standards Alignment
* **NIST SP 800-63-4 (Digital Identity Guidelines):** Enforced phishing-resistant/cryptographic TOTP Multi-Factor Authentication (`Configure OTP`) across realm users and verified active authenticator enrollment.
* **OWASP OAuth 2.0 / OIDC Best Practices:** Restricted `Valid redirect URIs` to prevent Open Redirect and authorization code interception attacks, and configured explicit `Web origins` to enforce Cross-Origin Resource Sharing (CORS) boundaries.
* **Incident Response & Session Lifecycle Management:** Demonstrated administrative session revocation (`Sign out all sessions`) to immediately terminate active user tokens upon simulated account compromise.

---

## Implementation & Verification

### 1. Federated SSO Login & OIDC ID Token Inspection
Configured a dedicated `Corp-Identity` realm and test user (`jdoe`), verified end-to-end authentication, and inspected the decoded JSON Web Token (JWT) ID token claims (`iss`, `aud`, `preferred_username`, and role mappings).

![User Login Screen](./Screenshots/jdoeloginpage.png)

![Decoded OIDC ID Token](./Screenshots/01b-decoded-id-token.png.png)

---

## Break & Fix Troubleshooting Scenarios

### Scenario 1: Open Redirect Prevention (`Invalid parameter: redirect_uri`)
* **Root Cause:** Client `Valid redirect URIs` did not match the callback URL requested by the application (`https://keycloak.org`).
* **Security Impact:** Keycloak blocked the authentication request at the authorization endpoint, preventing attackers from redirecting authorization codes to untrusted domains.
* **Resolution:** Updated `Valid redirect URIs` to explicitly allowlist the authorized application callback path.

| Misconfigured Redirect URI Block | Resolved Redirect URI Allowlist |
| :---: | :---: |
| ![Broken Redirect URI](./Screenshots/BrokenURLs.png) | ![Fixed Redirect URI](./Screenshots/FIXEDurls.png) |

---

### Scenario 2: Cross-Origin Resource Sharing (CORS) Policy Block
* **Root Cause:** Clearing `Web origins` on the OIDC client omitted the `Access-Control-Allow-Origin` response header, causing the browser to silently block background token requests while leaving the end user stuck without a server error page.
* **Diagnostic Method:** Inspected browser DevTools Console logs to identify the `blocked by CORS policy` network failure.
* **Resolution:** Explicitly configured the authorized origin (`https://keycloak.org`) under `Web origins`.

| Empty Web Origins Configuration | Browser DevTools CORS Console Error | Restored Web Origins |
| :---: | :---: | :---: |
| ![Broken Web Origins](./Screenshots/BrokenweboriginsCORS.png) | ![CORS Console Error](./Screenshots/BrokenCorserror.png) | ![Fixed CORS Issue](./Screenshots/FixedCORSissue%20(2).png) |

---

### Scenario 3: Administrative Session Revocation & Mandatory MFA Enforcement
* **Incident Response Action:** Revoked all active sessions for `jdoe` from the Keycloak Admin Console, immediately invalidating her active session on refresh.
* **MFA Enforcement:** Enabled `Configure OTP` as a default realm action and required user action, forcing `jdoe` to enroll a mobile authenticator device (`MyPhone`) before regaining access.

| Revoked User Session | Enforced TOTP MFA Enrollment |
| :---: | :---: |
| ![Session Revoked](./Screenshots/SessionsRevoked.png) | ![MFA Enforced](./Screenshots/MFAenforced.png) |

---

## How to Reproduce This Lab
1. Launch Keycloak in Docker and import [`Configs/realm-export.json`](./Configs/realm-export.json) into a new realm named `Corp-Identity`.
2. Navigate to `http://localhost:8080/realms/Corp-Identity/account` and authenticate using test user `jdoe`.
3. Complete TOTP enrollment using Google Authenticator or Microsoft Authenticator when prompted.
