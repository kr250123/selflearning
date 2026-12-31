## Overview

Check Risk Manager asks the existing core-adapter service for customer details before it sends the risk request to the Risk Engine Adapter, and the core-adapter calls the institution’s Core. Each Core has its own API and data format, such as JSON or XML, so supporting a new Core needs its own adapter code. A new institution on a Core that is already supported needs only a config file with its base URL and path.

The request carries the customer details available to the channel, such as the customer’s first name and last name, or the debit card number. The core-adapter uses them to find the customer in the Core. All calls use HTTPS. The debit card number and account number are also encrypted in the request to the core-adapter, which decrypts them just before calling the Core. The core-adapter either logs only their last 4 digits or does not log them at all; this is to be decided with the architects.

## Where it fits

The lookup adds steps 1a to 1e between steps 1 and 2 of the proposed check flow. The core-adapter fills the role of the Core Banking Adapter on the “How It Works - ATM” slide. The ATM, TellerNow and Risk Engine Adapter call sequence stays the same. The risk request must carry enough customer details for the lookup, and the request to the Risk Engine Adapter gains the details the Core returns.

**[Insert image here: core-customer-lookup-sequence.png]**

The lookup is read-only. Posting to the Core (step 8) and the X9 batch flow are unchanged.

## Search fields

The request can carry any combination of the search fields below, with no order or priority between them. The core-adapter passes every field that is filled to the Core in one search and leaves out the empty ones.

| Search field | What it finds | In the ATM request today? |
| --- | --- | --- |
| `debitCardNumber` | The actual cardholder | Masked only; the encrypted number must be added |
| `accountNumber`, `accountType` | The account holders, more than one for a joint account | `Account` is sent; its content needs confirming, and it must be encrypted |
| `customerId` | One customer | No |
| `firstName`, `lastName` | Possibly many customers | No |
| `businessName` | Possibly several customers | No |
| `dateOfBirth` | Many customers alone; narrows a name search | No |
| `phoneNumber`, `homePhone` | Possibly a whole household | No |
| `driversLicenseNumber`, `nationalId` | One customer | No |

For example:

- **Only the name is sent:** the Core searches by name.
- **Only the debit card number is sent:** the Core searches by card.
- **Name and debit card number are both sent:** the Core searches by both, and the customer must match both.
- **No search field is sent:** the core-adapter does not call the Core and returns a 400 error with the code `NO_SEARCH_CRITERIA`.

Three rules apply to every search:

- **Several matches:** if the search finds several unrelated customers, which is likely with a name alone, the result is `AMBIGUOUS` and no customer details are returned. Sending more fields makes a single match more likely.
- **Encrypted fields:** the core-adapter accepts `debitCardNumber` and `accountNumber` only in encrypted form. It rejects clear and masked values.
- **Joint accounts:** a search by account number can return several holders. Check Risk Manager uses the one marked as primary owner, who may not be the person at the ATM, and treats the result as ambiguous if none is marked. Only the debit card number identifies the depositor.

## Tenant configuration

There is one config file per tenant per environment, read by the core-adapter. It holds one base URL and one path, and every search goes to that address.

**Assumption:** each Core takes all customer searches at a single path, accepts several search fields together, and returns only customers that match all of them. This is still to be confirmed. If a Core works differently, its adapter class handles the difference.

```json
{
  "tenantId": "fi-001",
  "core": {
    "enabled": true,
    "adapter": "SAMPLE_CORE_JSON",
    "baseUrl": "https://core-api.fi-001.example.com",
    "path": "/v1/customers/search",
    "auth": {
      "type": "OAUTH2_CLIENT_CREDENTIALS",
      "tokenUrl": "https://auth.fi-001.example.com/oauth2/token",
      "scope": "customers.read",
      "clientIdRef": "projects/core-adapter-prod/secrets/fi-001-core-client-id/versions/1",
      "clientSecretRef": "projects/core-adapter-prod/secrets/fi-001-core-client-secret/versions/1"
    },
    "connectTimeoutMs": 500,
    "totalTimeoutMs": 2000,
    "maxRetries": 1
  }
}
```

| Field | Purpose |
| --- | --- |
| `enabled` | Turns the lookup on or off for this tenant; when `false`, the core-adapter returns `SKIPPED` without calling the Core |
| `adapter` | Which Core’s adapter class to use; the class must already exist in the core-adapter |
| `baseUrl` | Scheme and host of the tenant’s Core API, HTTPS only, no trailing slash |
| `path` | Search path appended to `baseUrl`; starts with `/`; always called with POST |
| `auth.clientIdRef` | Full name and version of the Google Secret Manager secret that holds the Core client ID |
| `auth.clientSecretRef` | Full name and version of the Google Secret Manager secret that holds the Core client secret |
| `totalTimeoutMs` | Limit for the whole lookup, including the retry |

Data format, field names and response parsing differ by Core, so they live in that Core’s adapter class, not in config. The timeout values are starting points to tune against real Core latency.

### Adding a tenant

These steps apply when the tenant’s Core is already supported. Otherwise, build the adapter class first (see Adding a new Core).

1. Store the Core client ID and secret in Google Secret Manager, for test and for production.
2. Add the host to the outbound allow-list.
3. In the test environment, create the config file with `enabled: true` and restart the core-adapter. The pipeline validates the file: HTTPS, a known adapter and a path.
4. Run a test lookup against the Core’s test environment.
5. In production, create the config file with `enabled: false`, so the settings are in place but the lookup is off.
6. To go live, set `enabled: true` in production and restart the core-adapter. To turn the lookup off, set it back to `false` and restart again.

### How the core-adapter reads the config

The core-adapter reads the config files once, at startup, and keeps them in memory. To apply a config change, restart the core-adapter.

1. **Store:** the master copy of each file is in Git, for example `core-tenants/<environment>/<tenantId>.json`. A colleague approves every change, and Git keeps the history.
2. **Deliver:** the pipeline validates each file, then copies it to a folder on the NFS server. Each environment has its own folder.
3. **Load:** at startup, the core-adapter reads every file from the NFS folder, validates it and keeps it in a map keyed by `tenantId`. An invalid file disables that tenant only and raises an alert.
4. **Change:** update the file in Git, let the pipeline copy it to NFS, then restart the core-adapter instances one at a time, so lookups keep working during the restart.
5. **Use:** each request finds its config by the tenant ID in its access token. The values behind `clientIdRef` and `clientSecretRef` come from Google Secret Manager, never from the file.

**NFS access:** only the pipeline can write to the folder, and the core-adapter mounts it read-only. Nobody edits files on NFS directly, because a changed `baseUrl` could send customer data to the wrong server.

**NFS unavailable:** the core-adapter needs NFS only at startup, so running instances are not affected by an outage. An instance that starts during an outage keeps retrying and does not accept requests until it has loaded the config.

### Adding a new Core

Every new Core needs its own adapter class and a code release, because Cores differ in data format, field names, authentication and number of calls. Check Risk Manager does not change, because the contract stays the same.

| Situation | Work | Code release? |
| --- | --- | --- |
| New tenant on a Core already supported | Config file, credential, network access, test lookup | No |
| New Core that uses JSON | Adapter class that builds the request and reads the response, plus tests | Yes |
| New Core that uses XML or SOAP | The same, plus XML building, parsing and schema classes | Yes |
| New Core that needs several calls or a message queue | The same, plus the call sequence or client library | Yes |
| Supported Core changes its API | Update that Core’s adapter class | Yes |

- **What an adapter class does:** it turns the contract request into the Core’s format, then turns the Core’s response back into the contract.
- **What is shared:** token handling, field decryption, timeouts, retries, logging and error codes. This keeps each adapter class small.
- **Same tests for every Core:** one suite covers found, joint account, none, several, timeout, rejected token and malformed response.
- **XML Cores:** turn off external entities in the XML parser, so a response cannot make the core-adapter read local files or call other systems.
- **Outside our control:** each institution still has to supply credentials, a network route and test accounts.

## Authentication and tokens

Two separate OAuth2 tokens are involved. Token A proves to the core-adapter that the caller is Check Risk Manager. Token B proves to the Core that the caller is the core-adapter, acting for one tenant.

**[Insert image here: core-adapter-tokens.png]**

### Token A: requests into the core-adapter

1. Check Risk Manager gets token A from the identity provider with the client credentials grant, for audience `core-adapter`, scope `customers.search` and one tenant.
2. It sends token A in the `Authorization` header over HTTPS.
3. The core-adapter checks the signature, issuer, audience, expiry and scope on every request. It uses the identity provider’s published signing keys, which it caches, so there is no extra network call per request.
4. It reads the tenant ID from the token’s `tenant_id` claim and finds that tenant’s config.
5. Token A stops there. It is never forwarded to the Core.

A missing or invalid token returns 401. A wrong scope or a tenant with no config returns 403. Spring Security’s resource server support does the signature, issuer and expiry checks; the audience, scope and tenant checks need explicit configuration.

### Core client ID and secret

Every client ID and client secret for a Core is stored in Google Secret Manager. They are never in the tenant config, Git, code or logs.

- **Layout:** two secrets per tenant per environment, one for the client ID and one for the client secret. Each holds only the plain value, with no extra spaces or line breaks.
- **Reference:** `clientIdRef` and `clientSecretRef` in the tenant config hold each secret’s full name and version number. Google [recommends a version number over the `latest` alias](https://docs.cloud.google.com/secret-manager/docs/best-practices), so a faulty new version cannot break a working tenant.
- **Access:** only the core-adapter’s service account can read these secrets, through the Secret Manager Secret Accessor role on each secret.
- **Use:** at startup, the core-adapter reads both secrets, keeps them in memory and uses them to request token B.
- **Rotation:** add a new version of the client secret, update the version number in `clientSecretRef`, restart the core-adapter, confirm that token requests work, then disable the old version. If the Core issues a new client ID as well, update both references together.

### Token B: storing and reusing the Core’s tokens

- **Store:** in memory in each core-adapter instance, keyed by tenant and scope. Never on disk, in config or in logs.
- **Reuse:** every request for that tenant shares the token until 60 seconds before it expires.
- **Renew:** one request fetches the new token while the others wait, which avoids a burst of token calls. The client credentials grant [normally has no refresh token](https://datatracker.ietf.org/doc/html/rfc6749#section-4.4.3), so renewing means requesting a new one.
- **Rejected early:** if the Core returns 401, discard the token, get a new one and retry once.
- **Restart:** the cache is lost and the next request fetches a new token.

A shared cache such as Redis is worth adding only if a Core limits token requests or allows one active token at a time. Tokens in it must be encrypted.

In Spring, `AuthorizedClientServiceOAuth2AuthorizedClientManager` provides the cache, with one client registration per tenant. Set a fixed principal name, because Spring [also keys cached tokens by principal](https://github.com/spring-projects/spring-security/issues/14991) and would otherwise fetch one per caller.

Cores that use an API key or a client certificate instead of OAuth2 set a different `auth.type` and skip the token cache.

## Decrypting sensitive fields

Two request fields are encrypted: `debitCardNumber` and `accountNumber`. Each is encrypted on its own, so more fields can be added later in the same way. Check Risk Manager passes them through unchanged, and only the core-adapter can decrypt them, just before the Core call. Other fields, such as name and date of birth, rely on HTTPS.

1. **Encrypt:** the sender encrypts the value with the core-adapter’s public key and puts the result in the same field.
2. **Check first:** the core-adapter validates token A, finds the tenant config and validates the request. If any of these fail, it decrypts nothing.
3. **Decrypt:** the core-adapter decrypts each encrypted field in the request. The key ID in the header selects the private key, which never leaves the key service. The key service unwraps a one-time content key, and the core-adapter uses that to decrypt the value in memory.
4. **Validate:** the core-adapter checks the tenant and time in the header, then checks that the result is a valid card or account number.
5. **Send:** the clear value goes into the Core request over HTTPS. It is never cached, stored or returned, and is dropped when the lookup ends.

### Proposed encryption format

Each value is a [JSON Web Encryption](https://datatracker.ietf.org/doc/html/rfc7516) string, so both fields stay strings and the schema does not change. The header looks like this:

```json
{
  "alg": "RSA-OAEP-256",
  "enc": "A256GCM",
  "kid": "core-adapter-fields-2026-12",
  "tenantId": "fi-001",
  "iat": 1798650000
}
```

- **Tamper protection:** the header is readable but integrity protected, so changing the tenant or time makes decryption fail.
- **Replay:** reject a value more than 5 minutes old, or one whose `tenantId` differs from the tenant in token A.
- **Algorithms:** accept only this `alg` and `enc` pair.
- **Failures:** every decryption failure returns the same code and message, so a caller cannot probe for the cause.

If the sender already encrypts another way, such as with keys held in the ATM’s hardware, steps 1 and 3 change and the rest stays the same.

### Keys

- **Storage:** the private key is held in a key service backed by a hardware security module and cannot be exported.
- **Access:** only the core-adapter’s service identity can use it, and every use is audited.
- **Separation:** each environment has its own key pair. These keys belong to the core-adapter, so they are not in the tenant config.
- **Rotation:** publish the new public key, keep both keys active until every sender has switched, then disable the old one. Encrypted values are not stored, so nothing needs re-encrypting.
- **Latency:** the key service calls, one per encrypted field, count toward `totalTimeoutMs`.

## Contract

Check Risk Manager calls the core-adapter’s existing customer search, `POST /coreAdapter/v1/customers/search`. Every tenant uses this contract, and the core-adapter translates it for each Core. The request and response schemas are the current core-adapter formats; the `status` values, error body and field encryption format are proposed.

### Request

```json
{
  "accountType": "string",
  "customerId": "string",
  "firstName": "string",
  "lastName": "string",
  "businessName": "string",
  "accountNumber": "string",
  "phoneNumber": "string",
  "homePhone": "string",
  "dateOfBirth": "string",
  "driversLicenseNumber": "string",
  "nationalId": "string",
  "debitCardNumber": "string"
}
```

Every field is optional, but at least one search field must be filled; otherwise the request is rejected (see Validation). Check Risk Manager fills every field it has and leaves the rest null.

The schema has no tenant field, so the tenant comes from the access token. `debitCardNumber` and `accountNumber` always hold encrypted values; a clear or masked number is rejected.

Example with a name and a debit card number:

```http
POST /coreAdapter/v1/customers/search
Authorization: Bearer <token A, issued to Check Risk Manager>
X-Correlation-Id: 7d0c5b1e-3c1a-4c55-9a53-0f6b8f1f2a10
Content-Type: application/json

{
  "accountType": null,
  "customerId": null,
  "firstName": "Jane",
  "lastName": "Doe",
  "businessName": null,
  "accountNumber": null,
  "phoneNumber": null,
  "homePhone": null,
  "dateOfBirth": null,
  "driversLicenseNumber": null,
  "nationalId": null,
  "debitCardNumber": "<encrypted card number>"
}
```

For the sample tenant, the core-adapter decrypts the card number and sends every filled field, shown here with a test card number:

```http
POST https://core-api.fi-001.example.com/v1/customers/search
Authorization: Bearer <token B, issued by the Core>
X-Correlation-Id: 7d0c5b1e-3c1a-4c55-9a53-0f6b8f1f2a10
Content-Type: application/json

{
  "firstName": "Jane",
  "lastName": "Doe",
  "debitCardNumber": "4111111111111111"
}
```

This sample Core uses JSON and the contract’s field names. For a Core that uses XML, its adapter class would build an XML body from the same request, for example:

```xml
<CustomerSearchRequest>
  <FirstName>Jane</FirstName>
  <LastName>Doe</LastName>
  <CardNumber>4111111111111111</CardNumber>
</CustomerSearchRequest>
```

The XML names are illustrative. Check Risk Manager sends and receives the same JSON contract in both cases.

### Validation

The core-adapter validates every request before it decrypts anything or calls the Core. A request that fails validation gets a 400 response.

| Check | Code | Message |
| --- | --- | --- |
| No search field is filled | `NO_SEARCH_CRITERIA` | At least one search field is required. |
| A field has the wrong format or is too long, or the JSON cannot be read | `INVALID_REQUEST` | The request is not valid. |

A field that is null, empty or only spaces counts as not filled. `accountType` does not count as a search field on its own, because it only describes an account number.

Response when no search field is sent:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "code": "NO_SEARCH_CRITERIA",
  "message": "At least one search field is required.",
  "correlationId": "7d0c5b1e-3c1a-4c55-9a53-0f6b8f1f2a10"
}
```

For `INVALID_REQUEST`, the body also has a `fields` list with the names of the fields that failed, for example `["dateOfBirth"]`, but never their values.

Check Risk Manager should make the same search field check before it calls, so this error only appears when something is wrong.

### Response

```json
{
  "relatedCustomers": [
    {
      "customer": {
        "id": "string",
        "firstName": "string",
        "lastName": "string",
        "dateOfBirth": "string",
        "rimNo": 0,
        "rimType": "string",
        "company": "string",
        "gender": "string",
        "phone1Ext": 0,
        "phone2Ext": 0,
        "phone3Ext": 0,
        "tinFormat": "string",
        "ssn": "string",
        "taxId": "string",
        "address": {
          "work": {
            "address1": "string",
            "address2": "string",
            "address3": "string",
            "city": "string",
            "state": "string",
            "zipCode": "string",
            "country": "string"
          }
        },
        "contactPreference": "string",
        "email": { "personal": "string" },
        "phone": {
          "work": "string",
          "home": "string",
          "cell": "string",
          "alternate": "string"
        },
        "occupation": "string",
        "type": "string",
        "additionalInfo": {}
      },
      "relationship": "string"
    }
  ],
  "status": "string"
}
```

Example when one customer is found:

```json
{
  "relatedCustomers": [
    {
      "customer": {
        "id": "C-48213",
        "firstName": "Jane",
        "lastName": "Doe"
      },
      "relationship": "PRIMARY_OWNER"
    }
  ],
  "status": "FOUND"
}
```

For this lookup, the core-adapter fills only the fields the Risk Engine Adapter uses. It leaves out `ssn` and `taxId` unless the Risk Engine Adapter is confirmed to need them.

### Error response

Every 4xx and 5xx response has the same basic body:

```json
{
  "code": "CORE_TIMEOUT",
  "message": "The Core did not respond in time.",
  "correlationId": "7d0c5b1e-3c1a-4c55-9a53-0f6b8f1f2a10"
}
```

The `message` is fixed text for each code and never repeats a submitted value or the Core’s own error text. The codes are listed under Match and failure handling.

## Match and failure handling

Only a confirmed match adds customer details to the Risk Engine Adapter request. The core-adapter never picks between several matches.

| Result | HTTP | Status or code | core-adapter behavior |
| --- | --- | --- | --- |
| One customer, or the holders of one account | 200 | `FOUND` | Returns each holder with a `relationship` |
| No customer matches all the fields sent | 200 | `NOT_FOUND` | Returns an empty list |
| Several unrelated customers | 200 | `AMBIGUOUS` | Returns an empty list |
| Lookup disabled for the tenant | 200 | `SKIPPED` | Does not call the Core |
| No search field in the request | 400 | `NO_SEARCH_CRITERIA` | Does not call the Core |
| Malformed request | 400 | `INVALID_REQUEST` | Does not call the Core |
| Card or account number is clear, masked, expired or cannot be decrypted | 400 | `DECRYPTION_FAILED` | Does not call the Core, even if other fields were sent; alerts support |
| Missing, expired or invalid token | 401 | `UNAUTHORIZED` | Does not call the Core |
| Wrong scope, or a tenant with no config | 403 | `FORBIDDEN` | Does not call the Core |
| Fault inside the core-adapter | 500 | `INTERNAL_ERROR` | Alerts support |
| Core returns a 4xx, or a response its adapter class cannot read | 502 | `CORE_ERROR` | On a 401, gets a new token and retries once; then alerts support |
| Key service unavailable | 503 | `KEY_SERVICE_UNAVAILABLE` | Retries once if time remains; then alerts support |
| Core connection error or 5xx, or circuit breaker open | 503 | `CORE_UNAVAILABLE` | Retries once if time remains; never while the breaker is open |
| Core does not answer within `totalTimeoutMs` | 504 | `CORE_TIMEOUT` | No retry; the time is used up |

For any result other than `FOUND` or `SKIPPED`, the `onFailure` setting decides what happens next. It belongs in Check Risk Manager’s own tenant settings, so it still applies when the core-adapter itself is down:

- **`CONTINUE` (recommended default):** send the risk request to the Risk Engine Adapter without customer details, with the lookup status attached so the risk rules can weigh it.
- **`HOLD`:** still call the Risk Engine Adapter, but return at least an on-hold decision for the check.

`CONTINUE` is recommended because `HOLD` would put every check on hold during a Core outage. The choice is a risk decision for each institution. `SKIPPED` always continues to the Risk Engine Adapter without customer details.

Repeated `CORE_UNAVAILABLE` or `CORE_TIMEOUT` results open a circuit breaker for that tenant only, so one slow Core does not delay deposits at the others.

Retries happen in the core-adapter. Check Risk Manager retries only once, with a new token, after a 401.

## Security

- **Outbound calls:** a configurable URL could be pointed at an internal system. Allow only HTTPS hosts on the allow-list, and do not follow redirects.
- **Config changes:** a second person approves changes to `baseUrl`, `tokenUrl`, `clientIdRef` or `clientSecretRef`, and every change is audited.
- **Storage:** customer details stay in memory for the length of the request. Only config and access tokens are cached, separately per tenant.

### Card data and logs

The core-adapter is in PCI DSS scope because [systems that decrypt card data are in scope](https://blog.pcisecuritystandards.org/faq-how-does-encrypted-cardholder-data-impact-pci-dss-scope). So are the key service and whichever system encrypts the number.

Check Risk Manager carries only the encrypted number and holds no key. That may reduce its scope, but [encryption alone does not remove it](https://www.pcisecuritystandards.org/faq/articles/Frequently_Asked_Question/Is-encrypted-cardholder-data-in-scope-for-PCI-DSS), so a PCI assessor has to confirm.

PCI DSS sets two limits that matter here. A stored card number [must be unreadable](https://www.pcisecuritystandards.org/faqs/1222/) (Requirement 3.5.1), and a log file is storage. A displayed one may show [at most the BIN and last four digits](https://pcisecuritystandards.org/faq/articles/Frequently_Asked_Question/how-can-an-entity-meet-pci-dss-requirements-for-pan-masking-and-truncation-if-it-has-migrated-to-8-digit-bins) without a documented business need (Requirement 3.4.1).

| Where it could leak | Control |
| --- | --- |
| Request and response bodies | Body logging is off in every environment, including HTTP client and server debug logs |
| Application logs | Only approved fields are logged: correlation ID, tenant, names of the search fields used, encryption key ID, status, HTTP code, latency. Encrypted values are not logged either. Whether to also log the last 4 digits of card and account numbers is to be decided with the architects |
| Objects printed by code | Card and account numbers have their own types, whose `toString()` and logged form are masked |
| Error messages | They name the field, never its value |
| URLs and headers | Sensitive values travel only in the POST body; `Authorization` is redacted |
| API gateway and tracing tools | Payload capture is off for this route |
| Memory dumps | Off in production. Java cannot guarantee that a decrypted number is wiped from memory after use |

- **Backstop:** a log filter masks any 13 to 19 digit number that passes the card checksum. It catches mistakes but does not replace the controls above. Account numbers have no such checksum, so it cannot catch them.
- **Release test:** send a test card number, account number and SSN through the success, decryption failure, error and timeout paths. Fail the build if any of them appears in full in any log.
- **Never accepted:** CVV, PIN and magnetic stripe data have no field in the contract.
- **Other sensitive fields:** `ssn`, `taxId`, `nationalId`, `driversLicenseNumber`, `dateOfBirth` and account numbers are not card data, but follow the same logging rules.

## Open questions

The first question decides which systems must change before searching by card or account number works.

1. Which system encrypts the card number and account number, in what format and with whose key? The Authorize call on the sequence slide carries only a masked card number, and does not say whether Account is encrypted.
2. Is the core-adapter already covered by a PCI DSS assessment?
3. Do the Cores accept clear card and account numbers over HTTPS, or do they expect their own encryption?
4. Do other systems already call this API with clear card or account numbers? Rejecting clear values would break them.
5. Does Check Risk Manager or the Risk Engine Adapter need to read the account number? If so, an encrypted value alone is not enough for them.
6. Should any other fields be encrypted, such as national ID, driver’s license number, name or date of birth? For now, only the card number and account number are.
7. For the architects: should the core-adapter log the last 4 digits of card and account numbers, or not log them at all?
8. Does `Account` in the ATM’s Authorize call hold the real account number, or only a type such as checking? Authorize runs before the NDC request, so the ATM may not know the number yet. If it holds only a type, ATM deposits cannot be searched by account number.
9. Which customer fields does the Risk Engine Adapter use?
10. What customer details can TellerNow Server send with its risk request?
11. Is the core-adapter the service meant by “Core Banking Adapter” on the “How It Works - ATM” slide, and which Cores does it already support?
12. Which Cores come first, what format does each use (JSON, XML or other), and does each take every search at a single path? The design assumes a single path. Can each search by several fields at once and return only customers that match all of them? The design assumes so.
13. Which NFS server and folder will hold the config files in each environment, and can the core-adapter and the pipeline both reach it?
14. How long does the ATM wait for the Authorize response? The Core lookup and the Risk Engine Adapter call must both fit inside it.
15. Are the request and response schemas still current? The request comes from a page titled “Start ATM Session - Deprecated”.
16. Does the `relatedCustomers` response belong to `/customers/search`? In the source it follows a different request, one that uses `accountSelector` with `bankNumber` and `internalClassifier`.
17. Which `status` values does the core-adapter return today, and does it already have an error format?
18. Which identity provider issues tokens for the core-adapter, and can it add a tenant claim?
19. Is the core-adapter one service with an adapter class per Core, or a separate service per Core? The design assumes one service.
