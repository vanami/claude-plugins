---
name: credpass
description: Load this when building, porting from BankID or debugging a CredPass login or signing integration. It covers organisations and review in the CredPass portal or MCP server, domain TXT proof, RP mTLS certificates from a CSR, auth/sign/collect/cancel, the animated QR and same-device link, hint codes, and verifying completionData offline against the JWKS.
---

# CredPass integration skill

CredPass is a digital ID app. A person sets it up by reading the chip in their passport or national ID card and taking a selfie. A relying party (RP, your developer's service) then lets them log in and sign with it. The RP API copies Swedish BankID: `auth`, `sign`, `collect` and `cancel`, an animated QR code, mTLS client certificates and the same hint codes. The human-facing guide is https://credpass.eu/developers and the field reference is https://credpass.eu/developers/reference (OpenAPI 3.1). This skill is the same contract, written for an agent.

Rules for you, the agent:
- Run every step yourself. Hand the human only what needs them: publishing a DNS record, scanning a QR code with the CredPass app, and approving a login on their phone.
- Never put real identity data in code, fixtures, logs or examples. Use the synthetic person Tolvan Tolvansson, personal number `191212121212`, born `1912-12-12`, passport `XA0000017`.
- Never log `completionData`, `qrStartSecret` or the private key.

---

## 1. Mental model

1. Browser → **your backend** → CredPass RP API over **mTLS**. The browser never calls CredPass and never sees the client key or `qrStartSecret`.
2. Your backend calls `POST /rp/v1/auth` (login) or `/rp/v1/sign` (sign a text) and gets `orderRef`, `autoStartToken`, `qrStartToken` and `qrStartSecret`. Note the time the answer arrived.
3. On a computer, the page shows an **animated QR code**. Your backend computes a new frame every second from `qrStartToken`, `qrStartSecret` and the seconds since step 2. Only the frame string or image goes to the browser.
4. On a phone, the page shows a link that opens the app: `https://app.credpass.eu/?autostarttoken=<autoStartToken>&redirect=<your page>`.
5. The app shows your **registered display name**, a **verified domain** and the text. The user confirms with Face ID, a fingerprint or the passcode.
6. Your backend calls `POST /rp/v1/collect` **every 2 seconds**: `pending` → `complete` or `failed`. No more than one collect per order per second.
7. Timings: the order must be **scanned within 30 s**, then **approved within 180 s**. After 30 s unscanned, start a new order.
8. The first final collect deletes the order. **`completionData` comes back once.** Store what you need from that answer. A later collect gets `404 notFound`.
9. Verify `completionData.signature` and `statusAttestation` offline against the published JWKS, then key the account on **`user.subject`**.
10. To abandon an order (the user closed the dialog), call `POST /rp/v1/cancel`.

## 2. Environments and URLs

| | Production | Test |
|---|---|---|
| RP API (mTLS) | `https://api.credpass.eu` | `https://api.test.credpass.eu` |
| Same-device link | `https://app.credpass.eu/?autostarttoken=…&redirect=…` | `https://app.test.credpass.eu/?autostarttoken=…&redirect=…` |
| JWKS | `https://credpass.eu/.well-known/jwks.json` | `https://test.credpass.eu/.well-known/jwks.json` |
| Issuer metadata | `https://credpass.eu/.well-known/jwt-vc-issuer` | `https://test.credpass.eu/.well-known/jwt-vc-issuer` |
| Credential `iss` | `https://credpass.eu` | `https://test.credpass.eu` (older test credentials: `https://test.id.hq24.com`) |
| Portal | `https://portal.credpass.eu` | `https://portal.test.credpass.eu` |
| MCP server | `https://portal.credpass.eu/mcp` | `https://portal.test.credpass.eu/mcp` |
| Demo RP | https://demo.credpass.eu | https://demo.test.credpass.eu |
| App | CredPass in the App Store (Google Play later) | the CredPass test build (TestFlight) |

- The two environments are separate. Each has its own RP CA, so a test certificate fails in production and the other way round. A CredPass set up in the test app works only against the test API.
- There are no shared test users. Every CredPass rests on a real chip and a live face check. Testers use their own passport or ID card.
- **Default to production.** An organisation in review works in production at once, but only for its own members (section 3.4). The test environment needs the TestFlight build.
- The API's server certificate is public, so the system root store verifies it. Do not pin it, and do not use the CredPass CA file as a root store for the server.

---

## 3. Setup

### 3.1 Fast path: the CredPass MCP server

Add the server once:

```sh
claude mcp add --transport http credpass https://portal.credpass.eu/mcp
# test environment:
claude mcp add --transport http credpass-test https://portal.test.credpass.eu/mcp
```

In other clients (Cursor and the like), add a remote MCP server with streamable HTTP transport and that URL. The first use opens a browser, where the developer approves by scanning a QR code with the CredPass app. There are no API keys. The developer must have set up CredPass in the app for that environment.

Tools. Every organisation tool takes `organisation`, the id from `list_organisations`. A developer with several companies switches by passing another id.

| Tool | Does |
|---|---|
| `list_organisations()` | The organisations this person is a member of: id and name |
| `create_organisation(name)` | New organisation, in review. `name` is the display name the app shows ("Log in to …"): 1 to 60 printable characters, no leading or trailing space. At most 5 new organisations per person per 24 h |
| `get_organisation(organisation)` | Review state (`pending` or `approved`), RP id, RP API base, domains with their TXT record (`txtName`, `txtValue`, `verified`), certificates (`fingerprint`, `notAfter`, `added`), members (`id`, `email`, `credpass` = joined, `role` = `owner` or `member`, `you`) |
| `rename_organisation(organisation, name)` | Changes the display name. **This starts a new review** |
| `add_domain(organisation, domain)` | Claims the registrable domain of `domain` (`login.shop.example.com` becomes `example.com`) and returns its TXT record. At most 20 domains |
| `verify_domain(organisation, domain)` | Looks up `_credpass.<domain>` now. At most 60 lookups per organisation per hour |
| `remove_domain(organisation, domain)` | Removes a domain. The app stops showing it within a minute |
| `issue_certificate(organisation, csr)` | Signs a PEM CSR. Returns the certificate PEM, the chain PEM (the issuing CA), the fingerprint and `notAfter`. At most 5 certificates at a time and 10 issued per day |
| `revoke_certificate(organisation, fingerprint)` | Revokes one. It stops working within a minute |
| `invite_member(organisation, email)` | Emails an invitation, valid 7 days. The invitee joins by logging in with CredPass. At most 50 members and 20 invitations per day |
| `remove_member(organisation, member_id)` | Owners can remove anyone. Anyone can remove themself. The last owner cannot be removed |
| `get_usage(organisation)` | Started and completed auth and sign orders per day for the last 30 days, plus completed totals for this month and last month. Counts only |
| `integration_guide()` | Returns this skill |

#### The run: zero to a first login

1. **Organisation.** Call `list_organisations()`. If the developer's company is there, use its id. If not, ask for the display name users should see and call `create_organisation(name)`. Keep the `organisation` id. From `get_organisation` note `rpId` (the `aud` of all evidence) and the RP API base.
2. **Domain.** Ask which domain the login page runs on. Call `add_domain(organisation, "<host>")`.
3. **DNS.** Give the human the exact record from the answer, in one message:
   ```
   Type:  TXT
   Name:  _credpass.example.com
   Value: credpass-verification=<token from txtValue>
   ```
   Some DNS consoles want the name without the zone (`_credpass`). Tell the human to keep the record in place: the portal checks it again every week and drops a domain whose record has been gone for about two weeks.
4. **Verify.** Check propagation with `dig +short TXT _credpass.example.com` until the value shows, then call `verify_domain`. If it fails, wait a minute and retry, but no more than 60 tries an hour.
5. **Key and CSR, made locally.** The private key never leaves the developer's machine:
   ```sh
   mkdir -p secrets && chmod 700 secrets
   openssl ecparam -name prime256v1 -genkey -noout | openssl pkcs8 -topk8 -nocrypt -out secrets/credpass-rp-key.pem
   openssl req -new -key secrets/credpass-rp-key.pem -subj "/CN=Example Bank" -out secrets/credpass-rp.csr
   chmod 600 secrets/credpass-rp-key.pem
   ```
   Accepted keys are ECDSA P-256 or P-384, or RSA of at least 2048 bits. CredPass sets the subject itself (`CN=<display name>, O=CredPass relying party`), so the CSR's subject does not matter.
6. **Certificate.** Call `issue_certificate(organisation, <contents of credpass-rp.csr>)`. Write `certificate` to `secrets/credpass-rp.pem` and `chain` to `secrets/credpass-rp-ca.pem`. The certificate is valid for 397 days and is registered within a minute.
7. **Protect the key.** Add `secrets/` (or the paths you chose) to `.gitignore` **before** anything else. Run `git status` and confirm that none of the files show. In production, load the key from a secret manager or a mounted file, never from the repo or an image layer.
8. **Smoke test** (wait up to a minute after issuing):
   ```sh
   curl --cert secrets/credpass-rp.pem --key secrets/credpass-rp-key.pem \
     -H 'Content-Type: application/json' -d '{"endUserIp":"192.0.2.10"}' \
     https://api.credpass.eu/rp/v1/auth
   ```
   A JSON answer with `orderRef` means the mTLS and the registration work. Cancel that order with `/rp/v1/cancel`.
9. **Build the integration**: start, QR and link, collect, verify, then sign in. See sections 4 to 7.
10. **First login.** Run it and ask the human to scan the QR code with the CredPass app. Only members of the organisation can complete orders while it is in review.
11. **Review.** Tell the human that a CredPass admin approves the organisation after checking the display name against the company and its verified domains. Until then, everyone else gets `failed` / `startFailed`, and the app tells them the service is in review. Colleagues who need to test should be invited with `invite_member`.

Renewal: about a month before `notAfter`, make a new key and CSR and call `issue_certificate`. The RP id and `user.subject` stay the same. Deploy the new pair, then `revoke_certificate` the old fingerprint.

### 3.2 Without MCP: the portal

Use the same steps in the web UI at https://portal.credpass.eu (test: https://portal.test.credpass.eu). The only login is CredPass, by scanning the portal's QR code. Organisation, **Domains**, **Certificates**, **Team** and **Usage** match the tools above. **Make key and certificate** makes a P-256 key in the browser tab and offers three downloads: `credpass-rp-key.pem` (the key, which exists only in that tab), `credpass-rp.pem` and `credpass-rp-ca.pem`. Or paste a CSR made with the openssl commands above.

### 3.3 Domains: what the app shows

- A verified domain is a **registrable domain**, meaning the public suffix plus one label (`example.com`, `example.co.uk`). One proof covers every subdomain. Private suffixes such as `github.io` are refused.
- The app shows **one** verified domain under your name: the order's `web.referringDomain` if a verified domain covers it, else the `returnUrl` host if one covers that, else your first verified domain. A domain you have not verified is never shown, and it is not an error either.
- So send `web.referringDomain` = the host the user is on (`login.example.com`) in every auth and sign request.

### 3.4 Review state

| State | Who can complete orders |
|---|---|
| `pending` (new organisation, or after a rename) | Only members of the organisation who joined with CredPass. Anyone else: `failed` / `startFailed`, and the app says "in review" |
| `approved` | Everyone |

Changes to the name, domains and review state reach the RP API within about a minute.

---

## 4. RP API reference

Every call is `POST`, `Content-Type: application/json`, over mTLS with your certificate and key. The body may be at most 1 MiB. Unknown fields are rejected with `invalidParameters`, and a field set to `null` counts as left out.

### 4.1 `POST /rp/v1/auth` and `POST /rp/v1/sign`

| Field | Type | Rules |
|---|---|---|
| `endUserIp` | string | **Required.** The user's browser IP as your backend sees it, IPv4 or IPv6 without a zone. Behind a proxy, take it from the header your trusted proxy sets |
| `userVisibleData` | base64 | Text the app shows. Optional for auth, **required for sign**. Base64 of UTF-8, 1 to 1,500 base64 characters (about 1,100 bytes of text) |
| `userVisibleDataFormat` | string | Leave it out for plain text (line breaks kept), or `simpleMarkdownV1`. Only together with `userVisibleData` |
| `userNonVisibleData` | base64 | Sign only. Signed but not shown, for example the SHA-256 of a PDF. 1 to 200,000 base64 characters |
| `returnUrl` | string | Accepted for BankID compatibility: `https`, at most 2,048 characters, no user info. **The app does not use it.** Use the link's `redirect` instead. It still counts for the shown domain (3.3) |
| `requirement` | object | See 4.2 |
| `web` | object | `referringDomain` (used, see 3.3), `userAgent`, `deviceIdentifier` (accepted, not used) |
| `app` | object | `appIdentifier`, `deviceOS`, `deviceModelName`, `deviceIdentifier`: accepted, not used |

Answer `200`:
```json
{"orderRef":"131daac9-16c6-4618-beb0-365768f37288","autoStartToken":"7c40b5c9-fa74-49cf-b98c-bfe651f9a7c6",
 "qrStartToken":"67df3917-fa0d-44e5-b327-edcc928297f8","qrStartSecret":"d28db9a7-4cde-429e-a983-359be676944c"}
```

### 4.2 `requirement`

| Field | Meaning | Failure |
|---|---|---|
| `personalNumber` | Only this Swedish personal number (12 digits) may complete the order. If the same person already has an order at your RP, both are cancelled and you get `400 alreadyInProgress` | wrong person: `failed`/`startFailed`. The older order: `failed`/`cancelled` |
| `risk` | `low`, `moderate` or `high`. Fails if the risk assessment is worse | `failed`/`startFailed` |
| `allowDocumentIdentity` | `true` accepts holders without a Swedish personal number, known by document number. **Off by default**, which means only holders with a Swedish personal number, as in BankID. Turn it on for an EU-wide audience | `failed`/`certificateErr` |
| `issuingStates` | Only documents from these ICAO 9303 states, for example `["SWE","NOR","FIN","DNK"]`. At most 300 unique codes of 1 to 3 capital letters (Germany is `D`) | `failed`/`certificateErr` |
| `documentTypes` | `["passport"]`, `["id_card"]` or both | `failed`/`certificateErr` |

A user who fails `allowDocumentIdentity`, `issuingStates` or `documentTypes` is told why in the app before approving.

### 4.3 `userVisibleData` and `simpleMarkdownV1`

- Encode as **standard base64 of the UTF-8 bytes**. Keep the exact base64 string you sent. Verification needs it, and for signatures you should archive it with the evidence.
- `simpleMarkdownV1` is BankID's format, implemented exactly. The same text works in both.

| Markup | Renders |
|---|---|
| `# `, `## `, `### ` at line start | headings |
| `+ ` at line start | unordered list |
| `+1 `, `+2 ` … (one or two digits) | ordered list, numbers as written |
| `\|A\|B\|`, then `\|:--\|--:\|`, then rows | table, at most 5 columns, head row bold |
| `---` alone on a line | rule |
| `*bold*` | bold (no italic) |
| `\#` `\+` `\|` `\*` `\-` `\\` | the character itself |

Every line is its own paragraph, and empty lines are not shown. A line that starts with `#`, `-`, `+` or `|` must follow the syntax. A lone `*` must be escaped (`5 \* 3`). An invalid document gets `400 invalidParameters` with `details` such as `userVisibleData is not valid simpleMarkdownV1: line 3: unclosed *`. The app never renders links or images.

### 4.4 `POST /rp/v1/collect`

Request `{"orderRef":"<uuid>"}`. Answer `{"orderRef","status","hintCode"?,"completionData"?}`.

| status / hintCode | Meaning | Show the user |
|---|---|---|
| `pending` / `outstandingTransaction` | Not scanned yet | "Scan the QR code with the CredPass app" (keep showing the QR) |
| `pending` / `userSign` | Scanned, waiting for approval | "Confirm in the CredPass app" (hide the QR) |
| `pending` / `started` | Reserved, not sent today | "Waiting for the CredPass app" |
| `failed` / `userCancel` | The user declined | "The action was cancelled" |
| `failed` / `expiredTransaction` | Not approved within 180 s | "Time ran out. Try again" |
| `failed` / `startFailed` | Not scanned within 30 s, a second phone scanned the code, wrong `personalNumber`, risk above `requirement.risk`, or RP in review and the user is not a member | "Try again" (start a new order if the user is still there) |
| `failed` / `certificateErr` | The user's CredPass is revoked or expired, or the document fails `requirement` | "Your CredPass cannot be used here" |
| `failed` / `cancelled` | You started a newer order for the same `requirement.personalNumber` | "The action was cancelled" |
| `complete` / (none) | Approved. `completionData` is present, **once** | log in |

An unknown hintCode means generic failure when the status is `failed` and "waiting" when it is `pending`. If collect returns `404 notFound` for an order you were polling, it was already collected, cancelled or ran out while nobody polled. Treat it as a timeout and offer "Try again".

### 4.5 `POST /rp/v1/cancel`

Request `{"orderRef":"<uuid>"}`. Answer `{}`. The order is deleted: collect then gets `notFound`, and the app can no longer complete it.

### 4.6 `completionData`

```json
{
  "user": {
    "personalNumber": "191212121212",
    "identifier": {"type": "personnummer", "country": "SWE", "value": "191212121212"},
    "name": "Tolvan Tolvansson", "givenName": "Tolvan", "surname": "Tolvansson",
    "birthDate": "1912-12-12", "nationalities": ["SE"],
    "subject": "BTvJSe_U9SJQ4LyB9eqUAdzpRNoZ-9PmpCpU95ML38g"
  },
  "document": {"type": "passport", "issuingState": "SWE", "number": "XA0000017", "expiryDate": "2031-05-04", "chipAuth": "ca"},
  "device": {"ipAddress": "192.0.2.10"},
  "risk": {"ipMatch": "sameIp", "level": "low"},
  "signature": "<base64 SD-JWT VC presentation>",
  "statusAttestation": "<JWT>"
}
```

| Field | Use |
|---|---|
| `user.subject` | **The account key.** The same for one person at your RP across phones and renewed documents, and different at every other RP. Signed (the status attestation's `sub`) |
| `user.identifier` | `{type, country, value}`. `type` is `personnummer`, `samordningsnummer` (Swedish numbers, `value` = `personalNumber`) or `document` (document number, which **changes on renewal**). `country` is the ICAO issuing state |
| `user.personalNumber` | BankID compatibility. 12 digits, or `""` for a holder without one (only with `allowDocumentIdentity`) |
| `user.name`/`givenName`/`surname`/`birthDate`/`nationalities` | From the chip. `name` = given + " " + surname. `birthDate` is `YYYY-MM-DD`. `nationalities` are ISO 3166-1 alpha-2 codes, `[]` for stateless or refugee documents |
| `document` | `type` (`passport`, `id_card`), `issuingState` (ICAO), `number` and `expiryDate` (empty for credentials issued before 2026-12-02), `chipAuth` (`aa`, `ca` or `none`) |
| `device.ipAddress`, `risk.ipMatch` (`sameIp`, `sameAsn`, `sameCountry`, `mismatch`, `unknown`), `risk.level` | **Not signed.** Signals from CredPass over TLS. `mismatch` can mean a relayed QR code |
| `signature`, `statusAttestation` | The evidence. Verify before you trust `user` or `document` (section 6). Archive for signatures |

### 4.7 Errors and limits

Errors are `{"errorCode":"…","details":"…"}`. `details` is fixed English for your logs. Do not show it to users.

| HTTP | errorCode | Cause | Do |
|---|---|---|---|
| 400 | `invalidParameters` | Bad body: missing `endUserIp`, unknown field, `orderRef` not a UUID, bad base64 or markdown | Fix the request |
| 400 | `alreadyInProgress` | `requirement.personalNumber` already has an order at your RP. Both are cancelled | Tell the user, start again |
| 401 | `unauthorized` | Certificate not registered (or revoked), or the RP may not start this order type | Check the certificate and organisation |
| 404 | `notFound` | No such order for your RP: never existed, cancelled, expired or already collected | Start a new order |
| 405 | `methodNotAllowed` | Not POST | Use POST |
| 415 | `unsupportedMediaType` | Content-Type not `application/json` | Send JSON |
| 429 | `tooManyRequests` | More than one collect per order per second. The order is unaffected | Wait 1 s, collect again |
| 500 | `internalError` | Unexpected | Start a new order |
| 503 | `maintenance` | Temporarily unavailable, nothing changed | Retry the same request |

Layers in front of the API answer on their own:
- **TLS**: no client certificate from that environment's CredPass RP CA means the handshake fails.
- **Gateway**: 50 requests per second, burst 100, shared by all RPs. Over that: `429 {"message":"Too Many Requests"}`.
- **Firewall (production)**: more than 5,000 requests from one IP in 5 minutes gets `403 {"message":"Forbidden"}`. That is about 30 concurrent orders per address at one collect every 2 s. Ask CredPass if you need more.

Treat every `429` as "wait and retry" and every `5xx` except `503` as "start a new order". Use a client timeout of about 10 s (the reference client uses 10 s).

### 4.8 Same-device flow (autostart)

```
https://app.credpass.eu/?autostarttoken=<autoStartToken>&redirect=<URL-encoded https URL of your page>
```
- It is a universal link (iOS) and App Link (Android). **Open it from a user tap**, not by script or redirect, so the phone hands it to the app.
- After the order ends, the app opens `redirect`. It must be `https`, and anything else is dropped. The redirect carries **no result**: keep collecting from the backend, and on return the page asks your backend for the state.
- Without the app installed, the link opens credpass.eu, which tells the user to use the phone with CredPass or go back to the QR code.
- On phones offer the link first, and on computers the QR code first. A same-device order cannot be relayed the way a QR code can.

---

## 5. Animated QR

```
t          = whole seconds since the auth/sign answer arrived (0, 1, 2, …)
qrAuthCode = lowercase hex(HMAC-SHA256(key = qrStartSecret as UTF-8 bytes, message = decimal ASCII of t))
qrData     = "credpass." + qrStartToken + "." + t + "." + qrAuthCode
```
This is BankID's algorithm with the prefix `credpass` instead of `bankid`. Compute it **on the backend**. The page polls about once a second and draws the string, or a PNG your backend made. CredPass accepts a `t` up to 5 s away from the real elapsed time. Stop showing the QR once collect says `userSign`. After 30 s unscanned, the order fails with `startFailed`: start a new one.

Test vector: `qrStartToken` = `67df3917-fa0d-44e5-b327-edcc928297f8`, `qrStartSecret` = `d28db9a7-4cde-429e-a983-359be676944c`

| t | qrData |
|---|---|
| 0 | `credpass.67df3917-fa0d-44e5-b327-edcc928297f8.0.dc69358e712458a66a7525beef148ae8526b1c71610eff2c16cdffb4cdac9bf8` |
| 1 | `credpass.67df3917-fa0d-44e5-b327-edcc928297f8.1.949d559bf23403952a94d103e67743126381eda00f0b3cbddbf7c96b1adcbce2` |
| 10 | `credpass.67df3917-fa0d-44e5-b327-edcc928297f8.10.2822ca616ce1e64a1c171df69154ebc5adef4011244c867d6ad88a02db178962` |

```sh
printf '%s' 10 | openssl dgst -sha256 -hmac d28db9a7-4cde-429e-a983-359be676944c   # …2822ca61…8962
```

**Go**
```go
func qrData(token, secret string, started, now time.Time) string {
	t := max(int64(now.Sub(started)/time.Second), 0)
	ts := strconv.FormatInt(t, 10)
	m := hmac.New(sha256.New, []byte(secret))
	m.Write([]byte(ts))
	return "credpass." + token + "." + ts + "." + hex.EncodeToString(m.Sum(nil))
}
```

**Node / TypeScript**
```ts
import { createHmac } from 'node:crypto'
export function qrData(token: string, secret: string, startedMs: number, nowMs = Date.now()): string {
  const t = Math.max(0, Math.floor((nowMs - startedMs) / 1000))
  const code = createHmac('sha256', secret).update(String(t)).digest('hex')
  return `credpass.${token}.${t}.${code}`
}
```

**Python**
```python
import hashlib, hmac, time
def qr_data(token: str, secret: str, started: float, now: float = None) -> str:
    t = max(0, int((time.time() if now is None else now) - started))
    code = hmac.new(secret.encode(), str(t).encode(), hashlib.sha256).hexdigest()
    return f"credpass.{token}.{t}.{code}"
```

Pass `started` = the time **your backend received** the auth or sign answer, from a monotonic or wall clock on the same machine. Do not use the browser's clock.

---

## 6. Verify `completionData` offline

Never trust `user` or `document` until this passes. Inputs you already have: your RP id, the `orderRef`, the type (`auth` or `sign`), and the exact `userVisibleData`/`userNonVisibleData` base64 you sent. Fetch the JWKS for the environment (section 2). Cache it for up to 10 minutes, and fetch it again when you meet an unknown `kid`.

**Go**: the package `rpverify` (`VerifyCompletion`, `ParseJWKS`, `Expect`, `IdentifierOf`, `DocumentOf`, and the error sentinels `ErrMalformed`, `ErrSignature`, `ErrDisclosure`, `ErrBinding`, `ErrTime`). It is not on a public module path yet. The developer must ask CredPass for it.
```go
keys, err := rpverify.ParseJWKS(jwksBytes)
c, err := rpverify.VerifyCompletion(keys, completionDataJSON, rpverify.Expect{
	RPID: rpID, OrderRef: orderRef, Type: "auth", // or "sign"
	VisibleHash: sha256.Sum256(userVisibleDataBytes), // decoded bytes; sha256 of nothing for auth without text
	HiddenHash:  nil,                                 // &sum when userNonVisibleData was sent
	Now: time.Now(), MaxAge: 5 * time.Minute,
})
// c.Status.Subject is user.subject; c.Identity has GivenName, FamilyName, Birthdate, PersonalNumber, DocumentNumber, Nationalities
```

**TypeScript**: a complete verifier with `node:crypto` only (`keysFrom(jwks)` and `verifyCompletion(keys, completionData, {rpId, orderRef, type, userVisibleData?, userNonVisibleData?})`) is in the integration guide, section 11.3 (https://credpass.eu/developers). It is checked against CredPass's test vectors. **Copy it verbatim** into `credpass.ts` rather than rewriting it.

**Other languages**: port these steps exactly. Use a maintained JOSE or ECDSA library. ES256 signatures are 64 raw bytes r‖s (IEEE P1363), not DER. `b64url` means base64url without padding, and `H(x)` means SHA-256.

0. **JWKS**: every key is EC P-256, and its `kid` must equal its RFC 7638 thumbprint, b64url(H(`{"crv":"P-256","kty":"EC","x":"…","y":"…"}`)). Reject the set otherwise.
1. **Split**: base64-decode `signature` (standard base64) to `<issuer-jwt>~<d1>~…~<dn>~<kb-jwt>`. The SD-JWT is everything up to and including the last `~`, and the KB-JWT is what follows.
2. **Credential (issuer JWT)**: the header has exactly the keys `alg`, `typ` and `kid`, with `alg`=`ES256` and `typ`=`dc+sd-jwt`. Verify it with the JWKS key `kid`. Then check `exp` > now, `vct` ends in `/vct/pid/2`, `_sd_alg` = `sha-256`, and `_sd` is an array. Do not pin `iss`; trust comes from the JWKS URL.
3. **Disclosures**: each is b64url(JSON `[salt, name, value]`). b64url(H(the disclosure's ASCII text)) must be in `_sd`, and each digest is used once (`_sd` may hold extra, undisclosed digests). `salt` must be a non-empty string. `name` must be one of `given_name`, `family_name`, `birthdate`, `nationalities`, `personal_administrative_number` or `document_number`, not repeated, and not also a plain claim. All four of `given_name`, `family_name`, `birthdate` and `nationalities` are required. `nationalities` holds at most 8 distinct `^[A-Z]{2}$` codes, and every other value is a string. `id_type` = `document` exactly when `personal_administrative_number` is absent or empty. If `id_type` = `document` or `doc_expiry` is set, `document_number` must be disclosed.
4. **Key binding (KB-JWT)**: the header is `alg`=`ES256`, `typ`=`kb+jwt` (a `kid`, if present, is ignored). Verify it with the credential's `cnf.jwk`. Check:
   - `sd_hash` = b64url(H(SD-JWT including the final `~`)), and `nonce` is present
   - `aud` = your RP id, `xid_order` = `orderRef`, `xid_type` = `auth` or `sign`
   - `xid_uvd_hash` = b64url(H(base64-decoded `userVisibleData` bytes)), the hash of zero bytes when you sent none
   - `xid_unvd_hash` = the same for `userNonVisibleData`, **present exactly when you sent it**
   - `now − 300 s ≤ iat ≤ now + 60 s`
5. **Status attestation** (`statusAttestation`, compact JWS): the header is exactly `alg`=`ES256`, `typ`=`status-attestation+jwt` and `kid`. Verify it with the JWKS. Check `xid_status` = `valid`, `credential_hash_alg` = `sha-256`, `credential_hash` = b64url(H(issuer JWT)), `kb_hash` = b64url(H(KB-JWT)), `iss` = the credential's `iss`, the `cnf.jwk` thumbprint = the credential's, and `aud`, `xid_order`, `xid_type`, `xid_uvd_hash` and `xid_unvd_hash` as in step 4. Also `exp` > now and `iat` ≤ now + 60 s.
6. **Fields equal the signed values**: `personalNumber` = `personal_administrative_number` or `""`. `givenName` = `given_name`, `surname` = `family_name`, `name` = `given_name + " " + family_name`, `birthDate` = `birthdate`, `nationalities` = `nationalities`. `identifier` is (`id_type` or `personnummer`, `doc_issuer_state`, PAN) when there is a PAN, else (`document`, `doc_issuer_state`, `document_number`). `document` = (`doc_type`, `doc_issuer_state`, `document_number` or `""`, `doc_expiry` or `""`, `chip_auth`). `subject` = the status attestation's `sub` (empty if it has none).

To re-check archived signature evidence later, run the same check with `now` set to the time you collected it. The `exp` and `iat` checks are relative to `now`.

Credentials issued in **test** before 2026-12-14 use format 1 (`vct` ending `/vct/pid/1`, `personal_number`, a single ICAO `nationality`). Production has only format 2. Ask those testers to set up CredPass again.

---

## 7. Minimal working servers

What both servers do: `POST /login/start` starts an order and keeps it server-side under a random session cookie. `GET /login/status` is polled by the page every second: it calls collect at most every 2 s and returns the state, the hint, the QR PNG and the same-device link. On `complete` it verifies and signs the user in. `POST /login/cancel` cancels the order. The in-memory `Map`/`dict` is **demo only**. Several instances need a shared store with `qrStartSecret` encrypted at rest and a TTL of about 5 minutes. Add CSRF protection and your real session handling.

Environment: `CREDPASS_API`, `CREDPASS_CERT`, `CREDPASS_KEY`, `CREDPASS_RP_ID`, `CREDPASS_JWKS`, `CREDPASS_APP` (`https://app.credpass.eu`), `PUBLIC_URL` (`https://login.example.com`).

### 7.0 React, Next.js and Express: install the finished components

**On these stacks, install this code instead of writing your own.** It is the official button, dialog, server and evidence check, MIT licensed, and shown at https://credpass.eu/developers/components/. It is copied into the repository, so you can edit it.

| Stack | Command |
|---|---|
| Next.js (App Router) | `npx shadcn@latest add https://credpass.eu/r/nextjs.json` |
| Express | `npx shadcn@latest add https://credpass.eu/r/express.json` |
| Another Node.js framework | `npx shadcn@latest add https://credpass.eu/r/server.json`, then three routes around `createCredPass` |
| React page, server elsewhere | `npx shadcn@latest add https://credpass.eu/r/login.json` |
| Only the button | `npx shadcn@latest add https://credpass.eu/r/button.json` |

The React components need Tailwind CSS 4 and a shadcn theme. Without `components.json`, run `npx shadcn@latest init` first, or fetch the JSON and write each entry of `files` to its `target`: that needs no shadcn.

1. **Environment:** `CREDPASS_CERT` and `CREDPASS_KEY` (a file path or the PEM itself), `CREDPASS_RP_ID`, `PUBLIC_URL` (the site's origin). For the test environment also `CREDPASS_API`, `CREDPASS_JWKS` and `CREDPASS_APP` (section 2).
2. **Sign-in:** edit `onComplete` in `app/api/credpass/[action]/route.ts` (Express: the option of `credpassRouter`). It gets the verified `user`: find or create the account by `user.subject` and start the app's own session. Until you do, the page says "signed in" but no session exists.
3. **Page:** `<CredPassLoginButton onComplete={() => window.location.assign('/account')} />` from `components/credpass/credpass-login`. `lang` is `en` or `sv`.
4. **Signing:** return the text from `signText(reference)` on the server, after checking that this user may sign it, and use `<CredPassLoginButton type="sign" reference="…" />`. Archive `evidence` in `onComplete`.
5. **User's IP:** check `clientIp` in the route against the proxy in front of the app (Express: `trust proxy`).
6. **Several instances or serverless:** pass a shared `store` with encrypted entries. The default is one process's memory.

It needs the Node.js runtime, not edge. Follow the name and logo rules on the components page. For Python, Go and others, use the servers below.

### 7.1 Node / TypeScript (Express)

`npm i express cookie-parser qrcode` (`@types/*` for TS). It reuses `call`, `keysFrom` and `verifyCompletion` from the guide's `credpass.ts`, plus `qrData` from section 5.

```ts
import express from 'express'                 // glue
import cookieParser from 'cookie-parser'      // glue
import QRCode from 'qrcode'
import { randomBytes } from 'node:crypto'
import { readFileSync } from 'node:fs'
import { call, keysFrom, verifyCompletion } from './credpass.ts' // guide section 11.3
import { qrData } from './qr.ts'                                  // section 5

const env = process.env
const api = { base: env.CREDPASS_API!, cert: readFileSync(env.CREDPASS_CERT!, 'utf8'), key: readFileSync(env.CREDPASS_KEY!, 'utf8') }
const referringDomain = new URL(env.PUBLIC_URL!).hostname

type Order = { orderRef: string; autoStartToken: string; qrStartToken: string; qrStartSecret: string
  started: number; lastCollect: number; state: string; hint?: string; type: 'auth' | 'sign'; uvd?: string }
const orders = new Map<string, Order>() // DEMO ONLY: session id -> order

let jwks: { at: number; keys: ReturnType<typeof keysFrom> } | undefined
async function keys() {                    // cache 10 min; refetch on an unknown kid in production
  if (!jwks || Date.now() - jwks.at > 600_000) jwks = { at: Date.now(), keys: keysFrom(await (await fetch(env.CREDPASS_JWKS!)).json()) }
  return jwks.keys
}

const app = express()                      // glue
app.set('trust proxy', 1)                  // glue: only behind a proxy you control, so req.ip is the browser's
app.use(express.json(), cookieParser())    // glue

app.post('/login/start', async (req, res) => {
  const type: 'auth' | 'sign' = req.body?.text ? 'sign' : 'auth'
  const uvd = req.body?.text ? Buffer.from(String(req.body.text), 'utf8').toString('base64') : undefined
  const o = await call<any>(api, type, { endUserIp: req.ip, web: { referringDomain },
    requirement: { allowDocumentIdentity: true }, ...(uvd && { userVisibleData: uvd }) })
  const sid = randomBytes(32).toString('base64url')
  orders.set(sid, { ...o, started: Date.now(), lastCollect: 0, state: 'pending', type, uvd })
  res.cookie('sid', sid, { httpOnly: true, secure: true, sameSite: 'lax' }).json({ ok: true })
})

app.get('/login/status', async (req, res) => {
  const o = orders.get(req.cookies.sid)
  if (!o) return res.status(404).end()
  if (o.state === 'pending' && Date.now() - o.lastCollect >= 2000) {
    o.lastCollect = Date.now()
    try {
      const r = await call<any>(api, 'collect', { orderRef: o.orderRef })
      o.state = r.status; o.hint = r.hintCode
      if (r.status === 'complete') {
        const v = verifyCompletion(await keys(), r.completionData,
          { rpId: env.CREDPASS_RP_ID!, orderRef: o.orderRef, type: o.type, userVisibleData: o.uvd })
        o.qrStartSecret = ''
        // YOUR APP: find or create the account by v.user.subject, start your session, archive evidence for signs.
        console.log('login ok', o.orderRef) // never log completionData
      }
    } catch (e: any) {
      if (e.errorCode === 'tooManyRequests') { /* retry next poll */ }
      else { o.state = 'failed'; o.hint = e.errorCode === 'notFound' ? 'startFailed' : 'error' }
    }
  }
  const showQr = o.state === 'pending' && (o.hint ?? 'outstandingTransaction') === 'outstandingTransaction'
  const back = encodeURIComponent(env.PUBLIC_URL + '/')
  res.set('Cache-Control', 'no-store').json({
    state: o.state, hintCode: o.hint,
    qr: showQr ? await QRCode.toDataURL(qrData(o.qrStartToken, o.qrStartSecret, o.started)) : undefined,
    autoStartUrl: o.state === 'pending' ? `${env.CREDPASS_APP}/?autostarttoken=${o.autoStartToken}&redirect=${back}` : undefined,
  })
})

app.post('/login/cancel', async (req, res) => {
  const o = orders.get(req.cookies.sid)
  if (o?.state === 'pending') { o.state = 'cancelled'; await call(api, 'cancel', { orderRef: o.orderRef }).catch(() => {}) }
  res.json({ ok: true })
})

app.listen(3000)                            // glue
```

Page (glue): on click, `POST /login/start`, then every 1000 ms `GET /login/status`. Render `<img src=qr>` when `qr` is set, and an "Open CredPass" `<a href=autoStartUrl>` button (put it first on phones). Show the hint text from 4.4. Stop polling when `state` is not `pending`. Offer "Try again" on `failed`.

### 7.2 Python (Flask)

`pip install flask segno cryptography`. CredPass publishes no Python verifier: write `credpass_verify.verify_completion` by porting section 6 (or the guide's TypeScript verifier) step by step with `cryptography` (ES256: convert the raw r‖s signature with `encode_dss_signature`). Test it against a real completion from your own test login before trusting it.

```python
import base64, json, os, secrets, ssl, time, urllib.request, urllib.error
from urllib.parse import quote, urlparse
import segno
from flask import Flask, jsonify, request, make_response   # glue
from qr import qr_data                                       # section 5
from credpass_verify import verify_completion                # section 6, ported

API, RP_ID, APP_URL, PUBLIC = os.environ["CREDPASS_API"], os.environ["CREDPASS_RP_ID"], os.environ["CREDPASS_APP"], os.environ["PUBLIC_URL"]
TLS = ssl.create_default_context()                           # public server cert: system roots
TLS.load_cert_chain(os.environ["CREDPASS_CERT"], os.environ["CREDPASS_KEY"])
ORDERS = {}                                                  # DEMO ONLY: session id -> order

class ApiError(Exception):
    def __init__(self, status, code): super().__init__(f"{status} {code}"); self.status, self.code = status, code

def call(op, body):
    req = urllib.request.Request(f"{API}/rp/v1/{op}", data=json.dumps(body).encode(),
                                 headers={"Content-Type": "application/json"}, method="POST")
    try:
        with urllib.request.urlopen(req, context=TLS, timeout=10) as r:
            return json.load(r)
    except urllib.error.HTTPError as e:
        try: code = json.load(e).get("errorCode", f"http{e.code}")
        except ValueError: code = f"http{e.code}"
        raise ApiError(e.code, code)

app = Flask(__name__)                                        # glue

def end_user_ip():
    return request.remote_addr  # behind a trusted proxy: use its header (e.g. via werkzeug ProxyFix)

@app.post("/login/start")
def start():
    text = (request.get_json(silent=True) or {}).get("text")
    kind = "sign" if text else "auth"
    body = {"endUserIp": end_user_ip(), "web": {"referringDomain": urlparse(PUBLIC).hostname},
            "requirement": {"allowDocumentIdentity": True}}
    uvd = base64.b64encode(text.encode("utf-8")).decode() if text else None
    if uvd: body["userVisibleData"] = uvd
    o = call(kind, body)
    sid = secrets.token_urlsafe(32)
    ORDERS[sid] = dict(o, started=time.time(), last=0.0, state="pending", hint=None, kind=kind, uvd=uvd)
    resp = make_response(jsonify(ok=True))
    resp.set_cookie("sid", sid, httponly=True, secure=True, samesite="Lax")
    return resp

@app.get("/login/status")
def status():
    o = ORDERS.get(request.cookies.get("sid", ""))
    if not o: return ("", 404)
    if o["state"] == "pending" and time.time() - o["last"] >= 2:
        o["last"] = time.time()
        try:
            r = call("collect", {"orderRef": o["orderRef"]})
            o["state"], o["hint"] = r["status"], r.get("hintCode")
            if r["status"] == "complete":
                v = verify_completion(r["completionData"], rp_id=RP_ID, order_ref=o["orderRef"],
                                      kind=o["kind"], user_visible_data=o["uvd"])  # raises on failure
                o["qrStartSecret"] = ""
                # YOUR APP: account by v["user"]["subject"]; start the session; archive evidence for signs.
        except ApiError as e:
            if e.code != "tooManyRequests":
                o["state"], o["hint"] = "failed", ("startFailed" if e.code == "notFound" else "error")
    out = {"state": o["state"], "hintCode": o["hint"]}
    if o["state"] == "pending":
        if (o["hint"] or "outstandingTransaction") == "outstandingTransaction":
            frame = qr_data(o["qrStartToken"], o["qrStartSecret"], o["started"])
            out["qr"] = segno.make(frame, error="m").png_data_uri(scale=6)
        out["autoStartUrl"] = f"{APP_URL}/?autostarttoken={o['autoStartToken']}&redirect={quote(PUBLIC + '/', safe='')}"
    resp = jsonify(out); resp.headers["Cache-Control"] = "no-store"
    return resp

@app.post("/login/cancel")
def cancel():
    o = ORDERS.get(request.cookies.get("sid", ""))
    if o and o["state"] == "pending":
        o["state"] = "cancelled"
        try: call("cancel", {"orderRef": o["orderRef"]})
        except ApiError: pass
    return jsonify(ok=True)
```

### 7.3 Go

The reference implementation is the CredPass demo RP: `rp-demo/rpapi` is a stdlib-only client (mTLS, `Auth`, `Sign`, `Collect`, `Cancel`, `Order.QRAt`, a `Secret` type that refuses to be logged or marshalled), and `rp-demo/web` is a full page with QR polling, same-device link, cancel and `rpverify`. It runs live at https://demo.credpass.eu. Its source is not published on a public module path yet: ask CredPass for it, or reimplement `rpapi` from section 4 (it is about 250 lines of stdlib Go).

```go
cert, roots, err := rpapi.LoadTLS("secrets/credpass-rp.pem", "secrets/credpass-rp-key.pem", "") // "" = system roots
c := rpapi.New("https://api.credpass.eu", cert, roots, nil)
o, err := c.Auth(ctx, rpapi.Start{EndUserIP: ip, Web: &rpapi.Web{ReferringDomain: "login.example.com"},
	Requirement: &rpapi.Requirement{AllowDocumentIdentity: true}})
frame := o.QRAt(time.Now())               // every second, to the page
r, err := c.Collect(ctx, o.OrderRef)      // every 2 s; rpapi.IsCode(err, "tooManyRequests") -> retry
if r.Status == rpapi.Complete { /* rpverify.VerifyCompletion(keys, r.CompletionData, …) */ }
```

---

## 8. Porting from BankID

| | BankID | CredPass |
|---|---|---|
| Base path | `/rp/v6.0/…` | `https://api.credpass.eu/rp/v1/…` (test: `api.test.credpass.eu`) |
| Endpoints | auth, sign, collect, cancel | same names, same request and response shapes |
| Client certificate | from your bank | from the CredPass portal or `issue_certificate`. ECDSA P-256/P-384 or RSA ≥ 2048, 397 days |
| QR prefix | `bankid.` | `credpass.`. The rest of the algorithm is identical |
| Same-device link | `https://app.bankid.com/?autostarttoken=…` | `https://app.credpass.eu/?autostarttoken=…&redirect=…` |
| `returnUrl` | the app returns there | accepted, **not used**. Put it in the link's `redirect` |
| Display name | from your bank agreement | the organisation name in the portal, max 60 characters, reviewed |
| `web.referringDomain` | shown | shown only if a **verified domain** covers it |
| `userVisibleDataFormat` | `simpleMarkdownV1` | identical |
| `requirement.pinCode`, `mrtd`, `cardReader`, `certificatePolicies` | supported | **not supported**. Remove them, or the request fails `invalidParameters` (unknown field) |
| New in `requirement` | none | `allowDocumentIdentity`, `issuingStates`, `documentTypes` (`personalNumber` and `risk` kept) |
| `completionData.user.personalNumber` | always set | set for Swedish holders. Others need `allowDocumentIdentity` and get `""` |
| Extra completion fields | none | `user.identifier`, `birthDate`, `nationalities`, `subject`, `document`, `risk` |
| `signature` | XML signature | base64 SD-JWT VC presentation |
| `ocspResponse` | OCSP | `statusAttestation` (JWT) |
| Verification | XML-DSig + OCSP | offline against the JWKS (section 6) |
| Account key | personal number | **`user.subject`** (per-RP, survives document renewal) |

Port checklist: change the base URL and certificate. Replace the `bankid.` prefix. Build the autostart link on `app.credpass.eu` with `redirect`. Drop the unsupported `requirement` fields. Replace XML/OCSP verification with section 6. Key accounts on `subject`, and for existing Swedish users migrate by matching `personalNumber` once at first login. Keep the hint-code UI as it is.

---

## 9. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| TLS handshake failure, `bad certificate`, connection reset | No client certificate sent, a certificate from the other environment, or cert and key mismatched | Send both cert and key. Check that `openssl x509 -noout -pubkey -in cert` equals `openssl pkey -pubout -in key`. Use the test cert on `api.test`, prod on `api` |
| Server certificate verify error | You replaced the system roots with `credpass-rp-ca.pem` | Use system roots for the server. The CA file is only the issuer of *your* certificate |
| `401 unauthorized` | Certificate revoked or not yet registered (allow a minute after issuing), or the RP may not start this type | `get_organisation`: is the fingerprint listed? Wait 60 s and retry. Reissue if needed |
| `400 invalidParameters` | Unknown field (BankID-only fields), missing `endUserIp`, `endUserIp` with a zone or port, `userVisibleData` not base64 or too long, invalid markdown, `orderRef` not a UUID | Read `details` in your logs and fix the request |
| `400 alreadyInProgress` | A second order for the same `requirement.personalNumber`. Both cancelled | Start one order per user. Tell the user to try again |
| `failed`/`startFailed` right after showing the QR | Not scanned within 30 s, or the page shows a stale QR | Start a new order automatically while the user stays |
| `failed`/`startFailed` for a colleague or customer | Organisation in review and the person is not a member, wrong `personalNumber`, or risk above `requirement.risk` | `get_organisation` → `review`. Invite testers, or wait for approval |
| `failed`/`expiredTransaction` | Scanned but not approved within 180 s | "Time ran out. Try again" |
| `failed`/`certificateErr` | The user's CredPass is revoked or expired, or the document fails `allowDocumentIdentity`/`issuingStates`/`documentTypes` | Loosen the `requirement` if that is intended, else tell the user |
| App says the QR code is invalid or not CredPass | Prefix `bankid.`, `t` counted from the page load or the browser clock, uppercase hex, HMAC key or message encoded wrongly | Compare with the test vector in section 5. Count `t` from when the backend got the answer, and serve the frame from the backend |
| QR works locally, fails in production | Several instances without a shared `started`/`qrStartSecret`, or the server clock is wrong | Share the order state across instances. Keep NTP on |
| `404 notFound` on collect | Already collected (the identity was returned once), cancelled, or it expired while nobody polled | Treat as a timeout. Never collect again after a final state |
| `429 tooManyRequests` | More than one collect per order per second | Collect every 2 s on the backend, decoupled from browser polls |
| `429 {"message":"Too Many Requests"}` / `403 {"message":"Forbidden"}` | Gateway throttle, or production firewall (5,000 requests per IP per 5 min) | Back off. Ask CredPass for more capacity |
| Verification fails `aud` / binding | Wrong RP id, a test RP id in prod, `userVisibleData` re-encoded differently, or `type` wrong | Use `rpId` from `get_organisation`. Hash the decoded bytes of the exact base64 you sent |
| Verification fails, unknown `kid` | Stale JWKS cache, or the JWKS from the other environment | Refetch the environment's JWKS |
| Verification fails, `vct …/pid/1` | Old test credential | The tester sets up CredPass again |
| Same-device link opens the website, not the app | App not installed, link opened by script, or wrong environment host | Open it from a tap. Use `app.test.credpass.eu` with the test build |
| No domain shown under your name in the app | No verified domain, or `referringDomain` not covered | `verify_domain`, and send `web.referringDomain` |
| `verify_domain` → `domainNotProved` | TXT not published yet, wrong name (zone appended twice, as in `_credpass.example.com.example.com`), value without the `credpass-verification=` prefix, or DNS not propagated | `dig +short TXT _credpass.<domain>` must print the exact value. Wait for the TTL, then retry (max 60 per hour) |
| `add_domain` → `invalidDomain` | An IP address, a private suffix (`github.io`), or not a domain | Use a domain under a public suffix that you control |
| Domain went unverified weeks later | TXT record removed. The weekly recheck drops it after about two weeks missing | Republish the record and verify again |
| `issue_certificate` → `invalidCsr` | Not PEM `CERTIFICATE REQUEST`, bad signature, or unsupported key (Ed25519, P-521, RSA < 2048) | Regenerate with the section 3.1 commands |
| `issue_certificate` → `limitReached` | 5 certificates already | `revoke_certificate` an unused one |
| `tooManyRequests` from a portal tool | Per-organisation limits: 10 certificates per day, 60 domain checks per hour, 20 invitations per day, 5 new organisations per person per day | Wait |
| `rename_organisation` broke logins for others | A rename starts a new review | Expected. Wait for approval |

---

## 10. Security checklist

- [ ] The private key is never in git (`.gitignore`, verified with `git status`), never in a container image, never in logs. It is stored as a secret with file mode 600.
- [ ] Every RP API call comes from the backend. The browser never sees the key, `qrStartSecret`, `completionData` or the `signature`.
- [ ] `qrStartSecret` is kept server-side only (encrypted at rest if shared) and deleted when the order ends.
- [ ] `endUserIp` is the real browser IP, from a proxy header only if the proxy is yours.
- [ ] Collect every 2 s from the backend, stop at the first `complete` or `failed`, and cancel abandoned orders.
- [ ] `completionData` is verified (section 6) **before** any field is used: the right environment's JWKS, your RP id, `orderRef`, type and the exact text sent.
- [ ] Accounts are keyed on `user.subject`, not on name, `personalNumber` or document number.
- [ ] `risk`, `device` and `orderRef` are treated as unsigned signals. Act on `risk.ipMatch = mismatch` and `risk.level` as your policy says, or set `requirement.risk`.
- [ ] For signatures, archive `signature`, `statusAttestation` and the exact `userVisibleData`/`userNonVisibleData` base64.
- [ ] Logs carry `orderRef`, status, hintCode and errorCode only. Never identity, `completionData`, `details` shown to users, or secrets.
- [ ] Same-device: open the link from a user tap, `redirect` is an https page of yours, and the result comes from collect, never from the redirect.
- [ ] Your login endpoints are protected against CSRF (JSON-only POSTs or tokens), and the session cookie is `HttpOnly; Secure; SameSite=Lax`.
- [ ] Domains are verified, `web.referringDomain` is sent, and the TXT record stays published.
- [ ] Production uses the production certificate, hosts and JWKS. Test settings never ship.
- [ ] Certificate expiry (397 days) is monitored. Renew a month ahead, then revoke the old certificate.
- [ ] Before you go live, check the review state with `get_organisation` → `approved`.
