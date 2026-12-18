# Broken access control: three ways into OWASP Juice Shop

> OWASP ranks Broken Access Control as the number one web application risk (A01:2021). This lab shows why: when the server trusts the client, every request is an opportunity.

| Target | Proxy | Also used | OWASP |
|---|---|---|---|
| Juice Shop v13.x | Burp Suite | Postman, DevTools, Kali | A01:2021 |

## Setup and enumeration

Juice Shop ran locally with a Kali VM as the attack box and Burp Suite proxying every request. I registered a regular user and an admin account, then browsed as the regular user and watched what the app sent to the server.

## Attack 1: insecure direct object reference

Order history loaded through a request containing a sequential order ID. Changing that ID in an intercepted request returned another customer's order. The server never checked that the order belonged to the requester.

```
GET /rest/order-history/1042   # mine
GET /rest/order-history/1041   # someone else's, returned 200
```

## Attack 2: privilege escalation by role tampering

The profile update request included a role field. Setting it to `"admin"` in Burp was accepted by the server, and the admin dashboard opened up to a regular account.

## Attack 3: trusting the browser

Admin interface elements were present in the page and hidden with CSS. Revealing them in DevTools and calling the admin-only function worked, which proved authorization was a visual trick rather than a server-side check.

> **Key finding:** All three attacks share one root cause: the server made access decisions based on data the client controls.

## Remediation

- Enforce role-based access control on the server, on every endpoint, every time.
- Replace sequential IDs with UUIDs or opaque tokens, and still verify ownership.
- Never accept privilege fields like `role` from user-editable requests.
- Centralize access control logic so one missed check can't open a hole.
- Test against the OWASP Top 10 and the ASVS access control requirements.
