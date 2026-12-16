# eSign API: A Developer's Guide to Integrating Electronic Signatures (REST, PAdES, ESIGN & EIDAS Compliant)

> Written by the QuickSigner team. A practical, example-driven guide to integrating the QuickSigner REST API — upload documents, request signatures by email or SMS, verify signers with OTP, track status, and download legally binding signed PDFs from your own application.

The **QuickSigner eSign API** is a public REST API that lets you embed legally binding electronic signing directly into your own applications — CRMs, onboarding flows, contract tools, or anything that needs documents signed. Signatures are **PAdES** (PDF Advanced Electronic Signatures), valid and verifiable over time under EU **eIDAS**, US **ESIGN**, and **UETA** law. The platform is **ISO/IEC 27001:2022 certified**, GDPR compliant, and pricing is usage-based: **$0.30 per sign request** on the Pro plan (one API credit per document in the request).

- **Base URL:** `https://app.quicksigner.com/api/v1`
- **Full interactive reference:** https://quicksigner.stoplight.io/
- **OpenAPI spec (JSON):** https://www.quicksigner.com/openapi.json — import it into Postman, Swagger Editor, or an SDK generator

---

## What Is an eSignature API?

An eSignature API is a programmatic interface for the whole signing workflow: your application sends a document, defines who signs it and where, and receives back a completed, tamper-evident PDF plus an audit trail — without the signer ever leaving your product and without you writing a line of cryptography.

Concretely, the API takes over four things you would otherwise have to build:

| You'd otherwise build | The API does it |
|---|---|
| Signer identity, secure per-signer links, reminders | One `recipients[]` array (email or phone); each signer gets a tokenised `signUrl`; optional SMS/WhatsApp OTP verification |
| Field placement, validation, signing UI | `fields[]` with `x`/`y`/`pageNum`, or text tags in the document; hosted or embedded signing view |
| Cryptographic sealing, certificate chain, timestamping | PAdES seal with an AATL certificate + trusted timestamp, applied server-side |
| Audit trail, evidence for disputes | A signing certificate per completed request |

The minimum viable integration is two HTTP calls:

```
POST /files      →  fileName
POST /requests   →  signUrl per recipient + a webhook when it's done
```

Everything else in this guide — multiple documents, templates, signing order, OTP verification, embedded signing, tag extraction — is optional on top of those two.

**Where an eSignature API fits:** CRM "send contract" buttons, SaaS onboarding and KYC flows, HR offer letters, vendor and NDA workflows, invoice approvals, and any product where a human has to agree to something before the next step can run.

---

## How It Works

The core integration is two calls:

1. **Upload a document** → `POST /files` returns a `fileName`.
2. **Create a sign request** → `POST /requests` references that `fileName`, defines recipients, and notifies them to sign (by email or SMS).

From there you can attach extra documents, track status, download the signed PDF and signing certificate, send reminders, use templates, and subscribe to webhooks for completion events.

---

## Table of Contents

- [What Is an eSignature API?](#what-is-an-esignature-api)
- [Authentication](#authentication)
- [Endpoint Overview](#endpoint-overview)
- [1. Upload a Document](#1-upload-a-document)
- [2. Create a Sign Request](#2-create-a-sign-request)
- [Multiple Documents in One Request](#multiple-documents-in-one-request)
- [SMS Recipients & OTP Verification](#sms-recipients--otp-verification)
- [Embedded Signing](#embedded-signing--keep-signers-in-your-app)
- [3. List & Retrieve Sign Requests](#3-list--retrieve-sign-requests)
- [4. Download the Signed Document & Certificate](#4-download-the-signed-document--certificate)
- [5. Reminders, Cancel & Programmatic Signing](#5-reminders-cancel--programmatic-signing)
- [6. Bulk Sign](#6-bulk-sign--one-signer-many-documents)
- [Templates](#templates)
- [Fields & Recipient Options](#fields--recipient-options)
- [Auto-Placing Fields with Text Tags](#auto-placing-fields-with-text-tags)
- [Webhooks](#webhooks)
- [Signing Order & Multiple Recipients](#signing-order--multiple-recipients)
- [AATL, PAdES & Long-Term Validity](#aatl-pades-and-long-term-validity)
- [Compliance & Security](#compliance--security)
- [Choosing an eSignature API](#choosing-an-esignature-api-what-matters-in-production)
- [FAQ](#faq)

---

## Authentication

Every request is authenticated with your account **API key**, sent as a Bearer token in the **`Authorization`** header.

```
Authorization: Bearer YOUR_API_KEY
```

**Getting a key:**

- **Free development account** — for testing. Sign up for a free API development account, then enable the API on your *My Account* page. You can create unlimited sign requests, but completed documents are **watermarked**.
- **Production** — sign up, upgrade to the **PRO plan**, then enable the API on your *My Account* page. The first 50 sign requests are free, once; after that each API credit costs $0.30.

Once enabled, your API key is shown on the **API page** in your account.

---

## Endpoint Overview

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/files` | Upload the main document (PDF/DOC/DOCX, ≤15 MB) |
| `POST` | `/extra-files` | Upload an extra document to sign in the same request |
| `POST` | `/requests` | Create a sign request |
| `GET` | `/requests` | List sign requests (cursor pagination) |
| `GET` | `/requests/{requestId}` | Retrieve one sign request with recipient status |
| `POST` | `/requests/{requestId}/cancel` | Cancel an in-progress request |
| `POST` | `/requests/{requestId}/sign` | Sign a request where your account is a recipient |
| `POST` | `/recipients/sign-on-behalf` | Sign on behalf of a consenting recipient |
| `POST` | `/bulk-signs` | Let one signer sign up to 200 documents with a single confirmation |
| `POST` | `/bulk-signs/{bulkSignId}/cancel` | Cancel a bulk sign the signer hasn't confirmed yet |
| `POST` | `/recipients/{recipientId}/remind` | Send a reminder (email or SMS) |
| `GET` | `/requests/{requestId}/temp_download_url` | Temporary URL for the document being signed |
| `GET` | `/requests/{requestId}/temp_document` | Download the current PDF directly |
| `GET` | `/requests/{requestId}/completed_download_url` | URL for the completed signed PDF |
| `GET` | `/requests/{requestId}/completed_document` | Download the completed or rejected PDF directly |
| `GET` | `/requests/{requestId}/download_certificate_url` | URL for the signing certificate |
| `GET` | `/templates` | List saved templates |

---

## 1. Upload a Document

Upload the PDF/DOC/DOCX you want signed. **Maximum file size: 15 MB.** The response returns a unique `fileName` you'll use in the next call.

```bash
curl --request POST \
  --url https://app.quicksigner.com/api/v1/files \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json' \
  --header 'Content-Type: multipart/form-data' \
  --form file=@contract.pdf
```

**Response `200`**

```json
{
  "fileName": "a1b2c3d4-...-contract.pdf"
}
```

> Note: the Create Sign Request step requires a **.pdf** file (`fileName` must reference a PDF).

---

## 2. Create a Sign Request

Reference the `fileName` from step 1, add one or more recipients, and QuickSigner notifies each recipient (by email or SMS) with a secure signing link to begin the signing process.

```bash
curl --request POST \
  --url https://app.quicksigner.com/api/v1/requests \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/json' \
  --data '{
    "fileName": "a1b2c3d4-...-contract.pdf",
    "recipients": [
      {
        "type": "EMAIL",
        "email": "jane@example.com",
        "name": "Jane Doe",
        "metaData": { "crmContactId": "C-1042" },
        "fields": [
          {
            "type": "SIGNATURE",
            "pageNum": 1,
            "x": 100, "y": 600, "width": 180, "height": 60,
            "required": true
          }
        ],
        "options": ["one_click_sign"]
      }
    ],
    "signInOrder": false,
    "senderName": "Acme Corp",
    "emailSubject": "Please sign your contract",
    "tags": ["sales", "q4"]
  }'
```

**Request fields**

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `fileName` | string | yes | From the upload step; must be a `.pdf` (min 4 chars) |
| `extraFileIds` | string[] | no | Extra documents from `POST /extra-files`, signed in the same request without merging — see [Multiple Documents](#multiple-documents-in-one-request). Not allowed with `templateId` |
| `recipients` | array | yes | One or more recipient objects (see below) |
| `signInOrder` | boolean | no | Enforce sequential signing |
| `extractTags` | boolean | no | Auto-generate fields from text tags in the document (default `false`) — see [Text Tags](#auto-placing-fields-with-text-tags) |
| `senderName` | string | no | Shown to signer under "Sent by:" and in the notification email |
| `emailSubject` | string | no | Custom email subject (≤255 chars) |
| `emailMessage` | string | no | Inserted into the default email body; does not replace it (≤10000 chars) |
| `hideInfoPanel` | boolean | no | Simplifies the desktop signing page (see [Embedded Signing](#embedded-signing--keep-signers-in-your-app)) |
| `tags` | string[] | no | Labels to categorise the request; filterable later in the UI |
| `templateId` | string | no | Use a saved template instead of uploading a file |
| `include` | string[] | no | `phone_urls` — also return shorter, SMS-friendly signing URLs for all recipients |
| `exclude` | string[] | no | `sign_urls` — omit sign URLs from the response (for sensitive documents where you don't want to store or process them) |
| `phoneUrlExpirationDays` | integer | no | Validity of short signing URLs, 1–30 days (default 14) |

**Recipient object**

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `type` | string | yes | `EMAIL` (notified by email) or `PHONE` (notified by SMS) |
| `email` | string | for `EMAIL` | Recipient email |
| `phone` | string | for `PHONE` | Recipient phone number |
| `name` | string | yes | Recipient display name |
| `metaData` | object | no | Any key-value data about the recipient (e.g. your internal ids) |
| `fields` | array | no | Fields to place — see [Fields](#fields--recipient-options) |
| `options` | string[] | no | `one_click_sign`, `disable_notifs`, `is_copy_only`, `english_language`, `otp_verification` |
| `otpMobileNumber` | string | no | With `otp_verification`: number to verify, international format (e.g. `+40…`). If empty, the signer is asked for it |
| `otpChannel` | string | no | With `otp_verification`: `SMS` or `WHATSAPP`. If set, the signer can't change it; if empty, the signer chooses (SMS default) |
| `signedRedirectUrl` | string | no | Redirect after signing (signature applied async — see [Webhooks](#webhooks)) |
| `declinedRedirectUrl` | string | no | Redirect after the recipient declines the request |

**Response `200`** (abbreviated)

```json
{
  "id": "req_...",
  "createdAt": "2026-01-01T12:00:00Z",
  "fileName": "a1b2c3d4-...-contract.pdf",
  "status": "IN_PROGRESS",
  "recipients": [
    {
      "id": "rcp_...",
      "type": "EMAIL",
      "email": "jane@example.com",
      "name": "Jane Doe",
      "disableNotifs": false,
      "oneClickSign": true,
      "metaData": { "crmContactId": "C-1042" },
      "fields": [ { "id": "fld_...", "type": "SIGNATURE", "pageNum": 1, "x": 100, "y": 600, "width": 180, "height": 60, "required": true } ],
      "signUrl": "https://app.quicksigner.com/sign/...",
      "phoneUrl": "..."
    }
  ]
}
```

The `signUrl` is the unique link each recipient uses to sign. `phoneUrl` is returned when you pass `"include": ["phone_urls"]`.

---

## Multiple Documents in One Request

You can send several separate documents for signing in a single request — they are **not merged**; each stays its own PDF.

**1. Upload each extra document** (PDF/DOC/DOCX, ≤15 MB):

```bash
curl --request POST \
  --url https://app.quicksigner.com/api/v1/extra-files \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Content-Type: multipart/form-data' \
  --form file=@annex-a.pdf
# → { "extraFileId": "xf_...", "fileName": "...-annex-a.pdf" }
```

**2. Reference them in `extraFileIds`** and target fields with `documentIndex` — `0` is the main document (`fileName`), `1..N` are the extra documents in the order listed. `pageNum` is relative to that document.

```json
{
  "fileName": "a1b2c3d4-...-contract.pdf",
  "extraFileIds": ["xf_annexA", "xf_annexB"],
  "recipients": [
    {
      "type": "EMAIL", "email": "jane@example.com", "name": "Jane Doe",
      "fields": [
        { "type": "SIGNATURE", "documentIndex": 0, "pageNum": 3, "x": 100, "y": 600, "width": 180, "height": 60, "required": true },
        { "type": "SIGNATURE", "documentIndex": 1, "pageNum": 1, "x": 100, "y": 650, "width": 180, "height": 60, "required": true },
        { "type": "SIGNATURE", "documentIndex": 2, "pageNum": 2, "x": 100, "y": 650, "width": 180, "height": 60, "required": true }
      ]
    }
  ]
}
```

**Good to know:**

- **Each document consumes one API credit** — the main one and every extra one. The same applies to templates with several documents.
- The maximum number of documents per request depends on your plan.
- `extraFileIds` cannot be combined with `templateId`.
- To download a specific extra document, pass `?extraFileId=...` to the download endpoints (see [section 4](#4-download-the-signed-document--certificate)).

---

## SMS Recipients & OTP Verification

**SMS recipients.** Set `type: "PHONE"` and `phone` instead of `email`. The recipient receives the signing link by SMS, and reminders go out by SMS too. Add `"include": ["phone_urls"]` to get short, SMS-friendly URLs, and `phoneUrlExpirationDays` to control how long they stay valid (1–30 days, default 14).

```json
{
  "type": "PHONE",
  "phone": "+40712345678",
  "name": "Ion Popescu",
  "fields": [ { "type": "SIGNATURE", "pageNum": 1, "x": 100, "y": 600, "width": 180, "height": 60 } ]
}
```

**OTP verification (advanced signing).** Add `otp_verification` to the recipient's `options`. Before signing, the recipient must verify their identity with a one-time password sent to their mobile phone.

```json
{
  "type": "EMAIL",
  "email": "jane@example.com",
  "name": "Jane Doe",
  "options": ["otp_verification"],
  "otpMobileNumber": "+40712345678",
  "otpChannel": "WHATSAPP"
}
```

- `otpMobileNumber` — international format. Leave it empty to let the signer enter their own number.
- `otpChannel` — `SMS` or `WHATSAPP`. Set it to lock the channel; leave it empty to let the signer choose (SMS by default).

---

## Embedded Signing — Keep Signers in Your App

The `signUrl` returned for each recipient can be loaded in an iframe inside your own interface, so signers never see a redirect, a new tab, or a branded interstitial. The output PDF is identical — same PAdES seal, same AATL certificate.

These parameters do the work:

| Parameter | Where | Effect |
|---|---|---|
| `hideInfoPanel` | request | Simplifies the desktop signing page: hides the "Sent by" line, the instructions banner (signing progress and Start/Next navigation) and the fields panel shown when no fields are pre-positioned. Sender and signer details stay available in the Details menu. No effect on mobile |
| `recipients[].signedRedirectUrl` | recipient | Where the signer lands after signing (your own thank-you view) |
| `recipients[].declinedRedirectUrl` | recipient | Where the signer lands after declining |
| `disable_notifs` | `recipients[].options` | No email or SMS for a signer who is already looking at your screen; you deliver the `signUrl` yourself |
| `english_language` | `recipients[].options` | Forces the signing page and notifications to English |

```bash
curl --request POST \
  --url https://app.quicksigner.com/api/v1/requests \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Content-Type: application/json' \
  --data '{
    "fileName": "a1b2c3d4-...-contract.pdf",
    "hideInfoPanel": true,
    "recipients": [
      {
        "type": "EMAIL",
        "email": "jane@example.com",
        "name": "Jane Doe",
        "options": ["disable_notifs", "one_click_sign"],
        "signedRedirectUrl": "https://yourapp.com/contracts/42/signed",
        "declinedRedirectUrl": "https://yourapp.com/contracts/42/declined",
        "fields": [
          { "type": "SIGNATURE", "pageNum": 1,
            "x": 100, "y": 600, "width": 180, "height": 60, "required": true }
        ]
      }
    ]
  }'
```

Then embed the returned `signUrl`:

```html
<iframe
  src="https://app.quicksigner.com/sign/..."
  width="100%"
  height="900"
  style="border:0"
  allow="camera; clipboard-write">
</iframe>
```

> **Important:** `signedRedirectUrl` can fire *before* the signature is written into the PDF — sealing is asynchronous. Use it for the UI transition only. Treat the `REQUEST_COMPLETED` webhook as the single source of truth before you download, display, or archive the signed file.

---

## 3. List & Retrieve Sign Requests

**List** (paginated via `cursor` + `limit`, default 10; `cursor` is the sign request id to start from):

```bash
curl --request GET \
  --url 'https://app.quicksigner.com/api/v1/requests?limit=10' \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json'
```

```json
[
  { "id": "req_...", "createdAt": "...", "docName": "contract.pdf",
    "status": "IN_PROGRESS", "completedAt": null }
]
```

Request status values: `IN_PROGRESS`, `COMPLETED`, `CANCELED`, `REJECTED`.

**Retrieve one** (full detail):

```bash
curl --request GET \
  --url https://app.quicksigner.com/api/v1/requests/{requestId} \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json'
```

```json
{
  "id": "d6c34155-...",
  "docName": "contract.pdf",
  "status": "IN_PROGRESS",
  "senderName": "Acme Corp",
  "signInOrder": false,
  "source": "API_DEV",
  "tags": [ { "tag": { "name": "sales" } } ],
  "recipients": [
    {
      "id": "3e86366f-...",
      "order": 1,
      "sigStatus": "PENDING",
      "signedAt": null,
      "name": "Jane Doe",
      "type": "EMAIL",
      "email": "jane@example.com",
      "fields": [ { "id": "...", "type": "SIGNATURE", "pageNum": 1, "fixed": true, "required": true, "signature": null } ]
    }
  ],
  "copyOnlyRecipients": [ { "email": "legal@example.com" } ]
}
```

Per-recipient `sigStatus` values: `PENDING`, `RECEIVED`, `APPLIED`, `REJECTED`. Copy-only recipients are listed separately in `copyOnlyRecipients`.

---

## 4. Download the Signed Document & Certificate

You can get the PDF either as a **short-lived URL** or as **raw bytes** directly from the API. For requests with extra documents, add `?extraFileId=...` to any document endpoint below; omit it to get the main document.

### Option A — temporary URLs

**Document being signed** (URL valid ~15 min, available at any time):

```bash
curl --request GET \
  --url https://app.quicksigner.com/api/v1/requests/{requestId}/temp_download_url \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json'
# → { "requestId": "...", "docUrl": "https://..." }
```

**Completed signed PDF** (URL valid ~2 hours; returns `403` if the request isn't completed yet):

```bash
curl --request GET \
  --url https://app.quicksigner.com/api/v1/requests/{requestId}/completed_download_url \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json'
# → { "requestId": "...", "docUrl": "https://..." }
```

### Option B — direct download

Both endpoints return `application/pdf` with `Content-Disposition`, `Content-Length` and `Cache-Control: private, no-store`. The API key must belong to the request sender. Byte-range requests are not supported.

**Current document:**

```bash
curl --request GET \
  --url https://app.quicksigner.com/api/v1/requests/{requestId}/temp_document \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --output current.pdf
```

**Completed or rejected document** (`403` if not yet completed, `404` if not found):

```bash
curl --request GET \
  --url 'https://app.quicksigner.com/api/v1/requests/{requestId}/completed_document?extraFileId=xf_annexA' \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --output annex-a-signed.pdf
```

### Signing certificate

URL valid ~15 min; `403` until completed:

```bash
curl --request GET \
  --url https://app.quicksigner.com/api/v1/requests/{requestId}/download_certificate_url \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json'
# → { "requestId": "...", "certificateUrl": "https://..." }
```

---

## 5. Reminders, Cancel & Programmatic Signing

**Remind a recipient** who hasn't signed (email or SMS depending on their type):

```bash
curl --request POST \
  --url https://app.quicksigner.com/api/v1/recipients/{recipientId}/remind \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json' --header 'Content-Type: application/json'
# → { "success": true, "message": "Reminder sent" }
```

Possible `412 Precondition Failed` messages:

| Message | Meaning |
|---|---|
| `Can not remind the sender!` | The recipient is the sender |
| `Turn status not met!` | With signing order, it's not this recipient's turn yet |
| `Too early to send a reminder!` | The request or last reminder is too recent |
| `Recipient has already signed!` | Nothing to remind |

Other errors: `403` (not your request), `404` (recipient not found).

**Cancel** an in-progress request (only the sender, only while `IN_PROGRESS`; once canceled, nobody can sign it):

```bash
curl --request POST \
  --url https://app.quicksigner.com/api/v1/requests/{requestId}/cancel \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json' --header 'Content-Type: application/json'
# → { "success": true, "message": "Request canceled" }
```

Errors: `400` (request not in progress), `403` (not your request).

**Sign a request** programmatically — only when your API key's account email is itself a recipient, has a default signature configured, and has signature fields assigned. Returns `204` meaning the signing was queued, not yet applied (watch webhooks):

```bash
curl --request POST \
  --url https://app.quicksigner.com/api/v1/requests/{requestId}/sign \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Content-Type: application/json'
```

**Sign on behalf of a recipient** — for specific, consent-tracked cases only (e.g. bulk signing with explicit, recorded recipient consent). Requires the recipient's sign-URL `token` (extracted from their `signUrl` in the Create Request response) and a `signatureText`, which is rendered in a signature font and applied to all of that recipient's signature fields. You must own the request. If the signer can confirm for themselves, use [Bulk Sign](#6-bulk-sign--one-signer-many-documents) instead.

```bash
curl --request POST \
  --url https://app.quicksigner.com/api/v1/recipients/sign-on-behalf \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json' --header 'Content-Type: application/json' \
  --data '{ "token": "eyJhbGciOi...", "signatureText": "John Doe" }'
```

```json
{
  "success": true,
  "message": "Sign-on-behalf request accepted and queued for processing. Monitor your webhook endpoint for the completion event.",
  "signaturesCount": 2,
  "requestId": "d6c34155-...",
  "recipientId": "8a9b2c3d-...",
  "emailOrPhone": "recipient@example.com"
}
```

Errors: `400` (invalid token or no signature fields), `403` (not your request).

---

## 6. Bulk Sign — One Signer, Many Documents

When the same person has to sign many documents (a director countersigning a batch of contracts, for example), `POST /bulk-signs` lets them review and sign all of them with **one confirmation** instead of opening each link.

**How it works:**

1. Create the sign requests as usual with `POST /requests`, and keep the signer's recipient `id` from each response.
2. Call `POST /bulk-signs` with the signer's email and those recipient ids.
3. QuickSigner emails the signer a confirmation link. The API never returns this link.
4. The signer reviews the document list, types the name to use as their signature, and confirms once.
5. The signature is applied to each document asynchronously. Every document stays a separate PDF.

```bash
curl --request POST \
  --url https://app.quicksigner.com/api/v1/bulk-signs \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/json' \
  --data '{
    "email": "director@example.com",
    "recipientIds": [
      "8a9b2c3d-4e5f-6789-0abc-def123456789",
      "3e86366f-..."
    ],
    "otpMobileNumber": "+40712345678",
    "otpChannel": "SMS"
  }'
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `email` | string | yes | The signer's email. The confirmation link is sent here |
| `recipientIds` | string[] | yes | 1–200 recipient ids, one per sign request |
| `otpMobileNumber` | string | no | International format. The signer must also enter a one-time code sent to this number, which is then printed on the signing certificate |
| `otpChannel` | string | no | `SMS`. Only allowed together with `otpMobileNumber` |

> **OTP is not inherited.** Without `otpMobileNumber`, the bulk confirmation asks for no one-time code, even for recipients that have OTP enabled on their own request.

**Response `201`**

```json
{
  "success": true,
  "message": "Bulk sign created. A confirmation link was emailed to the signer. ...",
  "bulkSignId": "...",
  "expiresAt": "2026-11-17T10:00:00.000Z",
  "accepted": [
    { "recipientId": "8a9b2c3d-...", "requestId": "d6c34155-..." }
  ],
  "rejected": [
    { "recipientId": "3e86366f-...", "code": "ALREADY_SIGNED", "message": "Recipient has already signed or declined." }
  ]
}
```

Recipients that can't be bulk signed are skipped and listed in `rejected`; the others still go ahead. Always check `rejected`, even on a `201`.

| `code` | Requirement that wasn't met |
|---|---|
| `NOT_FOUND` | The recipient must belong to one of your sign requests |
| `EMAIL_MISMATCH` | It must be an `EMAIL` recipient with the same address as `email` |
| `REQUEST_NOT_IN_PROGRESS` | The sign request must be `IN_PROGRESS` |
| `ALREADY_SIGNED` | The recipient must not have signed or declined already |
| `NOT_NEXT` | With signing order, it must be the recipient's turn |
| `NO_SIGNATURE_FIELD` | The recipient must have at least one signature field |
| `OTP_PHONE_MISMATCH` | If the recipient has an OTP phone set, it must match `otpMobileNumber` |

**Good to know:**

- The confirmation link is valid for **24 hours** and works once.
- Only signature fields are filled. Any other fields assigned to the recipient are left empty.
- Track completion with the `RECIPIENT_SIGNED` and `REQUEST_COMPLETED` webhooks. `RECIPIENT_SIGNED` events from a bulk sign include the `bulkSignId`.
- A recipient that stops being signable before the confirmation (for example, they signed through their own link) is skipped.
- Rate limits: 5 calls per minute, and 5 bulk signs per hour for the same signer email.

Errors: `400` (invalid payload, e.g. `otpChannel` without `otpMobileNumber`), `401` (unauthorized), `422` (no recipient can be bulk signed; reasons in `data.rejected`, nothing is created and no email is sent), `429` (rate limit reached).

**Cancel a bulk sign** the signer hasn't confirmed yet. The emailed link stops working; the sign requests are unchanged and can still be signed through their own links:

```bash
curl --request POST \
  --url https://app.quicksigner.com/api/v1/bulk-signs/{bulkSignId}/cancel \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json'
# → { "success": true, "message": "Bulk sign canceled", "bulkSignId": "..." }
```

Errors: `400` (already confirmed or canceled), `401` (unauthorized), `404` (no bulk sign with this id on your account).

---

## Templates

List saved templates (reusable recipient/field layouts). Reference a returned `id` as `templateId` in Create Sign Request to skip uploading a file — fields from the template, the request, and any extracted tags are merged. Each document of the template consumes one API credit.

```bash
curl --request GET \
  --url https://app.quicksigner.com/api/v1/templates \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Accept: application/json'
```

```json
[
  {
    "id": "2f590dd8-...",
    "docName": "Options.pdf",
    "createdAt": "2023-11-06T20:07:30.485Z",
    "signInOrder": false,
    "recipients": [ { "id": "809c5522-...", "name": "Client", "order": 1, "fields": [] } ]
  }
]
```

---

## Fields & Recipient Options

**Field types:** `SIGNATURE`, `STAMP`, `TEXT`, `CHECKBOX`, `FILE`, `DATE`, `TEXTAREA`.

| Property | Required | Notes |
|---|---|---|
| `type` | yes | One of the field types above |
| `x`, `y`, `width`, `height` | yes | Position and size on the page |
| `pageNum` | yes | Page number, relative to the document in `documentIndex` |
| `documentIndex` | no | `0` = main document (default), `1..N` = extra documents in `extraFileIds` order |
| `description` | no | Hint shown for the field |
| `required` | no | Field must be completed |
| `customId` | no | Your internal id for the field |
| `fixed` | no | Locks the position so the signer can't move it |
| `groupId` | no | Checkboxes only: with `required`, at least one checkbox in the group must be checked |
| `radioMode` | no | Checkbox groups only: radio behaviour (only one option selectable) |

**Recipient options:**

- `one_click_sign` — the recipient just clicks or taps the pre-positioned signature field, auto-filled with their name.
- `disable_notifs` — no email or SMS is sent; use the returned signing URL to reach the signer yourself.
- `is_copy_only` — the recipient receives a copy of the completed document, without signing. `EMAIL` recipients only.
- `english_language` — forces the signing page and notifications to English.
- `otp_verification` — advanced signing: identity check by one-time password via SMS or WhatsApp (see [OTP Verification](#sms-recipients--otp-verification)).

---

## Auto-Placing Fields with Text Tags

Set `extractTags: true` and write tags directly into the document text. Style them in white font so they stay invisible to signers. The number is the signer's position in `recipients[]`.

| Tag | Creates |
|---|---|
| `{{s:1}}` | Signature field for signer 1 (`{{s:2}}` for signer 2, and so on) |
| `{{t:1____}}` | Text input field for signer 1 |
| `{{c:1}}` | Checkbox for signer 1 |
| `{{c:1:1}}` | Checkbox in group 1 for signer 1 (second number = group id) |

**Flags** (append after the tag, combinable):

| Flag | Effect | Example |
|---|---|---|
| `r` | Required | `{{s:1}}r` |
| `f` | Fixed position (cannot be moved) | `{{s:1}}f` |
| `o` | Radio-style checkbox group (one option at a time) | `{{c:1:1}}o` |

Combinations: `{{s:1}}rf` is a required, fixed signature; `{{c:1:1}}ro` is a required radio group. In a **required** checkbox group, at least one option must be selected for the group to count as completed.

---

## Webhooks

Rather than polling, configure webhook events in the app dashboard → **API** page. The key events for completion handling are **`RECIPIENT_SIGNED`** and **`REQUEST_COMPLETED`**. Because signatures are applied **asynchronously** (including `/sign`, `/sign-on-behalf` and `/bulk-signs`), always wait for these events before downloading or displaying a signed document — a `signedRedirectUrl` may fire before the signature is on the PDF.

---

## Signing Order & Multiple Recipients

Add multiple objects to `recipients[]` — you can mix `EMAIL` and `PHONE` recipients. Set `signInOrder: true` to enforce sequential signing (each recipient signs in the order listed); leave it `false` for parallel signing. Reminders respect the order: you can't remind a recipient whose turn hasn't come yet.

```json
{
  "fileName": "...pdf",
  "signInOrder": true,
  "recipients": [
    { "type": "EMAIL", "email": "a@example.com", "name": "A", "fields": [ /* ... */ ] },
    { "type": "PHONE", "phone": "+40712345678", "name": "B", "fields": [ /* ... */ ] },
    { "type": "EMAIL", "email": "legal@example.com", "name": "Legal", "options": ["is_copy_only"] }
  ]
}
```

---

## AATL, PAdES and Long-Term Validity

Three layers stack to make a signature hold up years later:

- **PAdES** (PDF Advanced Electronic Signatures) — the signature is embedded *inside* the PDF rather than attached alongside it, and any byte changed after signing is detectable.
- **AATL** (Adobe Approved Trust List) — the sealing certificate is on the list Adobe ships trust for, so Acrobat and Reader show "Signature is valid" with no warnings and no extra software on the verifier's machine.
- **Trusted timestamp** — a timestamp from a trusted time authority gives long-term validity (LTV), so the signature stays verifiable after the signing certificate itself expires.

A practical way to test this: complete a sign request, download the PDF via `completed_document` (or `completed_download_url`), and open it in Adobe Acrobat Reader. The signature panel should show a valid signature with no trust warnings. If you are evaluating providers, run exactly this test on each one — it is the fastest way to tell a real certificate-based seal from a pasted signature image.

---

## Compliance & Security

- **ISO/IEC 27001:2022** certified; encrypted storage; PKI with cloud certificates.
- **eIDAS** (EU), **ESIGN Act** and **UETA** (US) compliant — signatures carry the same legal weight as handwritten ones for contracts, NDAs, HR and vendor agreements, and invoices.
- **OTP identity verification** by SMS or WhatsApp for advanced signing.
- **GDPR** compliant. Documents are legally recognized across the US, UK, and EU.
- `exclude: ["sign_urls"]` lets you keep signing URLs off your servers entirely for sensitive documents.
- A signing **certificate** is available per completed request for audit evidence.

---

## Choosing an eSignature API: What Matters in Production

Most eSignature APIs look interchangeable on the pricing page. The differences surface later — during an audit, during a volume spike, or during a migration. Worth checking before you commit:

1. **Cryptographic standard.** PAdES with LTV timestamping means your PDFs still validate in five years. A rendered signature image with a separate audit log does not.
2. **Security and compliance posture.** ISO/IEC 27001 certification, encryption at rest, and where the signing keys actually live.
3. **Legal framework coverage.** eIDAS (EU/UK), ESIGN and UETA (US), GDPR for the data. Check the jurisdictions your signers are actually in.
4. **Signer identity.** Email-only links, or SMS delivery and OTP verification when the stakes are higher.
5. **Pricing model.** Usage-based ($ per sign request or envelope) versus per-seat ($/user). Model both against your real volume curve — the crossover point is usually further out than vendors imply.
6. **Integration surface.** Templates, multi-document requests, bulk send, webhooks, embedded signing, field tagging, attachments.
7. **Export and lock-in.** Can you pull every completed document *and* its audit trail out, in bulk, without a support ticket?
8. **Court-readiness.** Per-request signing certificate, IP and timestamp metadata, and a signer experience that demonstrates intent.

QuickSigner's positions on these: PAdES + AATL + trusted timestamp, ISO/IEC 27001:2022 certified, eIDAS/ESIGN/UETA/GDPR, email and SMS recipients with optional SMS/WhatsApp OTP, usage-based pricing at $0.30 per API credit (one per document) on top of a Pro plan, direct PDF download endpoints, and a downloadable signing certificate per completed request.

---

## FAQ

**Do signers need an account or a digital certificate?**
No. Recipients sign via a secure link using only an email address or a mobile phone number and internet access.

**Can I send signing requests by SMS?**
Yes. Use `type: "PHONE"` with a `phone` number. Add `"include": ["phone_urls"]` for short, SMS-friendly links.

**Can I verify the signer's identity?**
Yes. Add the `otp_verification` option; the signer confirms a one-time password sent by SMS or WhatsApp before signing.

**What file types can I upload?**
PDF, DOC, and DOCX, up to 15 MB each. The sign request's main `fileName` must reference a PDF.

**Can one request contain several documents?**
Yes. Upload extras with `POST /extra-files` and pass their ids in `extraFileIds`. The documents stay separate, and each one consumes one API credit. The maximum per request depends on your plan.

**Can one person sign many documents at once?**
Yes. `POST /bulk-signs` sends the signer one confirmation link for up to 200 documents. See [Bulk Sign](#6-bulk-sign--one-signer-many-documents).

**How do I authenticate?**
A single API key in the `Authorization` header as `Bearer YOUR_API_KEY` — no OAuth flow, no token refresh. Enable the API on your *My Account* page; the key then appears on the **API** page.

**How do I know when a document is fully signed?**
Subscribe to the `REQUEST_COMPLETED` webhook (and `RECIPIENT_SIGNED` for per-signer events). Signatures apply asynchronously, so webhooks are more reliable than redirect timing.

**Does the API support webhooks?**
Yes. Register an endpoint in the dashboard → **API** page and QuickSigner POSTs events as documents are signed and completed. `REQUEST_COMPLETED` is the one to build completion logic on.

**Can I download the PDF directly instead of via a URL?**
Yes. `GET /requests/{requestId}/completed_document` returns the signed (or rejected) PDF bytes; `temp_document` returns the current version.

**Can I keep signers inside my own app?**
Yes — load the returned `signUrl` in an iframe and set `hideInfoPanel: true`. See [Embedded Signing](#embedded-signing--keep-signers-in-your-app).

**Will the signed PDF validate in Adobe Acrobat?**
Yes. The seal uses an AATL-listed certificate, so Acrobat and Reader show a valid signature without extra configuration.

**Can I test before paying?**
Yes. Sign up for a free **API development account** to build and test integrations — you can create unlimited sign requests, though completed documents are watermarked. Upgrade to the **PRO plan** for production (unwatermarked) use.

**What does it cost in production?**
A Pro plan ($15 per user per month) plus $0.30 per API credit. A sign request uses one credit per document, however many people sign it. The first 50 sign requests are free, once.

**Are there volume discounts?**
Yes. Above 500 sign requests a month, contact us with your expected monthly volume for a lower price per request.

**Is there a commission for developers?**
Yes. Developers and agencies who build QuickSigner into products for their clients can earn a commission. Contact us at [quicksigner.com/contact](https://www.quicksigner.com/contact/) for the terms.

**Is the signature legally binding?**
Yes, for most business documents — PAdES-sealed with an AATL certificate, carrying legal weight under US ESIGN/UETA and EU/UK eIDAS. It is not a substitute for legal advice on document types your jurisdiction specifically excludes (wills, some property transfers, certain court filings).

**Where's the full, interactive reference?**
https://quicksigner.stoplight.io/ — including a "Try it" console for every endpoint.

---

*Affiliation disclosure: this guide is published by QuickSigner. Endpoints, fields, limits, and the authentication header above are drawn directly from the official QuickSigner REST API reference.*

---

## About QuickSigner

QuickSigner is a fast, secure, ISO 27001-certified Electronic Signature Software for collecting legally binding electronic signatures. Learn more at **[quicksigner.com](https://quicksigner.com)**.
