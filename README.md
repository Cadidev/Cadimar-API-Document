# Cadimar API Documentation — Agency Platform

**Documentation version:** 2.0.0  
**Platforms:** TikTok, Facebook, Google, Snapchat


## Contents

1. [Connection and authentication](#connection-and-authentication)
2. [Responses, errors and retries](#responses-errors-and-retries)
3. [Endpoint index](#endpoint-index)
4. [TikTok](#tiktok)
5. [Facebook](#facebook)
6. [Google](#google)
7. [Snapchat](#snapchat)
8. [Wallet, profile and registration](#wallet-profile-and-registration)
9. [Integration examples](#integration-examples)
10. [Changes from v1.1.0](#changes-from-v110)

## Connection and authentication

| Setting | Value |
| --- | --- |
| Base URL | `https://api.cadimar.net` |
| API prefix | `/api/dealer` |
| Authentication | `X-API-Key` request header |
| JSON request header | `Content-Type: application/json` |
| Optional money-command header | `Idempotency-Key` |

```http
X-API-Key: YOUR_API_KEY
Content-Type: application/json
```

An active Cadimar account with a valid API key is required. Cookies and JWTs do not replace the dealer API key. Keep the key on your server and out of browser bundles, screenshots and logs. Obtain the initial key through your Cadimar account/contact; the rotation endpoint below requires an existing valid key.

The API key identifies the dealer's **owned workspace**. Lists, wallet data and account actions are scoped to that workspace. You do not need `X-Organization-Id`; sending another workspace ID cannot switch ownership.

Use the external Ads ID returned by the account list in account URL paths. Treat all Ads IDs as strings. The internal `id` field is not the path ID. Cadimar processes each request for the selected account. No additional routing parameters are required. If multiple records have the same Ads ID inside your workspace, the API returns HTTP **409**; contact Cadimar to resolve the duplicate.

Supported advertising platforms: **TikTok, Facebook, Google and Snapchat**.

Available operations depend on the account. An operation unavailable for an account may return HTTP **422**. Cadimar's fees, account status requirements and processing rules apply.

## Responses, errors and retries

### Response envelope

`code` is a **string** matching the HTTP status. `data` is an array for list endpoints, an object for object endpoints, or `{}` when no payload is returned. Fields within data may be `null` when unavailable. Examples show the fields needed for partner integration; ignore unrecognized response fields for forward compatibility.

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Request completed successfully",
  "data": {}
}
```

Pending money request:

```json
{
  "code": "202",
  "status": "PENDING",
  "message": "Request is being processed",
  "data": {}
}
```

Invalid, missing API key or inactive account:

```json
{
  "code": "401",
  "status": "FAILED",
  "message": "Invalid or missing API Key",
  "data": {}
}
```

| HTTP | Meaning / client action |
| --- | --- |
| 200 | Successful response. For account commands, acceptance may precede the next balance snapshot. |
| 202 | Pending processing. Do not submit the same command again as a new transaction. |
| 400 | Invalid fields, invalid amount, insufficient balance, or rejected command. Read `message`. |
| 401 | Missing/invalid API key or inactive account. |
| 403 | Permission or workspace access denied. |
| 404 | Account/record not found or inaccessible. |
| 409 | Ambiguous Ads ID or conflicting record. |
| 422 | Operation unavailable for the selected account. |
| 429 | Rate limit. Wait for the `Retry-After` header before trying again. |
| 500 | Unexpected server error; the outcome of a money request may require verification. |
| 503 | TikTok account synchronization failed; account list was not returned as a successful snapshot. |

Common statuses are `SUCCESS`, `PENDING`, `FAILED` and `ERROR`. TikTok account refresh can return `SYNC_FAILED` with HTTP 503. Some operations preserve their specific status, including `FAILED` on a rename HTTP 500 response. Check HTTP status and `status`; do not use exact message text as a stable machine contract.

### Idempotency and money commands

For top-up and TikTok withdrawal requests, send a unique `Idempotency-Key` for each intended money command. The accepted format is **1–96 characters** from `A–Z`, `a–z`, `0–9`, `.`, `_`, `:`, `-`; a UUID is suitable.

- Reuse the same key and unchanged command when retrying the same intended operation through the existing wallet replay mechanism.
- Never reuse a key for a different amount/account/operation.
- The header is optional for dealer compatibility. Without it, each HTTP request gets a new internal key and is treated as a new command.
- Do not blindly resend money requests after a timeout, HTTP 202 or server error. Reconcile wallet/account history and contact Cadimar if the outcome is unclear. An idempotency key is not a transaction status lookup API.
- Use positive decimal amounts; two decimal places are recommended. Fees, currency rules, portfolio limits and account minimums are validated by Cadimar.
- Account balances and wallet balances have different meanings. A top-up may debit the wallet by the amount plus the configured fee. Do not calculate the final wallet deduction solely from `amount`.

Rate limits are deployment-configurable. Handle HTTP 429 and `Retry-After` instead of assuming a fixed allowance. Avoid concurrent money commands on the same account.

## Endpoint index

All paths below include `/api/dealer`.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/dealer/tiktok/accounts` | List TikTok accounts |
| POST | `/api/dealer/tiktok/accounts/{uid}/transaction` | TikTok top-up or withdrawal |
| POST | `/api/dealer/tiktok/accounts/{uid}/rename` | Rename TikTok account |
| POST | `/api/dealer/tiktok/accounts/{uid}/partners` | Add Business Center partner |
| DELETE | `/api/dealer/tiktok/accounts/{uid}/partners/{idbc}` | Remove Business Center partner |
| GET | `/api/dealer/facebook/accounts` | List accounts |
| POST | `/api/dealer/facebook/accounts/{adsId}/topup` | Top up account |
| POST | `/api/dealer/facebook/accounts/{adsId}/bind` | Assign account to dealer workspace |
| DELETE | `/api/dealer/facebook/accounts/{adsId}/unbind` | Unassign account from dealer workspace |
| POST | `/api/dealer/facebook/accounts/{adsId}/rename` | Rename account |
| GET | `/api/dealer/google/accounts` | List accounts |
| POST | `/api/dealer/google/accounts/{adsId}/topup` | Top up account |
| POST | `/api/dealer/google/accounts/{adsId}/bind` | Assign account to dealer workspace |
| DELETE | `/api/dealer/google/accounts/{adsId}/unbind` | Unassign account from dealer workspace |
| POST | `/api/dealer/google/accounts/{adsId}/rename` | Rename account |
| GET | `/api/dealer/snapchat/accounts` | List accounts |
| POST | `/api/dealer/snapchat/accounts/{adsId}/topup` | Top up account |
| POST | `/api/dealer/snapchat/accounts/{adsId}/bind` | Assign account to dealer workspace |
| DELETE | `/api/dealer/snapchat/accounts/{adsId}/unbind` | Unassign account from dealer workspace |
| POST | `/api/dealer/snapchat/accounts/{adsId}/transaction` | Alternative top-up contract |
| GET | `/api/dealer/snapchat/accounts/{adsId}/transactions` | Account transaction history |
| GET | `/api/dealer/wallet` | Wallet balance and total deposits |
| GET | `/api/dealer/auth/profile` | Dealer profile |
| POST | `/api/dealer/auth/generate-api-key` | Rotate the current API key |
| POST | `/api/dealer/accounts/register` | Submit an ad account registration request |
| GET | `/api/dealer/accounts/registration-requests` | Registration request history |
| GET | `/api/dealer/transactions` | Workspace wallet ledger |
| GET | `/api/dealer/health` | API health payload |

The current dealer controllers do **not** expose a Facebook/Google `/transaction` endpoint, Snapchat `/rename`, a Facebook/Google/Snapchat refund/reset endpoint, or `/api/dealer/tiktok/accounts/{uid}/auto-deposit`. Only the partner endpoints listed here are covered by this reference.

## TikTok

### List accounts

```http
GET /api/dealer/tiktok/accounts
```

Returns `data` as an array. The service refreshes the dealer TikTok snapshot when the recorded update is at least ten minutes old. A required refresh failure returns HTTP 503 with `status: "SYNC_FAILED"` rather than a successful incomplete list.

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "TikTok accounts fetched successfully",
  "data": [{
    "id": 1,
    "uid": "7234567890123456789",
    "status": "Active",
    "balance": 1000.50,
    "account": "TikTok Account Name",
    "validBalance": 950.00,
    "frozenBalance": 50.50,
    "totalMoney": 5000.00,
    "timezone": "UTC+07:00",
    "autoDepositEnabled": true,
    "autoDepositThreshold": 100.00,
    "autoDepositAmount": 500.00,
    "note": "Account note",
    "paymentMethod": "PORTFOLIO_PAY_AS_GO",
    "budget": 10000.00,
    "budgetCost": 2500.00,
    "budgetFrequencyUsedCount": 7,
    "budgetFrequencyRemainingCount": 3,
    "budgetMinimumAmount": 10.00,
    "partners": [{"idbc": "123456789"}]
  }]
}
```

| Field | JSON type | Meaning |
| --- | --- | --- |
| `id` | number | Cadimar internal record ID |
| `uid` | string | TikTok Ads ID used in route paths |
| `account` | string | Account name |
| `status` | string | Stored account status; e.g. Active, Disabled, Unknown |
| `balance` | number/null | Account balance |
| `validBalance` | number/null | Available balance |
| `frozenBalance` | number/null | Frozen balance |
| `totalMoney` | number/null | Recorded total funded amount |
| `timezone` | string/null | Account timezone |
| `autoDepositEnabled` | boolean | Current auto-deposit setting |
| `autoDepositThreshold` | number/null | Current trigger threshold |
| `autoDepositAmount` | number/null | Current auto-deposit amount |
| `note` | string/null | Account note |
| `paymentMethod` | string | Payment mode from its BC configuration; fallback `BALANCE` |
| `budget`, `budgetCost` | number/null | Portfolio limit and spent amount |
| `budgetFrequencyUsedCount`, `budgetFrequencyRemainingCount` | number/null | Budget adjustment quota |
| `budgetMinimumAmount` | number/null | Minimum budget adjustment |
| `partners` | array | Objects containing string `idbc` |

The auto-deposit fields are readable here. The configuration endpoint documented in v1.1.0 is not mapped in the current dealer controller; manage that setting through the supported Cadimar interface.

### Top up / withdraw

```http
POST /api/dealer/tiktok/accounts/{uid}/transaction
```

```json
{"amount": 100.00, "type": "Top-up"}
```

| Field | Required | Rules |
| --- | --- | --- |
| `amount` | Yes | Decimal greater than zero; Cadimar account rules also apply |
| `type` | Yes | `Top-up` or `Withdraw`, case-insensitive |

For withdrawal use `{"amount": 50.00, "type": "Withdraw"}`. The transaction method is set to `API`. Responses use the common envelope: HTTP 200, 202, 400 or an error status. Successful/pending responses do not include a transaction object (`data` is `{}`).

### Rename

```http
POST /api/dealer/tiktok/accounts/{uid}/rename
```

```json
{"name": "New TikTok Account Name"}
```

`name` must be nonblank. Success `data`: `{"uid":"7234567890123456789","newName":"New TikTok Account Name"}`.

### Add partner

```http
POST /api/dealer/tiktok/accounts/{uid}/partners
```

```json
{"idbc": "123456789"}
```

`idbc` must be a nonblank string. Success `data`: `{"idbc":"123456789"}`.

### Remove partner

```http
DELETE /api/dealer/tiktok/accounts/{uid}/partners/{idbc}
```

No request body. Success `data`: `{"idbc":"123456789"}`. The account must belong to the dealer's owned workspace for both partner operations.

## Facebook

### List accounts

```http
GET /api/dealer/facebook/accounts
```

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Facebook accounts fetched successfully",
  "data": [
    {
      "id": 1,
      "facebookAdsId": "123456789012345",
      "name": "Facebook Account Name",
      "status": "Active",
      "balance": 100.5,
      "totalMoney": 500,
      "timezone": "UTC+07:00",
      "topupFee": 3.5,
      "note": "Account note"
    }
  ]
}
```

`data` is an unpaginated array of accounts in the dealer workspace.

| Field | JSON type | Meaning |
| --- | --- | --- |
| `id` | number | Internal record ID; do not use in the Ads ID route path |
| `facebookAdsId` | string | External Facebook Ads ID used as `adsId` |
| `name`, `status` | string/null | Stored account name and status |
| `balance`, `totalMoney` | number/null | Account balance and recorded total funded amount |
| `timezone` | string/null | Account timezone |
| `topupFee` | number/null | Configured top-up fee percentage; `3.5` means 3.5% |
| `note` | string/null | Account note |

### Top up

```http
POST /api/dealer/facebook/accounts/{adsId}/topup
```

```json
{"amount": 100.50, "method": "API"}
```

`amount` is required and must be greater than zero. `method` is optional and defaults to `API`. Use the exact `facebookAdsId` returned by the list. Cadimar processes the command for the selected account.

Success is HTTP 200 with `status: "SUCCESS"`; a pending request is HTTP 202 with `status: "PENDING"`. `data` is `{}`. A validation, balance or command rejection normally returns HTTP 400. See the common money-command and retry rules.

### Rename

```http
POST /api/dealer/facebook/accounts/{adsId}/rename
```

```json
{"name": "New Facebook Account Name"}
```

`name` is required and nonblank. Availability depends on the selected account. Success `data`:

```json
{"facebookAdsId": "123456789012345", "newName": "New Facebook Account Name"}
```

### Bind: assign to dealer workspace

```http
POST /api/dealer/facebook/accounts/{adsId}/bind
```

```json
{"topupFee": 3.5}
```

`topupFee` is optional; use `{}` to omit it. It is a percentage, not a dollar amount. Facebook and Google require a JSON object body. The account must already be in the dealer workspace or be eligible for assignment as an unassigned account. Accounts owned by another workspace cannot be claimed.

This legacy route assigns a **Cadimar system account** to the dealer. It does not grant BM/email access on the advertising platform.

Success `data`:

```json
{"facebookAdsId": "123456789012345", "userId": 42, "username": "dealer_example"}
```

### Unbind: remove workspace assignment

```http
DELETE /api/dealer/facebook/accounts/{adsId}/unbind
```

No request body. The account must currently belong to the dealer. Success `data`:

```json
{"facebookAdsId": "123456789012345"}
```

Unbind removes the Cadimar assignment; it does not request a balance reset, refund or external BM/email revoke.

## Google

### List accounts

```http
GET /api/dealer/google/accounts
```

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Google accounts fetched successfully",
  "data": [
    {
      "id": 1,
      "googleAdsId": "1234567890",
      "name": "Google Account Name",
      "status": "Active",
      "balance": 100.5,
      "totalMoney": 500,
      "timezone": "UTC+07:00",
      "topupFee": 3.5,
      "note": "Account note"
    }
  ]
}
```

`data` is an unpaginated array of accounts in the dealer workspace.

| Field | JSON type | Meaning |
| --- | --- | --- |
| `id` | number | Internal record ID; do not use in the Ads ID route path |
| `googleAdsId` | string | External Google Ads ID used as `adsId` |
| `name`, `status` | string/null | Stored account name and status |
| `balance`, `totalMoney` | number/null | Account balance and recorded total funded amount |
| `timezone` | string/null | Account timezone |
| `topupFee` | number/null | Configured top-up fee percentage; `3.5` means 3.5% |
| `note` | string/null | Account note |

### Top up

```http
POST /api/dealer/google/accounts/{adsId}/topup
```

```json
{"amount": 100.50, "method": "API"}
```

`amount` is required and must be greater than zero. `method` is optional and defaults to `API`. Use the exact `googleAdsId` returned by the list. Cadimar processes the command for the selected account.

Success is HTTP 200 with `status: "SUCCESS"`; a pending request is HTTP 202 with `status: "PENDING"`. `data` is `{}`. A validation, balance or command rejection normally returns HTTP 400. See the common money-command and retry rules.

### Rename

```http
POST /api/dealer/google/accounts/{adsId}/rename
```

```json
{"name": "New Google Account Name"}
```

`name` is required and nonblank. Availability depends on the selected account. Success `data`:

```json
{"googleAdsId": "1234567890", "newName": "New Google Account Name"}
```

### Bind: assign to dealer workspace

```http
POST /api/dealer/google/accounts/{adsId}/bind
```

```json
{"topupFee": 3.5}
```

`topupFee` is optional; use `{}` to omit it. It is a percentage, not a dollar amount. Facebook and Google require a JSON object body. The account must already be in the dealer workspace or be eligible for assignment as an unassigned account. Accounts owned by another workspace cannot be claimed.

This legacy route assigns a **Cadimar system account** to the dealer. It does not grant BM/email access on the advertising platform.

Success `data`:

```json
{"googleAdsId": "1234567890", "userId": 42, "username": "dealer_example"}
```

### Unbind: remove workspace assignment

```http
DELETE /api/dealer/google/accounts/{adsId}/unbind
```

No request body. The account must currently belong to the dealer. Success `data`:

```json
{"googleAdsId": "1234567890"}
```

Unbind removes the Cadimar assignment; it does not request a balance reset, refund or external BM/email revoke.

## Snapchat

### List accounts

```http
GET /api/dealer/snapchat/accounts
```

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Snapchat accounts fetched successfully",
  "data": [
    {
      "id": 1,
      "snapchatAdsId": "11111111-2222-3333-4444-555555555555",
      "name": "Snapchat Account Name",
      "status": "Active",
      "balance": 100.5,
      "totalMoney": 500,
      "timezone": "UTC+07:00",
      "topupFee": 3.5,
      "note": "Account note",
      "currency": "USD"
    }
  ]
}
```

`data` is an unpaginated array of accounts in the dealer workspace.

| Field | JSON type | Meaning |
| --- | --- | --- |
| `id` | number | Internal record ID; do not use in the Ads ID route path |
| `snapchatAdsId` | string | External Snapchat Ads ID used as `adsId` |
| `name`, `status` | string/null | Stored account name and status |
| `balance`, `totalMoney` | number/null | Account balance and recorded total funded amount |
| `timezone` | string/null | Account timezone |
| `topupFee` | number/null | Configured top-up fee percentage; `3.5` means 3.5% |
| `note` | string/null | Account note |
| `currency` | string/null | Account currency |

### Top up

```http
POST /api/dealer/snapchat/accounts/{adsId}/topup
```

```json
{"amount": 100.50, "method": "API"}
```

`amount` is required and must be greater than zero. `method` is optional and defaults to `API`. Use the exact `snapchatAdsId` returned by the list. Cadimar processes the command for the selected account.

Success is HTTP 200 with `status: "SUCCESS"`; a pending request is HTTP 202 with `status: "PENDING"`. `data` is `{}`. A validation, balance or command rejection normally returns HTTP 400. See the common money-command and retry rules.

### Alternative top-up transaction contract

```http
POST /api/dealer/snapchat/accounts/{adsId}/transaction
```

```json
{"amount": 100.50, "type": "Top-up"}
```

Only `Top-up` is accepted (case-insensitive); `Withdraw` is not supported on this route. `amount` must be positive. Method is fixed to `API`. Responses match the Snapchat top-up envelope.

### Bind: assign to dealer workspace

```http
POST /api/dealer/snapchat/accounts/{adsId}/bind
```

```json
{"topupFee": 3.5}
```

`topupFee` is optional; use `{}` to omit it. It is a percentage, not a dollar amount. Snapchat also accepts an omitted request body. The account must already be in the dealer workspace or be eligible for assignment as an unassigned account. Accounts owned by another workspace cannot be claimed.

This legacy route assigns a **Cadimar system account** to the dealer. It does not grant BM/email access on the advertising platform.

Success `data`:

```json
{"snapchatAdsId": "11111111-2222-3333-4444-555555555555", "userId": 42, "username": "dealer_example"}
```

### Unbind: remove workspace assignment

```http
DELETE /api/dealer/snapchat/accounts/{adsId}/unbind
```

No request body. The account must currently belong to the dealer. Success `data`:

```json
{"snapchatAdsId": "11111111-2222-3333-4444-555555555555"}
```

Unbind removes the Cadimar assignment; it does not request a balance reset, refund or external BM/email revoke.

### Account transaction history

```http
GET /api/dealer/snapchat/accounts/{adsId}/transactions
```

Returns an unpaginated `data` array, newest first, scoped to this account and the dealer workspace.

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Snapchat transactions fetched successfully",
  "data": [{
    "id": 101,
    "snapchatAdsId": "11111111-2222-3333-4444-555555555555",
    "amountIn": 100.00,
    "amountOut": 0.00,
    "fee": 3.50,
    "refundFee": 0.00,
    "totalUsdDeducted": 103.50,
    "transactionType": "Top-up",
    "method": "API",
    "status": "SUCCESS",
    "balanceBefore": 1000.00,
    "balanceAfter": 896.50,
    "createdAt": "2026-12-10T10:30:00"
  }]
}
```

Amounts are JSON numbers or `null`; dates are ISO local date-time strings. `balanceBefore`/`balanceAfter`, transaction status values and recorded fee values are passed through from the transaction record. Use the returned ledger values rather than calculating a final balance from the example.

## Wallet, profile and registration

### Wallet summary

```http
GET /api/dealer/wallet
```

```json
{
  "code": "200",
  "status": "SUCCESS",
  "message": "Dealer wallet fetched successfully",
  "data": {"balance": 1500.75, "totalDeposit": 10000.00}
}
```

`balance` is the current owned-workspace wallet balance; `totalDeposit` is its recorded total deposits. Both are decimal numbers.

### Profile

```http
GET /api/dealer/auth/profile
```

`data` fields: `id`, `username`, `email`, `balance`, `totalDeposit`, `active`. Wallet values are resolved from the owned workspace.

### Rotate API key

```http
POST /api/dealer/auth/generate-api-key
```

Authenticate using the **current** key. No request body. Success `data`: `{"apiKey":"NEW_API_KEY"}`. The previous key is replaced; update your integration's secret store before the next call. Do not invoke this endpoint as a connection check.

### Workspace wallet ledger

```http
GET /api/dealer/transactions
```

Returns an unpaginated `data` array ordered newest first. Fields: `id`, `description`, `type`, `amount`, `beforeBalance`, `afterBalance`, `createTime`. Amounts are decimals and `createTime` is an ISO local date-time. Transaction type/description values are the recorded ledger values.

### Submit an account registration request

```http
POST /api/dealer/accounts/register
```

Example for Google:

```json
{
  "accountName": "Example Google account",
  "productIndustry": "Retail",
  "productName": "Example products",
  "timezone": "UTC+07:00",
  "targetCountry": "United States",
  "budget": "500",
  "status": "pending",
  "platform": "Google",
  "shareTo": "advertiser@example.com",
  "facebookPage": "https://example.com",
  "websiteLink": "https://example.com",
  "currency": "USD",
  "note": "Integration request"
}
```

| Field | Requirement |
| --- | --- |
| `accountName`, `productIndustry`, `productName`, `timezone`, `targetCountry`, `budget`, `status` | Required non-null strings in the request DTO; platform validation also applies. Send meaningful values; use `pending` for a new request. |
| `platform` | Send the intended platform, e.g. `TikTok`, `Facebook`, `Google`, `Snapchat`. |
| `shareTo` | Google/Snapchat require a valid receiving email. For Facebook this carries BM information; for TikTok it carries BC information. |
| `facebookPage` | Legacy field name: Google/Snapchat use it for website URLs and require at least one valid URL. Facebook uses it for customer fanpages when `fanpageSource` is `own`. |
| `websiteLink` | Optional website field; valid URL when provided. It does not replace the Google/Snapchat website list in `facebookPage`. |
| `fanpageSource` | Facebook: `cadimar` or `own`; the selected option must be enabled by Cadimar. Send explicitly. |
| `cadimarFanpageQuantity`, `cadimarShareProfile` | Facebook `cadimar` option: quantity 1–7 and a valid receiving Facebook profile URL are required. |
| `fanpageShareRecipient` | Facebook `own` option: one exact profile/email from Cadimar's configured sharing recipients is required, confirming access has been shared. Obtain current recipients from Cadimar. |
| `facebookPage` for Facebook `own` | At least one valid Facebook Page URL; maximum 7 pages. |
| `accountLink`, `currency`, `note` | Optional fields used by the registration workflow. |

Use `fanpageSource: "cadimar"` with a quantity/profile, or `fanpageSource: "own"` with page URLs and one configured sharing recipient. This is a request workflow: creation does not mean the ad account has already been issued.

Success `data` contains `registrationCode`.

### Registration history

```http
GET /api/dealer/accounts/registration-requests?platform=Google
```

The `platform` filter is optional and matched case-insensitively. Returns an unpaginated workspace-scoped array. Each item contains `id`, `accountName`, `platform`, `status`, `budget`, `createAt`, `registrationCode`, `rejectionReason`. Note the field name **`createAt`**, not `createdAt`. Values such as `pending`, `contacting`, `waiting-creation`, `delivered-successfully` and `refuse` represent workflow states.

### Health

```http
GET /api/dealer/health
```

Response `data`: `{"timestamp":"2026-12-10T10:30:00","version":"2.0"}`. Use the standard API-key header with dealer requests; the health payload version is independent of the documentation version.

## Integration examples

### cURL: list and top up a Google account

```bash
curl 'https://api.cadimar.net/api/dealer/google/accounts' \
  -H "X-API-Key: $CADIMAR_API_KEY"

curl 'https://api.cadimar.net/api/dealer/google/accounts/1234567890/topup' \
  -X POST \
  -H "X-API-Key: $CADIMAR_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: google-topup-order-20261210-001' \
  --data '{"amount":100.50,"method":"API"}'
```

### JavaScript (server-side fetch)

```javascript
async function cadimar(path, { method = 'GET', body, commandKey } = {}) {
  const response = await fetch(`https://api.cadimar.net/api/dealer${path}`, {
    method,
    headers: {
      'X-API-Key': process.env.CADIMAR_API_KEY,
      ...(body ? { 'Content-Type': 'application/json' } : {}),
      ...(commandKey ? { 'Idempotency-Key': commandKey } : {}),
    },
    ...(body ? { body: JSON.stringify(body) } : {}),
  });
  const payload = await response.json();
  if (!response.ok) {
    throw Object.assign(new Error(payload.message), {
      httpStatus: response.status,
      retryAfter: response.headers.get('Retry-After'),
      payload,
    });
  }
  return { httpStatus: response.status, ...payload };
}

const result = await cadimar('/facebook/accounts/123456789012345/topup', {
  method: 'POST',
  commandKey: 'facebook-topup-order-20261210-001',
  body: { amount: 100.50, method: 'API' },
});
if (result.httpStatus === 202) {
  console.log('Pending; reconcile before submitting another money command.');
} else {
  console.log(result.status, result.message);
}
```

### Python (requests)

```python
import os
import requests

response = requests.post(
    'https://api.cadimar.net/api/dealer/snapchat/accounts/'
    '11111111-2222-3333-4444-555555555555/topup',
    headers={
        'X-API-Key': os.environ['CADIMAR_API_KEY'],
        'Idempotency-Key': 'snapchat-topup-order-20261210-001',
    },
    json={'amount': 100.50, 'method': 'API'},
    timeout=(10, 90),
)
payload = response.json()
if response.status_code == 202:
    print('Pending:', payload['message'])
elif response.ok:
    print(payload['status'], payload['message'])
else:
    print(response.status_code, payload.get('message'))
# A timeout does not prove a money command failed. Do not retry with a new key.
```

## Changes from v1.1.0

### 2.0.0 — 2026-12-10

- Expanded the TikTok-only reference to Facebook, Google and Snapchat.
- Added top-up, rename where available, system assignment/unassignment, and Snapchat transaction history.
- Added TikTok rename, profile, key rotation, registration and wallet ledger documentation.
- Corrected authentication failures from HTTP 403 to HTTP 401.
- Documented the common `code` / `status` / `message` / `data` response envelope, pending and refresh errors.
- Documented workspace ownership and duplicate Ads ID conflicts.
- Documented optional dealer idempotency keys and safe reconciliation of pending/unclear money commands.
- Marked the old dealer TikTok auto-deposit configuration route as unavailable in the current implementation; kept its readable account fields.
- Distinguished system `/bind` from platform BM/email access and from refund/reset operations.

### 1.1.0 — 2026-09-09

Added wallet summary, TikTok portfolio budget/quota fields and frozen balance.

### 1.0.0 — 2025-12-29

Initial TikTok accounts, transactions and partner management reference.

## Support

- Email: support@cadimar.net
- Application: https://app.cadimar.net
