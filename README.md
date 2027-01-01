# getpeppr

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Peppol e-invoicing for developers.** Send compliant invoices with one API call.

getpeppr is a developer-first API gateway for the [Peppol](https://peppol.org/) e-invoicing network. You send JSON — we handle UBL XML, BIS 3.0 validation, and network delivery.

---

## Quick Start

**[Get a free sandbox key →](https://console.getpeppr.dev/sign-up?source=github-docs)** Sandbox keys start with `sk_sandbox_`. The examples below send to `9925:BE0314595348` (SPF Economie), the Peppol test receiver: the sandbox delivers only to test recipients.

### 1. Install the SDK

```bash
npm install @getpeppr/sdk
```

### 2. Send an invoice (TypeScript)

```typescript
import { Peppol } from "@getpeppr/sdk";

const peppol = new Peppol({ apiKey: "sk_sandbox_..." });

// Your sandbox sender's tax profile decides which VAT line a send can carry;
// GET /identity returns that line ready to use.
const identity = await peppol.identity.get();
if (identity.sandboxFirstSend?.status !== "ready") {
  throw new Error(identity.sandboxFirstSend?.message ?? "Sandbox profile unavailable");
}

const invoice = await peppol.invoices.send({
  number: "INV-2026-001",
  to: { name: "SPF Economie (test receiver)", peppolId: "9925:BE0314595348", street: "Rue du Progrès 50", city: "Brussels", postalCode: "1210", country: "BE" },
  lines: [{ description: "Consulting", quantity: 1, unitPrice: 1000, ...identity.sandboxFirstSend.line }],
});

console.log(invoice.status); // "submitted"
```

### 3. Send an invoice (cURL)

```bash
curl -X POST https://api.getpeppr.dev/v1/invoices \
  -H "Authorization: Bearer sk_sandbox_abc123..." \
  -H "Content-Type: application/json" \
  -d '{
    "number": "INV-2026-001",
    "to": {
      "name": "SPF Economie (test receiver)",
      "peppolId": "9925:BE0314595348",
      "street": "Rue du Progrès 50",
      "city": "Brussels",
      "postalCode": "1210",
      "country": "BE"
    },
    "lines": [{
      "description": "Consulting",
      "quantity": 1,
      "unitPrice": 1000,
      "vatRate": 0,
      "vatCategory": "O"
    }]
  }'
```

### 4. Send an invoice (CLI)

```bash
# Install once
npm install -g @getpeppr/cli

# Authenticate (sandbox by default)
getpeppr login --key sk_sandbox_abc123... --sandbox

# Send a JSON file and watch delivery status
getpeppr send invoice.json --watch

# Or synthesize a quick test invoice from flags
getpeppr send --to 9925:BE0314595348 --amount 1000 --desc "Consulting"
```

The CLI also handles offline validation (`getpeppr validate`), scaffolding (`getpeppr init`), UBL conversion (`getpeppr convert`), and Peppol Directory lookups (`getpeppr lookup`).

---

## Documentation

Full documentation is available at **[getpeppr.dev/docs](https://getpeppr.dev/docs/)**.

| Guide | Description |
|-------|-------------|
| [Quick Start](https://getpeppr.dev/docs/) | Installation, first invoice, configuration |
| [Onboarding Setup](https://getpeppr.dev/docs/onboarding/) | Legal entity and Peppol identity setup |
| [Authentication](https://getpeppr.dev/docs/authentication/) | API keys, environments, rate limits |
| [Sandbox](https://getpeppr.dev/docs/sandbox/) | Sandbox limitations, quotas, and going to production |
| [Send an Invoice](https://getpeppr.dev/docs/send-invoice/) | Sending, attachments, allowances, delivery |
| [Credit Notes](https://getpeppr.dev/docs/credit-notes/) | Correcting and cancelling invoices |
| [Listing Invoices](https://getpeppr.dev/docs/receiving/) | Browsing your sent invoices |
| [Validation](https://getpeppr.dev/docs/validation/) | Client-side and server-side validation before sending |
| [Contacts & Directory](https://getpeppr.dev/docs/contacts/) | Contact management and Peppol Directory lookup |
| [France](https://getpeppr.dev/docs/france/) | Domestic French B2B under the 2026 reform (**regulated flow is sandbox-only for now**) — SIREN/SIRET, directory registration, French statuses, payment reporting |
| [Document Status](https://getpeppr.dev/docs/document-status/) | Tracking delivery lifecycle |
| [Webhooks](https://getpeppr.dev/docs/webhooks/) | Delivery status, inbound reception and platform lifecycle events |
| [Platform & Multi-Tenant](https://getpeppr.dev/docs/platform/) | Sending on behalf of sub-tenants, legal entity lifecycle, and platform webhooks |
| [Error Handling](https://getpeppr.dev/docs/error-handling/) | Error types, status codes, retries |
| [CLI](https://getpeppr.dev/docs/cli/) | Send invoices, manage credentials, validate, scaffold, convert, and lookup — all from the terminal |
| [Type Definitions](https://getpeppr.dev/docs/types/) | TypeScript interface reference |

---

## Postman Collection

Import the collection into Postman for interactive API exploration.

1. Open Postman → **Import** → select `postman/getpeppr.postman_collection.json`
2. Set collection variables:
   - `base_url` → `https://api.getpeppr.dev`
   - `api_key` → your API key (e.g. `sk_sandbox_abc123...`)

---

## Code Examples

| Language | Directory | Description |
|----------|-----------|-------------|
| TypeScript | [`examples/typescript/`](examples/typescript/) | Full SDK examples |
| Python | [`examples/python/`](examples/python/) | HTTP examples with `requests` |
| cURL | [`examples/curl/`](examples/curl/) | Command-line examples |

The key in each example tells you where it runs. An `sk_sandbox_` example sends only to the test receiver `9925:BE0314595348` — `invoice-workflow` runs as written with your sandbox key and is the full send → status → export path. The French example (`send-invoice-france`) is the exception: it addresses a French buyer and needs a French sender, see the [France guide](https://getpeppr.dev/docs/france/). It is an ordinary Peppol send. The [regulated French flow](https://getpeppr.dev/docs/france/#send) is **sandbox-only for now** and requires an eligible issuing identity and a `france` block (`cadreDeFacturation`). An `sk_live_` example (`send-invoice`, `send-credit-note`, `allowances-charges`) shows a production invoice with a realistic customer and 21 % VAT: replace the buyer with your own customer before running it.

---

## API Overview

### Invoice Lifecycle

Send an invoice, track its delivery, and export it:

```
send → track status → export (PDF, XML)
```

| Method | Endpoint | SDK Method | Description |
|--------|----------|------------|-------------|
| `POST` | `/v1/invoices` | `invoices.send()` | Validate, create, and send in one step |
| `GET` | `/v1/invoices` | `invoices.list()` | List invoices (paginated) |
| `GET` | `/v1/invoices/:id` | `invoices.getStatus()` | Get invoice details and delivery status |
| `GET` | `/v1/invoices/:id/as/:format` | `invoices.getAs()` | Download the transmitted document — UBL XML (`original`, `payload`, `xml.ubl.invoice.bis3`); `pdf` only when the access point rendered one, otherwise `404` with result code `invoices.export_format_unavailable`. The XML is never substituted for the PDF — request it explicitly |
| `POST` | `/v1/invoices/import` | `invoices.importFile()` | Validate against official OpenPeppol rulebooks and send a UBL Invoice or CreditNote you built yourself (base64-encoded JSON body) |
| `POST` | `/v1/invoices/:id/mark-as` | `invoices.markAs()` | France: report a French CTC invoice as `paid` (*signalement d'encaissement*); other states return `501` |

Invoices are immutable after submission — there are no drafts, updates, or deletes. To correct an invoice, send a credit note.

```
"submitted" → "delivered" → "accepted" → "paid"
                           → "rejected"
            → "failed"
```

### Credit Notes

| Method | Endpoint | SDK Method | Description |
|--------|----------|------------|-------------|
| `POST` | `/v1/invoices` | `invoices.send()` | Send a credit note (`isCreditNote: true`, must include `invoiceReference`) |

### Contacts

| Method | Endpoint | SDK Method | Description |
|--------|----------|------------|-------------|
| `GET` | `/v1/contacts` | `contacts.list()` | List contacts (paginated) |
| `GET` | `/v1/contacts/:id` | `contacts.get()` | Get contact details |
| `POST` | `/v1/contacts` | `contacts.create()` | Create a contact |
| `PUT` | `/v1/contacts/:id` | `contacts.update()` | Update a contact |
| `DELETE` | `/v1/contacts/:id` | `contacts.delete()` | Delete a contact |

### Bank Accounts

| Method | Endpoint | SDK Method | Description |
|--------|----------|------------|-------------|
| `GET` | `/v1/bank-accounts` | `bankAccounts.list()` | List bank accounts (paginated) |
| `GET` | `/v1/bank-accounts/:id` | `bankAccounts.get()` | Get bank account details |
| `POST` | `/v1/bank-accounts` | `bankAccounts.create()` | Create a bank account |
| `PUT` | `/v1/bank-accounts/:id` | `bankAccounts.update()` | Update a bank account |
| `DELETE` | `/v1/bank-accounts/:id` | `bankAccounts.delete()` | Delete a bank account |

### Transports

| Method | Endpoint | SDK Method | Description |
|--------|----------|------------|-------------|
| `GET` | `/v1/transports/types` | `transports.listTypes()` | List available transport types |
| `GET` | `/v1/transports` | `transports.list()` | List configured transports |
| `GET` | `/v1/transports/:code` | `transports.get()` | Get transport details |
| `POST` | `/v1/transports` | `transports.create()` | Always `405 Method Not Allowed` — transports are read-only |
| `PUT` | `/v1/transports/:code` | `transports.update()` | Always `405 Method Not Allowed` |
| `DELETE` | `/v1/transports/:code` | `transports.delete()` | Always `405 Method Not Allowed` |

> **Note:** Transports are managed by the Peppol access point. The read endpoints return the single configured transport (`id: "peppol"`, which is also the path segment); POST, PUT and DELETE answer `405` with the result code `transports.managed_by_provider`, and the SDK methods above surface that as a `PeppolApiError`.

### Directory

| Method | Endpoint | SDK Method | Description |
|--------|----------|------------|-------------|
| `GET` | `/v1/directory/:scheme/:id` | `directory.lookup()` | Lookup Peppol participant (enriched: name, country, capabilities, VAT, contacts, website) |
| `GET` | `/v1/directory/search` | `directory.search()` | Search Peppol Directory by name, country, or VAT |

Convenience method: `directory.searchByVat(vatNumber)` — searches by VAT number (country prefix stripped server-side).

### Validation

| Method | Endpoint | SDK Method | Description |
|--------|----------|------------|-------------|
| `POST` | `/v1/validate` | — (`peppol.validate()` runs locally, without a network call) | Presence check of the required fields; no SDK wrapper |
| `POST` | `/v1/validate/server` | `invoices.validateServer()` | Gateway-side validation with SDK checks, UBL generation status, and offline Peppol business rules |
| `POST` | `/v1/validate/ubl` | — (no SDK wrapper) | Validate a UBL XML document you produced yourself against the official OpenPeppol and EN 16931 rulebooks |

### Events

| Method | Endpoint | SDK Method | Description |
|--------|----------|------------|-------------|
| `GET` | `/v1/events` | `events.list()` | List usage events (paginated) |

### Legal Entities (platforms)

Platform accounts manage their customers with a **master key** (a standard key gets `403 authz.master_key_required`). See the [Legal Entities guide](https://getpeppr.dev/docs/platform/legal-entities/) for the full lifecycle.

| Method | Endpoint | SDK Method | Description |
|--------|----------|------------|-------------|
| `POST` | `/v1/legal-entities` | `legalEntities.create()` | Create a customer, idempotent by `externalId` (`202` created, `200` already existed) |
| `GET` | `/v1/legal-entities` | `legalEntities.list()` | List customers, newest first (paginated) |
| `GET` | `/v1/legal-entities/:id` | `legalEntities.get()` | Read one customer and its status |
| `DELETE` | `/v1/legal-entities/:id` | `legalEntities.archive()` | Archive (soft-delete) a customer; archived customers can no longer send |
| `POST` | `/v1/legal-entities/:id/attestation` | `legalEntities.requestAttestation()` | In production, send or refresh the authorisation email. After `provisioning_failed`, fix the cause and call again to start a new 30-day window without another email or authorisation (`202`) |
| `POST` | `/v1/legal-entities/:id/formal-agreement` | `legalEntities.requestFormalAgreement()` | France: issue a signing link in the sandbox only (`201`). Production master keys receive `422 legal_entities.fr_annuaire_production_unavailable` |
| `GET` | `/v1/legal-entities/:id/formal-agreement` | `legalEntities.getFormalAgreement()` | France: read the formal agreement's state |
| `DELETE` | `/v1/legal-entities/:id/formal-agreement` | `legalEntities.revokeFormalAgreement()` | France: relay the company's written revocation (`?agreementNumber=`) |

#### Network role (send-only)

`networkRole` says what getpeppr does on the Peppol network for the customer, fixed at creation:

- `send_and_receive` (the default when omitted): getpeppr sends and receives for it, as for every customer created before.
- `send_only`: for a Belgian company that already receives its invoices at another access point and keeps doing so. getpeppr only sends for it, and once it is authorised re-checks every 6 hours that the other access point still receives for it. In the sandbox, send-only is open to every platform account. In production it is **enabled per account by getpeppr**.

`customerReference` is your reference for your contract with that customer (1–64 characters, never invoice data), **required for a production `send_only` customer**, and fixed at creation too. Every response carries `networkRole`, `customerReference` and `receiving` (who receives the customer's invoices: `getpeppr`, or for a send-only customer `elsewhere`, `none` or `unknown`); a send-only customer also carries `authorisation`, and `suspension` while its `status` is `suspended`.

```typescript
// @getpeppr/sdk 6.7.0 or later types these fields; earlier versions drop them.
const customer = await peppol.legalEntities.create({
  externalId: "be-customer-7",
  companyName: "Example BV",
  country: "BE",
  address: { line1: "Rue de la Loi 1", city: "Bruxelles", zip: "1000" },
  identifiers: [{ scheme: "0208", value: "0000500044" }], // sandbox test range
  networkRole: "send_only",
  customerReference: "CTR-2026-0412", // required with a production key
});

const current = await peppol.legalEntities.get(customer.id);
console.log(current.networkRole, current.receiving?.handledBy);
if (current.status === "suspended") console.log(current.suspension?.reasons);
```

The SDK copies these fields only when the response carries them well-formed: read an absent `networkRole` as unknown, never as `send_and_receive`. In production a send-only customer does not reach `active` and cannot send yet: the authorisation it needs is not open. In the sandbox its authorisation is simulated (`authorisation.method` is `sandbox_simulated`) and getpeppr checks its receiving on the Peppol test network within minutes: a test-range number that no access point serves ends `suspended` (`receiving_registration_not_found`), while getpeppr's sandbox proof identity `0208:0000146389` (optionally followed by `9925:BE0000146389`) counts as received elsewhere, becomes `active` and can send to a test buyer. See [Network role](https://getpeppr.dev/docs/platform/legal-entities/#network-role).

Send-only refusals at creation. Nothing is created when one applies. First, before the rest of the body, these checks run in the order of the table, the first refusal winning:

| Status | Result code | When |
|--------|-------------|------|
| `403` | `legal_entities.send_only_not_enabled` | Production: the account is not enabled for send-only (contact support, or use `send_and_receive`). Never in the sandbox |
| `422` | `legal_entities.send_only_not_available_in_country` | The country does not offer send-only (Belgium only) |
| `422` | `legal_entities.send_only_proof_identifier_missing` | The identifiers do not start with the one the company already receives on (in Belgium, its enterprise number, scheme `0208`) |
| `400` | `legal_entities.identifier_set_invalid` | Anything other than that identifier, optionally followed by its own VAT number (scheme `9925`, `BE` plus the same enterprise number; sandbox only for now, see below) |
| `422` | `legal_entities.send_only_customer_reference_missing` | Production: `customerReference` is missing |
| `422` | `legal_entities.send_only_sandbox_identity_required` | Sandbox: an identifier outside the sandbox test range (`0000` plus six digits with a valid modulo-97 check, never a real company's) |

Then the rest of the body, the order of the identifiers and their duplicates are checked (`400`). In production a send-only customer carries one identifier: a set receives `422 legal_entities.multiple_identifiers_production_unavailable`. Last, before anything is created, getpeppr reads the Peppol network:

| Status | Result code | When |
|--------|-------------|------|
| `422` | `legal_entities.receiving_registration_not_found` | Production: no access point publishes a receiving service for that identifier |
| `422` | `legal_entities.send_only_sandbox_identity_required` | Sandbox: an access point already serves a test-range identifier on the Peppol test network (getpeppr's own sandbox proof identities, such as `0208:0000146389`, are the exception) |
| `503` | `legal_entities.receiving_registration_unverifiable` | The Peppol network could not be read, in either environment; retry the same request |

Also at creation: `400 legal_entities.network_role_invalid` when `networkRole` is neither value, and, when the `externalId` already exists, `409 legal_entities.network_role_change_not_available` (another role) or `409 legal_entities.customer_reference_immutable` (another `customerReference`).

After creation:

| Status | Result code | When |
|--------|-------------|------|
| `422` | `attestation.send_only_not_available` | Email attestation is requested for a send-only customer |
| `422` | `invoices.sender_sending_suspended` | A send on behalf of a `suspended` send-only customer; the reasons are in `suspension.reasons` |
| `429` | `invoices.send_only_daily_limit` | In its first 30 days after activation, a send-only customer's 51st document in one UTC day; `Retry-After` points at the next 00:00 UTC |

A document that reaches getpeppr for a send-only customer is not delivered and not billed: you receive `inbound.document.undeliverable` with reason `send_only_entity`. Every code is in the [result catalogue](https://getpeppr.dev/docs/api-results/).

#### French customers: the formal agreement

Registering a `0225` address in the French directory requires a signed formal agreement. getpeppr prepares the mandate (form 2A) and the agreement (form 2B) as one PDF. The company's legal representative signs and getpeppr countersigns. Your platform is not a party to the agreement. Until both parties sign, the customer's `0225` identifier stays in provisioning.

**Request signing links in the sandbox only.** The sandbox simulates the signature (`method: "sandbox_simulated"`). In production, getpeppr refuses both `0225` registration and signing link requests. You can still read an existing agreement (`GET`) or revoke it (`DELETE`).

```typescript
// @getpeppr/sdk 6.9.0 or later. Sandbox master key.
const { signingUrl, formalAgreement } = await peppol.legalEntities.requestFormalAgreement("le_id");
// Show signingUrl to the company's legal representative (valid 30 days; treat it as a secret).
console.log(formalAgreement.status); // "awaiting_signature"

const agreement = await peppol.legalEntities.getFormalAgreement("le_id");
if (agreement.status === "in_force") console.log(agreement.addresses);

// When the company revokes it in writing, relay it, naming the agreement it revoked:
const revoked = await peppol.legalEntities.revokeFormalAgreement("le_id", {
  agreementNumber: agreement.agreementNumber,
});
console.log(revoked.formalAgreement.endReason, revoked.addressesRemovalPending);
```

`legal_entity.formal_agreement_signed` means signed by both parties, not registered: wait for `legal_entity.registered`; the agreement reads `in_force` once deposited. Refusals: `422 legal_entities.fr_annuaire_production_unavailable` (production `POST` for a signing link on an entity you own, or production `0225` registration), `422 legal_entities.formal_agreement_not_applicable` (no `0225` address), `409 legal_entities.formal_agreement_already_signed`, `409 legal_entities.formal_agreement_awaiting_getpeppr`, `409 legal_entities.formal_agreement_not_revocable`, and `404 legal_entities.formal_agreement_not_found` on a read before any request. See [The formal agreement](https://getpeppr.dev/docs/platform/legal-entities/france/#formal-agreement).

### Webhooks

Verify incoming webhook signatures using HMAC-SHA256:

```typescript
import { webhooks } from "@getpeppr/sdk";

const event = await webhooks.constructEvent(
  rawBody,                    // raw request body string
  String(req.headers["getpeppr-signature"] ?? ""),
  process.env.WEBHOOK_SECRET!, // set in your environment
);

console.log(event.type); // e.g. "invoice.sent"
```

| Event | Description |
|-------|-------------|
| `invoice.sent` | Invoice successfully delivered to recipient's access point |
| `invoice.accepted` | Recipient accepted the invoice |
| `invoice.refused` | Recipient rejected the invoice |
| `invoice.error` | The invoice failed (final state): delivery failed, our Peppol access point refused to process the document before sending it (this can follow a `201` from `POST /v1/invoices/import`), or the recipient's accredited platform rejected it after receiving it (France: *Rejetée*, 213). Correct it and send again. `detail.platformFiscal` is set when the recipient's platform rejected it; otherwise `detail.delivery.code` names a delivery failure (`failed`) or a refusal to process (`unprocessable_entity`) |
| `invoice.registered` | Cleared by tax authority (e.g., KSA, PT) |
| `invoice.received` | Receipt acknowledged by recipient |
| `invoice.paid` | Payment confirmed by recipient |
| `invoice.undeliverable` | No receiving capability found (`status: "no_action"`), or no delivery evidence after 7 days (`status: "failed"`). The latter is our own timeout policy, not proof that the recipient is absent. Inspect the current invoice status before deciding whether to retry |
| `invoice.delivery_unconfirmed` | No delivery evidence yet — not a failure; `invoice.sent` follows and supersedes it if delivery is confirmed later |
| `invoice.partially_paid` | Recipient confirmed a partial payment |
| `invoice.under_query` | Recipient raised a question about the invoice |
| `invoice.conditionally_accepted` | Recipient accepted the invoice subject to conditions |
| `invoice.status_changed` | Generic status notification with the full per-axis state — opt-in, never matched by `*` |
| `legal_entity.registered` | Public receive discovery verified the platform sub-tenant’s SML → SMP → Invoice metadata → active AS4 path. Identity verification alone does not emit it; status is `active`, or `no_registry` for the sandbox registryless test scheme |
| `legal_entity.verification_failed` | Platform sub-tenant registry verification failed |
| `legal_entity.unsupported_scheme` | Platform sub-tenant identifier uses a scheme with no automatic validator |
| `legal_entity.awaiting_authz` | Platform sub-tenant authorisation email is awaiting customer action |
| `legal_entity.awaiting_release` | In production, the sub-tenant has authorised registration, but another Peppol access point holds the address (`heldBy` names its SMP host when known). getpeppr registers the identifier once it finds the address free. The normal window is 30 days. Only if registration is paused at the deadline can getpeppr make one last attempt within the next 24 hours. |
| `legal_entity.registration_failed` | Network registration failed. The event carries `reason` if publication failed or the window expired, or `stopReason` if getpeppr stopped registration in production, even before the deadline. The two fields never appear together. |
| `legal_entity.send_ready` | A send-only sub-tenant (`networkRole: "send_only"`) is ready to send: its authority is proven and another access point receives its invoices. `legal_entity.registered` is never sent for this role |
| `legal_entity.suspended` | A send-only sub-tenant can no longer send; `suspension.reasons` says why (receiving registration not found, lost or unverifiable, or blocked by getpeppr) |
| `legal_entity.resumed` | A suspended send-only sub-tenant can send again. For these three events only the latest transition is delivered: order them by `occurredAt` per `legalEntityId`, and treat `status` on the legal entity as authoritative |
| `legal_entity.formal_agreement_signed` | A French sub-tenant's formal agreement is signed by the company and countersigned by getpeppr. It is not a registration: wait for `legal_entity.registered` |
| `peppol_identifier.verified` | A Peppol identifier completed registry verification |
| `peppol_identifier.verification_failed` | A Peppol identifier failed registry verification |
| `inbound.invoice.received` | An invoice addressed to your Legal Entity was received from the Peppol network |
| `inbound.creditnote.received` | A credit note addressed to your Legal Entity was received from the Peppol network |
| `inbound.document.undeliverable` | A document addressed to your account was received from the Peppol network but could not be delivered to you (for example `reason: "send_only_entity"`). Also sent to endpoints subscribed to the reception event of that document's type |
| `test.ping` | Test event sent during endpoint setup |
| `*` | Wildcard — subscribes to every event type except `invoice.status_changed`, which is opt-in |

**Tracking a registration in production.** A past-due or suspended platform contract or a new identity check pauses registration. If the pause lasts until `registrationDetail.waitingUntil`, getpeppr checks once more. It makes the final attempt only if the cause has cleared by that check. Otherwise it stops registration. Calling `legalEntities.requestAttestation()` after the deadline but before that last check can return `409`. Wait for `legal_entity.registered` or `legal_entity.registration_failed` before closing your follow-up.

With SDK 6.10.0 or later, `legalEntities.get()` exposes `registrationStop.reason` when getpeppr stopped registration and the status is `provisioning_failed`. If the primary identifier is unverified, the status reflects that instead. Read `stopReason` on the webhook event in that case. If either field reads `not_eligible`, contact support before retrying.

See the full [Webhooks guide](https://getpeppr.dev/docs/webhooks/) for payload shapes, the `Getpeppr-Signature` format, and retry behaviour.

#### Inbound Reception

When a supplier on the Peppol network sends an invoice or credit note **to** one of your Legal Entities, getpeppr stores the document and dispatches an `inbound.invoice.received` or `inbound.creditnote.received` event. Every Legal Entity created with the default `networkRole`, `send_and_receive`, receives from the day it is registered, in sandbox and in production, with nothing to enable. A [`send_only`](#network-role-send-only) Legal Entity never receives at getpeppr — its company keeps receiving at its other access point — so no `inbound.*.received` event is sent for it.

Inbound events are not sent at the moment of network delivery: getpeppr collects received documents every 5 minutes, in sandbox and in production. A delivered document appears in `GET /v1/received-documents`, and its `inbound.*.received` event is sent, at the next collection rather than at the moment of delivery. A cadence, not a guaranteed delay (a backlog or an incident can hold a document for longer): an empty list right after a send is normal, and every list response says so in `reception.collection_interval_seconds` ([details](https://getpeppr.dev/docs/webhooks/#reception-timing)).

> **Not to be confused with `invoice.received`** — that outbound event means a document _you sent_ was acknowledged by the recipient's access point. The `inbound.*` events mean a document was sent _to you_ by a third party.

Delivery is at-least-once: **deduplicate on `data.receivedDocumentId`**, the stable idempotency key for inbound events (one received document, one id, however many deliveries). The UBL XML is embedded in the payload as base64 (`data.document.content`) for documents up to 512 KB; larger documents set `content` to `null` with `contentOmittedReason: "size"`. Fetch those — and any document you did not persist — or send Peppol BIS Invoice Responses (accept, reject, query, paid…) through the received-documents API:

| Method | Endpoint | SDK Method | Description |
|--------|----------|------------|-------------|
| `GET` | `/v1/received-documents` | — (no SDK wrapper) | Paginated list of received documents, newest first |
| `GET` | `/v1/received-documents/:id` | — (no SDK wrapper) | Get one received document and its metadata |
| `GET` | `/v1/received-documents/:id/as/xml` | — (no SDK wrapper) | Download the original UBL XML, byte for byte |
| `POST` | `/v1/received-documents/:id/responses` | `receivedDocuments.respond()` | Send a Peppol BIS Invoice Response (`AB`, `IP`, `UQ`, `CA`, `RE`, `AP`, `PD`) to the sender (`202`) |
| `GET` | `/v1/received-documents/:id/responses` | `receivedDocuments.listResponses()` | List Invoice Responses sent on a received document, oldest first, with delivery state |

Use `data.receivedDocumentId` as `:id`. The list accepts `limit`, `offset`, and `legalEntityId` to filter by receiving Legal Entity. Results are scoped to your account **and to the environment of your API key** — a sandbox key never returns production documents.

---

## Advanced Features

### Pre-send Recipient Validation

Optionally check, when sending, that the recipient is registered on the Peppol
network. The gateway asks the SML — the registry every access point routes by —
of your key's network: the Peppol test network for a sandbox key, the production
network for a live key. It does not read the public Peppol Directory, which can
lag the network by a day. Registered is not proof of receive readiness: a
recipient that does not accept invoices still fails later, through the
`invoice.undeliverable` webhook. An SML that cannot be read never blocks a send.

```typescript
import { PeppolApiError } from "@getpeppr/sdk";

// Choose one mode per invoice. Use "warn" instead to submit anyway: when the SML
// has no record, `result.warnings` carries `ruleId: "recipient_not_on_network"`
// (SDK 6.5.0 or later; earlier versions could drop it), and the provider may
// still refuse an unroutable recipient (422 provider.rejected). Omit the option
// for no check. This sends when checks pass.
try {
  const strict = await peppol.invoices.send(data, { validateRecipient: "strict" });
} catch (err) {
  // The result code keeps its historical name; the check reads the SML.
  if (err instanceof PeppolApiError &&
      err.resultCode === "invoices.recipient_not_in_directory") {
    console.error("Recipient not found on the Peppol network (no SML record)");
  } else {
    throw err; // Other validation, authentication and rate-limit failures.
  }
}
```

Also available via the `x-validate-recipient` header in REST calls.

### Pagination Iterator

Automatically paginate through all results:

```typescript
for await (const invoice of peppol.invoices.listAll()) {
  console.log(invoice.number);
}
```

Also available on `contacts.listAll()`, `bankAccounts.listAll()`, `events.listAll()`, and `legalEntities.listAll()`.

> **Note:** `invoices.list()` returns outbound invoice submissions (invoices you sent). Inbound documents (invoices and credit notes sent _to_ you) are delivered through the `inbound.*` webhook events and can be read back from `GET /v1/received-documents` (see [Inbound Reception](#inbound-reception)). **The SDK does not wrap those retrieval endpoints yet** (it wraps Invoice Responses via `receivedDocuments.respond()` and `receivedDocuments.listResponses()`) — call them over HTTP with your API key in the meantime.

### Batch Send

Send multiple invoices concurrently:

```typescript
const result = await peppol.invoices.sendBatch(invoices, {
  concurrency: 5,
  stopOnError: false,
});

console.log(`${result.succeeded.length} sent, ${result.failed.length} failed`);
```

### Status Polling

Wait for an invoice to reach a target status:

```typescript
const final = await peppol.invoices.waitFor(invoice.id, "accepted", {
  interval: 2000,   // poll every 2s
  timeout: 60_000,  // give up after 60s
});
```

---

## Verifying these examples

Every example in this repository is compiled, parsed or run on every pull request
and on every push to `main` ([CI](.github/workflows/ci.yml)).

Every `/v1/…` path mentioned in the published content — the endpoint tables
above, the prose, the Python and TypeScript examples, the curl blocks and the
Postman collection — is checked against the
[OpenAPI spec](https://getpeppr.dev/openapi.yaml) getpeppr publishes. Where a mention also states its HTTP method — a table row, a
`curl -X`, a Postman request — the method is checked against the spec too; a bare
path is checked for existence only.

To run the same checks locally:

```bash
npm ci
pip install -r examples/python/requirements.txt   # required to run the export examples
npm run check
```

| Command | What it proves |
| --- | --- |
| `npm run check:examples` | `examples/typescript/` compiles with `strict` against `@getpeppr/sdk` |
| `npm run check:peppol-ids` | every published Peppol identifier passes the validator shipped in `@getpeppr/sdk` |
| `npm run check:snippets` | the TypeScript fragments in this README compile too |
| `npm run check:python` | `examples/python/` is syntactically valid (`py_compile`) |
| `npm run check:shell` | every `bash` block in the Markdown files parses (`bash -n`) |
| `npm run check:postman` | the Postman collection parses, declares the Collection v2.1 schema, every request has a method and a URL, and nothing in it carries a script |
| `npm run check:routes` | every mentioned `/v1/…` path exists in the published OpenAPI spec, and its method too wherever the mention states one |
| `npm run check:export` | the export examples, **executed** against a local replay of the gateway, check the PDF marker and byte length, and never write an error body under a `.pdf` or `.xml` name |
| `npm run check:runtime` | the Express webhook accepts a signed inbound payload with 512 KB of embedded XML, rejects invalid signatures and oversized bodies; Python validation and the Python/TypeScript strict-recipient examples (including this README’s snippet) handle replayed success and error responses |
| `npm run check:entry-point` | this repository stays a working way in: a sandbox sign-up link before the first sample, no link to a retired repository or domain, none of the known unreachable or real-participant recipients, and every example file or Markdown block that calls `invoices.send(` or `/v1/invoices` with a literal `sk_sandbox_` key names no Peppol identifier but the test receiver and no non-zero `vatRate` (the French example is exempt) |

The discovery sweeps also assert a minimum count, so an empty set of examples
fails rather than passing green. Runtime checks name the scenarios they execute.

### What these checks do not prove

The compile and parse checks do not execute examples, so a syntactically
valid example that is wrong at runtime still passes: a misspelled response field,
a request body that is not valid JSON, a `curl` flag that does not exist.
`check:routes` covers the URLs and their methods; the field-level half is
covered only by the runtime scenarios described below, and other behaviour still
needs review against the API.

`check:export` **runs** the export examples — the four TypeScript and Python files and the three `curl`
blocks — against a local replay of the gateway, in three scenarios: a PDF exists,
no PDF exists, the invoice is unknown. It refuses a file whose name its contents
contradict, and requires the explicit XML request to leave the file it promises.
It says nothing about any other example, and nothing about whether the gateway
still answers the way the replay says it does.

`check:runtime` executes the Express webhook locally and the Python validation
and Python/TypeScript directory examples, including this README’s recipient-check
snippet, with intercepted HTTP calls. Its response fixtures check
client behaviour; they do not prove live validation or delivery on Peppol.

No check calls the getpeppr API, and none needs a real API key or webhook secret.
Between them the checks make one outbound network request, an anonymous `GET` of the public OpenAPI spec
— `check:routes` fails if that URL answers `4xx`, because then the spec is not
where we say it is, and skips with a warning on a timeout or a `5xx`, which is
the upstream's problem and has its own monitor. `check:export` talks only to a
server it starts on `127.0.0.1`; the webhook runtime check also uses loopback.
(Installing the toolchain, of course, reaches npm and PyPI.)

## License

MIT — see [LICENSE](LICENSE).

Built by Zero Loop Labs Ltd — [getpeppr.dev](https://getpeppr.dev).
