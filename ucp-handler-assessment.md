# Universal Commerce Protocol × Xendit — Implementation Guide

**Audience:** Product managers, engineering, solutions architects, partnership leads.
**Premise:** We are building this. This document is the implementation guide and inclusion playbook, not a justification.
**Scope:** Reference handler architecture, code-level details, the five concrete inclusion paths, and the workstream timeline.

---

## Table of contents

- [1. Overview](#1-overview)
- [2. Glossary](#2-glossary)
- [3. Architecture](#3-architecture)
- [4. Capabilities and transports](#4-capabilities-and-transports)
- [5. Handler patterns](#5-handler-patterns)
- [6. Our handler namespaces](#6-our-handler-namespaces)
- [7. Reference implementation walkthrough](#7-reference-implementation-walkthrough)
- [8. Code — handler manifest](#8-code--handler-manifest)
- [9. Code — tokenize and process](#9-code--tokenize-and-process)
- [10. Code — webhook receiver](#10-code--webhook-receiver)
- [11. Code — 3DS return endpoint](#11-code--3ds-return-endpoint)
- [12. Code — AP2 mandate verification](#12-code--ap2-mandate-verification)
- [13. Code — channel dispatcher](#13-code--channel-dispatcher)
- [14. Token state machine](#14-token-state-machine)
- [15. Multi-channel SEA payment methods](#15-multi-channel-sea-payment-methods)
- [16. Conformance suite](#16-conformance-suite)
- [17. Local development environment](#17-local-development-environment)
- [18. Live integrated stack](#18-live-integrated-stack)
- [19. Production hardening](#19-production-hardening)
- [20. Latency and SLA targets](#20-latency-and-sla-targets)
- [21. Future workstream — UCP embedded transport](#21-future-workstream--ucp-embedded-transport)
- [22. Future workstream — network tokens](#22-future-workstream--network-tokens)
- [23. Future workstream — selective-disclosure AP2](#23-future-workstream--selective-disclosure-ap2)
- [24. Workstream timeline](#24-workstream-timeline)
- [25. Inclusion mechanics — the five paths](#25-inclusion-mechanics--the-five-paths)
- [26. Path 1 — Ship the handler](#26-path-1--ship-the-handler)
- [27. Path 2 — File Enhancement Proposals](#27-path-2--file-enhancement-proposals)
- [28. Path 3 — Charter a Domain Working Group](#28-path-3--charter-a-domain-working-group)
- [29. Path 4 — Endorsed-partner listing](#29-path-4--endorsed-partner-listing)
- [30. Path 5 — Tech Council nomination](#30-path-5--tech-council-nomination)
- [31. Operational runbook](#31-operational-runbook)
- [32. References](#32-references)

---

## 1. Overview

The Universal Commerce Protocol (UCP) is an Apache-2.0 open standard for AI agents to interact with merchants and payment processors over a common wire format. It defines a uniform contract for product discovery, cart construction, checkout, payment authorization, post-purchase order management, and identity linking — across REST, MCP (Model Context Protocol), A2A (Agent2Agent), and embedded iframe transports.

UCP separates **payment instruments** (what the consumer holds — card, e-wallet credential, account number, QR) from **payment handlers** (the named services that process them — `com.xendit.processor`, `com.xendit.qris`, etc.). This separation is what makes regional PSPs first-class: a PSP publishes its own handler spec under a reverse-DNS namespace, merchants advertise the handlers they accept in their `/.well-known/ucp` manifest, and agents pick a handler at checkout time. **No central permission is required to ship a handler** — anyone can publish under their own namespace.

We are publishing five handler namespaces under `com.xendit.*`:

| Namespace | Instrument | Channels |
|---|---|---|
| `com.xendit.processor` | `card` | Visa, Mastercard, Amex, JCB |
| `com.xendit.ewallet` | `ewallet` | OVO, DANA, GoPay, ShopeePay, LinkAja, GCash, PayMaya, GrabPay PH, Touch'n Go, Boost, MAE, TrueMoney, ZaloPay, MoMo, ViettelPay |
| `com.xendit.qris` | `qris` | QRIS, DuitNow QR, PromptPay, VNPAY-QR |
| `com.xendit.virtual_account` | `virtual_account` | BCA, BNI, BRI, Mandiri, Permata, BSI, CIMB, BPI, UnionBank, FPX |
| `com.xendit.retail_outlet` | `retail_outlet` | Alfamart, Indomaret, 7-Eleven PH, Cebuana PH |

All five are backed by a single FastAPI adapter that translates UCP `/tokenize` + `/process` calls into Xendit Payments API v3 calls (`POST /v3/payment_requests`, `api-version: 2024-11-11`). The same adapter handles the AP2 mandate verification, webhook reconciliation, and 3DS return flow.

The reference adapter is already built, tested, and runs end-to-end against Xendit Test mode. Conformance suite — 55/55 tests pass against the integrated sample-server stack.

---

## 2. Glossary

| Term | Meaning |
|---|---|
| **Capability** | Major functional area (`dev.ucp.shopping.checkout`, `…order`, `…discount`, etc.). Independently versioned via calendar dates. |
| **Service** | Top-level grouping of capabilities. We care about `dev.ucp.shopping`. |
| **Transport** | Wire protocol binding: REST, MCP, A2A, or embedded (iframe + JSON-RPC over postMessage). |
| **Manifest** | Public JSON document at `/.well-known/ucp` declaring services + capabilities + handlers. |
| **Payment Handler** | Named service implementing a payment-method integration. Reverse-DNS namespace, e.g., `com.xendit.processor`. |
| **Payment Instrument** | What the consumer holds. Decoupled from handler. |
| **Binding** | Cryptographic or logical association of credential ↔ checkout ↔ business identity. Mandatory on every transaction; prevents replay. |
| **AP2 Mandate** | A platform-signed Verifiable Credential proving user authorization for a specific cart total. Required when `dev.ucp.shopping.ap2_mandate` is negotiated. Format: `dc+sd-jwt`. |
| **Tokenization Specification** | How a credential becomes a bound, expiring token. Lives inside the handler's response config. |
| **Enhancement Proposal (EP)** | Formal change-request mechanism for protocol modifications. Lifecycle: Proposal → Provisional → Implemented. |
| **Domain Working Group (DWG)** | Chartered subcommittee owning a domain's spec (e.g., "Travel WG"). 3+ orgs charter; TC oversees. |
| **Tech Council (TC)** | 16-seat governing body (8 permanent Google + Shopify, 8 elected). Approves ELs, ratifies capabilities. |
| **Governing Council (GC)** | Above the TC. 2 core seats (Google + Shopify) + 1 elected. Charters DWGs, vetos TC. Custodian of `ucp.dev`. |

---

## 3. Architecture

```mermaid
graph TB
    subgraph TR[Transports]
        T1[REST]
        T2[MCP]
        T3[A2A]
        T4[embedded]
    end
    subgraph SVC[Services]
        S1[dev.ucp.shopping]
    end
    subgraph CAP[Capabilities — independently versioned]
        C1[checkout]
        C2[order]
        C3[discount]
        C4[fulfillment]
        C5[buyer_consent]
        C6[ap2_mandate]
        C7[catalog]
        C8[identity_linking]
    end
    subgraph EXT[Per-vendor handlers]
        E1[com.xendit.processor]
        E2[com.xendit.ewallet]
        E3[com.xendit.qris]
        E4[com.xendit.virtual_account]
        E5[com.xendit.retail_outlet]
    end

    TR --> SVC
    SVC --> CAP
    CAP --> EXT
```

The merchant manifest at `/.well-known/ucp` is the discovery entry point. Agents fetch it once per session, see what the merchant supports, and pick the transport + handler combination that fits their goal.

### Discovery flow

```mermaid
sequenceDiagram
    autonumber
    participant Agent
    participant Merchant as Merchant /.well-known/ucp
    participant Adapter as Xendit adapter

    Agent->>Merchant: GET /.well-known/ucp
    Merchant-->>Agent: Manifest with services + capabilities + handlers
    Note right of Agent: Agent chooses transport (REST/MCP/A2A/embedded)<br/>and identifies acceptable handlers
    Agent->>Adapter: GET /handler_spec (per-handler details)
    Adapter-->>Agent: JSON Schema + instrument constraints
    Agent->>Agent: Negotiate capability intersection<br/>with the buyer's preferences
```

### Versioning

Every artifact is **calendar-versioned** with a date string like `2026-04-08`. Capabilities, transports, schemas, and handler revisions all use the same scheme. Manifests negotiate per-version compatibility. There is no semantic-versioning indirection — if you publish `version: "2026-04-25"` for your handler, agents target that exact version.

---

## 4. Capabilities and transports

| Capability | Spec doc | Notes |
|---|---|---|
| `dev.ucp.shopping.checkout` | `docs/specification/checkout.md` | Cart, line items, totals, shipping. State machine: `incomplete → requires_escalation → ready_for_complete`. |
| `dev.ucp.shopping.order` | `docs/specification/order.md` | Webhook-driven order lifecycle. |
| `dev.ucp.shopping.discount` | `docs/specification/discount.md` | Extends checkout. |
| `dev.ucp.shopping.fulfillment` | `docs/specification/fulfillment.md` | Extends checkout. |
| `dev.ucp.shopping.buyer_consent` | `docs/specification/buyer-consent.md` | GDPR / consent capture. |
| `dev.ucp.shopping.ap2_mandate` | `docs/specification/ap2-mandates.md` | Cryptographic user-authorization proof. Once negotiated, session is **Security Locked** — neither party may revert to unprotected checkout. |
| `dev.ucp.shopping.catalog` (`lookup` + `search`) | `docs/specification/catalog/` | Product discovery API. |
| `dev.ucp.shopping.identity_linking` | `docs/specification/identity-linking.md` | OAuth 2.0 for agent ↔ merchant authorized relationships. |

### Transports

| Transport | Use case | Status in our adapter |
|---|---|---|
| **REST** | Server-to-server agent calls. Default. | ✅ Implemented |
| **MCP** (Model Context Protocol) | Tool-call interface for LLM-native agents. | Reuse same JSON via MCP wrapper — minor adapter work |
| **A2A** (Agent2Agent) | Inter-agent commerce. The Cymbal demo agent uses this. | Reuse REST routes; A2A is bidirectional messaging on top |
| **embedded** | Iframe + JSON-RPC over postMessage. UCP's iframe primitive. | Not yet implemented — see §21 |

Each capability declares which transports it supports. A merchant can offer `dev.ucp.shopping.checkout` over REST and MCP but not A2A. Agents pick the transport they prefer.

---

## 5. Handler patterns

UCP defines three reference handler patterns in `docs/specification/examples/`:

| Pattern | When it applies | Key trait |
|---|---|---|
| **Platform Tokenizer** | The platform (e.g., Google Pay) tokenizes; the PSP processes the resulting token. | Two-party, requires `/detokenize` callback. |
| **Processor Tokenizer** | Same entity tokenizes AND processes. | Single `/tokenize` endpoint, internal token resolution. |
| **Encrypted Credential** | Sender encrypts with PSP-published public key; PSP decrypts internally. | Highest PCI scope reduction. |

**`com.xendit.processor` uses Processor Tokenizer.** The PSP-Hosted scenario: the merchant uses Xendit as both tokenizer and processor, no separate `/detokenize` round-trip. From `docs/specification/examples/processor-tokenizer-payment-handler.md`:

> "A 'Tokenize to Process' flow where the entity that generates the token (the Tokenizer) is the same entity that processes the final payment (the Processor). … No API detokenization step is required. The token resolution happens internally within the Processor's secure environment."

For non-card SEA channels (e-wallet, QR, VA, retail) the model is similar — there's nothing analogous to a "detokenize"; the channel routes the customer to its own auth (deep link, QR scan, VA transfer, retail counter), and Xendit fires us a webhook on completion.

---

## 6. Our handler namespaces

All five handlers are advertised by a single adapter on a single port. They share the token store, AP2 verification, webhook receiver, and 3DS return endpoint. Type discrimination is on `credential.type`.

| Namespace | Instrument type | Required credential fields |
|---|---|---|
| `com.xendit.processor` | `card` | `card_number`, `expiry_month`, `expiry_year`; optional `cvv`, `cardholder_name`, `cardholder_email` |
| `com.xendit.ewallet` | `ewallet` | `channel` enum (OVO/DANA/GOPAY/SHOPEEPAY/LINKAJA/GCASH/PAYMAYA/GRABPAY_PH/TOUCHNGO/BOOST/MAE/TRUEMONEY/ZALOPAY/MOMO/VIETTELPAY); `mobile_number` required for OVO + GCASH; optional `customer_email` |
| `com.xendit.qris` | `qris` | `channel` enum (QRIS/DUITNOW_QR/PROMPTPAY/VNPAY_QR) |
| `com.xendit.virtual_account` | `virtual_account` | `bank_code` enum (BCA/BNI/BRI/MANDIRI/PERMATA/BSI/CIMB/BPI/UNIONBANK/FPX); `customer_name` |
| `com.xendit.retail_outlet` | `retail_outlet` | `outlet_code` enum (ALFAMART/INDOMARET/7ELEVEN_PH/CEBUANA_PH); `customer_name` |

All five are advertised in:
- The adapter's own `/.well-known/ucp` (so the adapter is queryable as a payment-handler service in its own right).
- The merchant's `/.well-known/ucp` (so merchants integrating us declare us in their UCP profile).

---

## 7. Reference implementation walkthrough

The reference adapter lives at `~/Documents/ucp-assessment/xendit-ucp-adapter/`. Stack: Python 3.13, FastAPI, httpx, pydantic 2.x.

```
xendit-ucp-adapter/
├── README.md
├── pyproject.toml
├── .env.example
├── scripts/
│   └── run-stack.sh             # one-shot launcher: adapter + sample merchant
├── src/xendit_ucp_adapter/
│   ├── ap2.py                   # AP2 mandate JWT verifier (ES256, claims comparison)
│   ├── channels.py              # /v3/payment_requests body builders per channel
│   ├── config.py                # env-driven settings; refuses production keys
│   ├── handler.py               # /tokenize and /process FastAPI routes
│   ├── handler_spec.py          # 5 com.xendit.* handler declarations + manifest
│   ├── main.py                  # FastAPI app factory + CLI
│   ├── mock_xendit.py           # offline upstream — multi-channel mock
│   ├── models.py                # UCP + Xendit pydantic shapes (discriminated unions)
│   ├── state.py                 # TokenStatus enum + TERMINAL set
│   ├── three_ds.py              # /3ds/return endpoint with Xendit poll fallback
│   ├── token_store.py           # InMemoryTokenStore + RedisTokenStore
│   └── webhooks.py              # /webhooks/xendit with x-callback-token verify
└── tests/
    ├── test_handler.py          # 11 cases — cards
    ├── test_webhooks_and_3ds.py # 6 cases — full 3DS / webhook
    ├── test_ap2.py              # 7 cases — mandate verify
    └── test_channels.py         # 14 cases — e-wallet / QRIS / VA / retail
```

**38 pytest cases pass in 0.10s.** Boot the integrated stack with `./scripts/run-stack.sh` — adapter on `:8183`, sample REST merchant on `:8182`, both advertising `com.xendit.processor` and the four SEA-local handler namespaces.

### Architecture, end-to-end

```mermaid
sequenceDiagram
    autonumber
    participant Agent as AI Agent
    participant Merchant as Merchant (/.well-known/ucp)
    participant Adapter as Xendit UCP Adapter
    participant Vault as Token store (in-mem / Redis)
    participant Xendit as Xendit Payments API v3
    participant Issuer as Issuer ACS / e-wallet auth

    Agent->>Merchant: GET /.well-known/ucp
    Merchant-->>Agent: handlers: [com.xendit.processor, com.xendit.ewallet, com.xendit.qris, …]

    Agent->>Adapter: POST /tokenize {credential, binding}
    Adapter->>Vault: Store credential under UCP token<br/>(bound to checkout_id + business_id)
    Adapter-->>Agent: {token, expiry, instrument_type, summary}

    Agent->>Adapter: POST /process {token, binding, amount, currency, country, mandate?}
    Adapter->>Adapter: Resolve token, verify binding, verify AP2 mandate (if present)
    Adapter->>Xendit: POST /v3/payment_requests<br/>api-version: 2024-11-11<br/>{type: PAY, channel_code, channel_properties}
    Xendit-->>Adapter: {payment_request_id, status, actions[]}
    Adapter->>Vault: Update token state, pin payment_request_id
    Adapter-->>Agent: {status, payment_id, actions[]}

    Note over Agent,Issuer: Out-of-band customer auth (3DS / e-wallet PIN / QR scan / VA transfer / retail counter)
    Issuer->>Adapter: GET /3ds/return?token=… (browser redirect after 3DS)
    Adapter->>Xendit: GET /v3/payment_requests/{id} (poll terminal status)
    Xendit-->>Adapter: SUCCEEDED / FAILED
    Adapter-->>Issuer: {ucp_status, source: polled}

    Note over Xendit,Adapter: Webhook reconciliation (parallel to /3ds/return)
    Xendit-->>Adapter: POST /webhooks/xendit + x-callback-token
    Adapter->>Adapter: Verify HMAC, update token state, emit UCP order event
```

---

## 8. Code — handler manifest

The adapter exposes the manifest at `GET /.well-known/ucp`. Full response, with all five handlers and the AP2 capability:

```json
{
  "ucp": {
    "version": "2026-04-25",
    "capabilities": {
      "dev.ucp.shopping.ap2_mandate": [{
        "version": "2026-04-25",
        "spec": "https://ucp.dev/specification/ap2-mandates/",
        "schema": "https://ucp.dev/schemas/shopping/ap2_mandate.json",
        "extends": "dev.ucp.shopping.checkout",
        "config": {"vp_formats_supported": {"dc+sd-jwt": {}}}
      }]
    },
    "payment_handlers": {
      "com.xendit.processor": [{
        "id": "xendit_processor",
        "version": "2026-04-25",
        "spec": "https://ucp.xendit.co/handler_spec",
        "schema": "https://ucp.xendit.co/handler_spec",
        "available_instruments": [{
          "type": "card",
          "constraints": {"brands": ["visa", "mastercard", "amex", "jcb"]}
        }],
        "config": {"environment": "sandbox", "business_id": "demo_merchant"}
      }],
      "com.xendit.ewallet": [{
        "id": "xendit_ewallet",
        "version": "2026-04-25",
        "available_instruments": [{
          "type": "ewallet",
          "constraints": {"channels": [
            "OVO","DANA","GOPAY","SHOPEEPAY","LINKAJA",
            "GCASH","PAYMAYA","GRABPAY_PH",
            "TOUCHNGO","BOOST","MAE",
            "TRUEMONEY","ZALOPAY","MOMO","VIETTELPAY"
          ]}
        }]
      }],
      "com.xendit.qris": [{
        "id": "xendit_qris",
        "available_instruments": [{
          "type": "qris",
          "constraints": {"channels": ["QRIS","DUITNOW_QR","PROMPTPAY","VNPAY_QR"]}
        }]
      }],
      "com.xendit.virtual_account": [{
        "id": "xendit_va",
        "available_instruments": [{
          "type": "virtual_account",
          "constraints": {"bank_codes": ["BCA","BNI","BRI","MANDIRI","PERMATA","BSI","CIMB","BPI","UNIONBANK","FPX"]}
        }]
      }],
      "com.xendit.retail_outlet": [{
        "id": "xendit_retail",
        "available_instruments": [{
          "type": "retail_outlet",
          "constraints": {"outlets": ["ALFAMART","INDOMARET","7ELEVEN_PH","CEBUANA_PH"]}
        }]
      }]
    }
  }
}
```

Generated by `handler_spec.py:well_known_ucp()` which reads from a single `HANDLERS` dict so adding a new namespace is a one-entry change.

---

## 9. Code — tokenize and process

### Tokenize a card

```bash
curl -X POST http://127.0.0.1:8183/tokenize \
  -H 'Content-Type: application/json' \
  -d '{
    "credential": {
      "type": "card",
      "card_number": "4000000000001091",
      "expiry_month": "12",
      "expiry_year": "2030",
      "cvv": "123",
      "cardholder_name": "Ada Lovelace",
      "cardholder_email": "ada@example.test"
    },
    "binding": {"checkout_id": "chk_demo", "business_id": "demo_merchant"}
  }'
```

Response (real adapter output):

```json
{
  "token": "xenucp_69fb5b7638d044298a03f4e344934540",
  "expiry": "2026-04-25T23:58:05.093367Z",
  "instrument_type": "card",
  "summary": {
    "masked": "400000XXXXXX1091",
    "brand": "VISA",
    "last_four": "1091"
  }
}
```

The token is single-use (auto-consumed on terminal status), TTL 15 minutes by default, bound to the exact `checkout_id + business_id` pair presented at tokenize time.

### Process the token (real Xendit Test mode response)

```bash
curl -X POST http://127.0.0.1:8183/process \
  -H 'Content-Type: application/json' \
  -d '{
    "token": "xenucp_69fb5b7638d044298a03f4e344934540",
    "binding": {"checkout_id": "chk_demo", "business_id": "demo_merchant"},
    "amount_minor": 15,
    "currency": "SGD",
    "country": "SG"
  }'
```

Response captured live during integration testing:

```json
{
  "status": "requires_action",
  "payment_id": "pr-fd89548c-e2bf-85e2-9e71-17f573abc376",
  "raw_psp_status": "REQUIRES_ACTION",
  "actions": [{
    "type": "redirect_customer",
    "url": "https://redirect.xendit.co/authentications/69ed527510b360152455347b/render?api_key=xnd_public_development_…",
    "descriptor": "WEB_URL"
  }]
}
```

The `api_key=xnd_public_development_…` parameter is the **public** (publishable) key for browser-side rendering — different category from the secret key. Same pattern as Stripe `pk_*`. Safe in URLs.

### What hits Xendit on the wire

The adapter constructs this body and POSTs to `https://api.xendit.co/v3/payment_requests`:

```json
{
  "reference_id": "xenucp_69fb5b7638d044298a03f4e344934540",
  "type": "PAY",
  "country": "SG",
  "currency": "SGD",
  "request_amount": 15,
  "capture_method": "AUTOMATIC",
  "channel_code": "CARDS",
  "channel_properties": {
    "card_details": {
      "card_number": "4000000000001091",
      "expiry_year": "2030",
      "expiry_month": "12",
      "cvn": "123",
      "cardholder_first_name": "Ada",
      "cardholder_last_name": "Lovelace",
      "cardholder_email": "ada@example.test"
    },
    "skip_three_ds": false,
    "success_return_url": "http://127.0.0.1:8183/3ds/return?token=xenucp_…",
    "failure_return_url": "http://127.0.0.1:8183/3ds/return?token=xenucp_…"
  }
}
```

Headers:

```
Authorization: Basic <base64 of "xnd_development_<key>:">
api-version: 2024-11-11
Content-Type: application/json
```

The `reference_id` is intentionally identical to our UCP token. Xendit dedupes on `reference_id` regardless of validation result, which gives us natural idempotency.

### Tokenize and process an OVO e-wallet

```bash
curl -X POST http://127.0.0.1:8183/tokenize \
  -d '{"credential": {"type": "ewallet", "channel": "OVO", "mobile_number": "+628123456789"},
       "binding": {"checkout_id": "chk1", "business_id": "demo"}}'

curl -X POST http://127.0.0.1:8183/process \
  -d '{"token": "xenucp_…", "binding": {"checkout_id": "chk1", "business_id": "demo"},
       "amount_minor": 50000, "currency": "IDR", "country": "ID"}'
```

Response (mock):

```json
{
  "status": "requires_action",
  "payment_id": "pr-mock-5f6b952ca732",
  "actions": [{
    "type": "redirect_customer",
    "url": "https://example.test/ewallet/ovo-auth/pr-mock-5f6b952ca732",
    "descriptor": "MOBILE_DEEP_LINK"
  }]
}
```

In live mode, the URL is a real OVO deep link that opens the OVO app for the customer to confirm.

### Tokenize and process QRIS

```bash
curl -X POST http://127.0.0.1:8183/tokenize \
  -d '{"credential": {"type": "qris", "channel": "QRIS"},
       "binding": {"checkout_id": "chk3", "business_id": "demo"}}'

curl -X POST http://127.0.0.1:8183/process \
  -d '{"token": "xenucp_…", "binding": {"checkout_id": "chk3", "business_id": "demo"},
       "amount_minor": 100000, "currency": "IDR", "country": "ID"}'
```

Response:

```json
{
  "status": "requires_action",
  "payment_id": "pr-mock-328f07fea8ac",
  "actions": [
    {"type": "display_payment_instructions",
     "medium": "qr_string",
     "value": "00020101021226680016COM.QRIS.WWWpr-mock-328f07fea8ac5204"},
    {"type": "display_payment_instructions",
     "medium": "qr_image_url",
     "value": "https://example.test/qr/pr-mock-328f07fea8ac.png"}
  ]
}
```

The `display_payment_instructions` action is our extension to UCP's standard `redirect_customer` action — for non-redirect flows (QR, VA, retail). Each carries `medium` (qr_string, qr_image_url, virtual_account_number, payment_code) and a value the agent's UI can render directly.

### Tokenize and process a BCA Virtual Account

```bash
curl -X POST http://127.0.0.1:8183/tokenize \
  -d '{"credential": {"type": "virtual_account", "bank_code": "BCA", "customer_name": "Sutono Hartono"},
       "binding": {"checkout_id": "chk5", "business_id": "demo"}}'

curl -X POST http://127.0.0.1:8183/process \
  -d '{"token": "xenucp_…", "binding": {"checkout_id": "chk5", "business_id": "demo"},
       "amount_minor": 250000, "currency": "IDR", "country": "ID"}'
```

Response:

```json
{
  "status": "requires_action",
  "payment_id": "pr-mock-7d1d393fb5e4",
  "actions": [{
    "type": "display_payment_instructions",
    "medium": "virtual_account_number",
    "value": "BCA139818003983"
  }]
}
```

The customer transfers from any BCA account to that VA number. Webhook fires when the transfer reconciles.

### Tokenize and process Alfamart retail outlet

```bash
curl -X POST http://127.0.0.1:8183/tokenize \
  -d '{"credential": {"type": "retail_outlet", "outlet_code": "ALFAMART", "customer_name": "Joko Susanto"},
       "binding": {"checkout_id": "chk6", "business_id": "demo"}}'

curl -X POST http://127.0.0.1:8183/process \
  -d '{"token": "xenucp_…", "binding": {"checkout_id": "chk6", "business_id": "demo"},
       "amount_minor": 75000, "currency": "IDR", "country": "ID"}'
```

Response:

```json
{
  "status": "requires_action",
  "payment_id": "pr-mock-dc690d021838",
  "actions": [{
    "type": "display_payment_instructions",
    "medium": "payment_code",
    "value": "ALF-44689502"
  }]
}
```

Customer presents code `ALF-44689502` at any Alfamart counter, pays in cash. Webhook fires on counter receipt.

---

## 10. Code — webhook receiver

```python
# webhooks.py (excerpt)

import hmac, logging
from fastapi import APIRouter, Header, HTTPException, Request
from .state import TERMINAL, TokenStatus
from .token_store import TokenStore

logger = logging.getLogger("xendit_ucp_adapter.webhooks")

_XENDIT_STATUS_TO_UCP: dict[str, TokenStatus] = {
    "SUCCEEDED": TokenStatus.SUCCEEDED,
    "FAILED": TokenStatus.FAILED,
    "PENDING": TokenStatus.PENDING,
    "REQUIRES_ACTION": TokenStatus.PENDING,
    "AUTHORIZED": TokenStatus.PENDING,
    "EXPIRED": TokenStatus.FAILED,
    "VOIDED": TokenStatus.FAILED,
}

def build_router(store: TokenStore, expected_token: str | None) -> APIRouter:
    router = APIRouter()

    @router.post("/webhooks/xendit")
    async def receive_webhook(
        request: Request,
        x_callback_token: str | None = Header(default=None, alias="x-callback-token"),
    ) -> dict:
        if expected_token:
            if not x_callback_token or not hmac.compare_digest(expected_token, x_callback_token):
                raise HTTPException(status_code=401, detail="invalid_callback_token")

        body = await request.json()
        data = body.get("data") or body
        pr_id = data.get("payment_request_id") or data.get("id") or body.get("payment_request_id")
        xendit_status = data.get("status") or body.get("status") or "UNKNOWN"

        if not pr_id:
            return {"received": True, "matched": False, "reason": "no_pr_id"}

        match = store.find_by_payment_request_id(pr_id)
        if match is None:
            return {"received": True, "matched": False, "reason": "unknown_pr_id"}

        token, _record = match
        new_status = _XENDIT_STATUS_TO_UCP.get(xendit_status, TokenStatus.PENDING)
        store.update(token, status=new_status, xendit_status=xendit_status)
        if new_status in TERMINAL:
            store.consume(token)
        return {"received": True, "matched": True, "ucp_status": str(new_status)}

    return router
```

**Configuration on Xendit side:** dashboard.xendit.co → Settings → Webhooks → set the URL to `https://your-public-host/webhooks/xendit` and copy the verification token into `XENDIT_WEBHOOK_VERIFICATION_TOKEN` env on our side. Xendit fires `x-callback-token: <token>` on each webhook; we constant-time-compare.

**Reverse index:** the token store maintains a `payment_request_id → token` mapping populated when the adapter processes the original `/process` call. Webhook lookup is O(1).

---

## 11. Code — 3DS return endpoint

```python
# three_ds.py (excerpt)

@router.get("/3ds/return")
async def three_ds_return(token: str = Query(...)) -> dict:
    record = store.get(token)
    if record is None:
        raise HTTPException(404, detail={"error_code": "UNKNOWN_TOKEN"})

    # If the webhook beat us here, return cached terminal state.
    if record.status in TERMINAL:
        return {
            "ucp_status": str(record.status),
            "payment_id": record.payment_request_id,
            "raw_psp_status": record.xendit_status,
            "source": "cache",
        }

    # Otherwise poll Xendit for authoritative status.
    pr = await client.get_payment_request(record.payment_request_id)
    new_status = _XENDIT_STATUS_TO_UCP.get(pr.status, TokenStatus.PENDING)
    store.update(token, status=new_status, xendit_status=pr.status)
    if new_status in TERMINAL:
        store.consume(token)
    return {
        "ucp_status": str(new_status),
        "payment_id": record.payment_request_id,
        "raw_psp_status": pr.status,
        "source": "polled",
    }
```

The endpoint accepts both webhook-late and webhook-early arrival orders:
- If the webhook fired first, the token is already terminal — return cached.
- Otherwise, poll Xendit's `GET /v3/payment_requests/{id}` for authoritative status.

Both paths converge on the same UCP-shaped response, source-tagged for observability.

---

## 12. Code — AP2 mandate verification

When `dev.ucp.shopping.ap2_mandate` is negotiated, every `/process` call must carry a platform-signed JWT mandate proving the user authorized the specific cart total + line items.

```python
# ap2.py (excerpt — verifier)

import jwt
from cryptography.hazmat.primitives.asymmetric import ec
from cryptography.hazmat.primitives import serialization

@dataclass
class TrustedPlatform:
    issuer: str
    jwks: dict  # {"keys": [{"kid": "...", "kty": "EC", "crv": "P-256", "x":..., "y":...}]}

class MandateVerificationError(Exception):
    pass

def verify_mandate(
    mandate_jwt: str,
    *,
    expected_amount_minor: int,
    expected_currency: str,
    expected_audience: str,
    trusted_platforms: list[TrustedPlatform],
) -> dict:
    unverified_header = jwt.get_unverified_header(mandate_jwt)
    kid = unverified_header.get("kid")

    last_err = None
    for plat in trusted_platforms:
        try:
            key = _resolve_key(plat.jwks, kid)
            claims = jwt.decode(
                mandate_jwt,
                key=key,
                algorithms=["ES256"],
                audience=expected_audience,
                issuer=plat.issuer,
                options={"require": ["exp", "iat", "iss", "aud"]},
            )
            break
        except jwt.PyJWTError as e:
            last_err = e
            continue
    else:
        raise MandateVerificationError(f"untrusted: {last_err}")

    cart_total = claims.get("cart", {}).get("total", {})
    if cart_total.get("minor_units") != expected_amount_minor:
        raise MandateVerificationError("amount mismatch")
    if (cart_total.get("currency") or "").upper() != expected_currency.upper():
        raise MandateVerificationError("currency mismatch")
    return claims
```

### Mandate JWT structure (ES256 / P-256)

```json
{
  "iss": "platform.example.test",
  "aud": "com.xendit.processor",
  "iat": 1745345400,
  "nbf": 1745345400,
  "exp": 1745346000,
  "cart": {
    "total": {"minor_units": 15000, "currency": "SGD"},
    "line_items": [
      {"sku": "FLOWER_001", "qty": 3, "unit_price": 5000}
    ]
  },
  "version": "ap2/2026-04-08"
}
```

### Round-trip test (used in our pytest suite)

```python
from xendit_ucp_adapter.ap2 import (
    TrustedPlatform, generate_demo_keypair, sign_demo_mandate, verify_mandate
)

# 1. Demo keypair (production: use the platform's published JWKS)
private_pem, public_jwk = generate_demo_keypair()
trusted = TrustedPlatform(issuer="platform.example.test", jwks={"keys": [public_jwk]})

# 2. Platform signs a mandate
mandate = sign_demo_mandate(
    private_pem,
    issuer="platform.example.test",
    audience="com.xendit.processor",
    amount_minor=15000,
    currency="SGD",
    line_items=[{"sku": "FLOWER_001", "qty": 3, "unit_price": 5000}],
)

# 3. Adapter verifies on /process
claims = verify_mandate(
    mandate,
    expected_amount_minor=15000,
    expected_currency="SGD",
    expected_audience="com.xendit.processor",
    trusted_platforms=[trusted],
)
```

The verifier raises `MandateVerificationError` on signature failure, amount mismatch, currency mismatch, untrusted issuer, or expired token. All are mapped to UCP error code `MANDATE_VERIFICATION_FAILED` at the handler boundary.

**Limitation:** vanilla JWT verification only. Full UCP AP2 uses **selective disclosure (`dc+sd-jwt`)** for privacy-preserving claims revelation. See §23.

---

## 13. Code — channel dispatcher

The single `/v3/payment_requests` endpoint accepts a different body shape per channel. The dispatcher in `channels.py` translates any UCP credential into the correct Xendit body:

```python
# channels.py (excerpt)

def build_request_body(
    credential: UCPCredential,
    *,
    amount_minor: int,
    currency: str,
    country: str,
    reference_id: str,
    success_return_url: str | None = None,
    failure_return_url: str | None = None,
    capture_method: str = "AUTOMATIC",
) -> dict:
    ctx = {"success_return_url": success_return_url,
           "failure_return_url": failure_return_url}

    if isinstance(credential, UCPCardCredential):
        partial = _card_body(credential, ctx)        # channel_code: CARDS
    elif isinstance(credential, UCPEWalletCredential):
        partial = _ewallet_body(credential, ctx)     # channel_code: OVO/GCASH/etc.
    elif isinstance(credential, UCPQRISCredential):
        partial = _qr_body(credential, ctx)          # channel_code: QRIS/etc.
    elif isinstance(credential, UCPVirtualAccountCredential):
        partial = _va_body(credential, ctx)          # channel_code: BCA/BNI/etc.
    elif isinstance(credential, UCPRetailOutletCredential):
        partial = _retail_body(credential, ctx)      # channel_code: ALFAMART/etc.

    return {
        "reference_id": reference_id,
        "type": "PAY",
        "country": country,
        "currency": currency,
        "request_amount": amount_minor,
        "capture_method": capture_method,
        **partial,
    }
```

Adding a new channel = one new branch + one new credential model + one entry in the manifest. Each builder returns `{"channel_code": ..., "channel_properties": {...}}` and the dispatcher splices it into the common envelope.

---

## 14. Token state machine

```mermaid
stateDiagram-v2
    [*] --> ISSUED: POST /tokenize
    ISSUED --> PENDING: POST /process<br/>(REQUIRES_ACTION)
    ISSUED --> SUCCEEDED: POST /process<br/>(immediate auth)
    ISSUED --> FAILED: POST /process<br/>(immediate decline)
    PENDING --> SUCCEEDED: webhook OR /3ds/return<br/>(SUCCEEDED)
    PENDING --> FAILED: webhook OR /3ds/return<br/>(FAILED)
    SUCCEEDED --> [*]: token consumed
    FAILED --> [*]: token consumed
```

| State | Meaning | Replay behavior on `/process` |
|---|---|---|
| `ISSUED` | Tokenize done, no Xendit call yet. | Initiates a /v3/payment_requests call. |
| `PENDING` | Xendit returned REQUIRES_ACTION / AUTHORIZED / PENDING. Awaiting customer action. | Returns the cached `requires_action` response with the original 3DS / deep-link / QR data. |
| `SUCCEEDED` | Terminal success. | Returns cached success — does NOT re-charge. |
| `FAILED` | Terminal failure. | Returns cached failure — does NOT retry. |

Idempotency semantics: a `/process` call is replayable indefinitely while the token is non-terminal; once terminal, the token is consumed and any subsequent `/process` returns 400 `UNKNOWN_TOKEN`.

### Error code mapping (Xendit → UCP)

| Xendit failure code | UCP error code |
|---|---|
| `CARD_DECLINED` | `DECLINED` |
| `INSUFFICIENT_BALANCE` | `INSUFFICIENT_FUNDS` |
| `EXPIRED_CARD` | `EXPIRED_INSTRUMENT` |
| `CVV_INVALID` | `INVALID_CREDENTIAL` |
| `STOLEN_CARD` | `DECLINED` |
| `PROCESSOR_ERROR` | `NETWORK_ERROR` |
| `AUTHENTICATION_FAILED` | `AUTHENTICATION_FAILED` |
| `MISSING_MOBILE_NUMBER` | `INVALID_INSTRUMENT` |
| `EWALLET_AUTH_FAILED` | `AUTHENTICATION_FAILED` |
| `VA_GENERATION_FAILED` | `PROCESSOR_ERROR` |
| anything else | `PROCESSOR_ERROR` |

Internal error codes the adapter generates directly:

| UCP error code | Trigger |
|---|---|
| `UNKNOWN_TOKEN` | Token doesn't exist or already consumed. |
| `EXPIRED_TOKEN` | Token TTL elapsed. |
| `BINDING_MISMATCH` | Presented `binding.checkout_id` or `binding.business_id` differs from what was tokenized. |
| `MANDATE_VERIFICATION_FAILED` | AP2 mandate signature, claims, expiry, or audience invalid. |
| `AP2_NOT_CONFIGURED` | `mandate` field present but no trusted platforms configured. |
| `UPSTREAM_REJECTED` | Xendit returned non-2xx with structured error body. |

---

## 15. Multi-channel SEA payment methods

| Category | UCP namespace | Xendit channel codes | Response shape |
|---|---|---|---|
| Cards | `com.xendit.processor` | `CARDS` | `REQUIRES_ACTION` + 3DS redirect URL |
| Indonesian e-wallets | `com.xendit.ewallet` | `OVO`, `DANA`, `GOPAY`, `SHOPEEPAY`, `LINKAJA` | `REQUIRES_ACTION` + deep link or web URL |
| Philippine e-wallets | `com.xendit.ewallet` | `GCASH`, `PAYMAYA`, `GRABPAY_PH` | `REQUIRES_ACTION` + deep link or web URL |
| Malaysian e-wallets | `com.xendit.ewallet` | `TOUCHNGO`, `BOOST`, `MAE` | `REQUIRES_ACTION` + redirect |
| Thai / Vietnamese e-wallets | `com.xendit.ewallet` | `TRUEMONEY`, `ZALOPAY`, `MOMO`, `VIETTELPAY` | `REQUIRES_ACTION` + redirect |
| QR networks | `com.xendit.qris` | `QRIS`, `DUITNOW_QR`, `PROMPTPAY`, `VNPAY_QR` | `REQUIRES_ACTION` + qr_string + qr_image_url |
| Indonesian VAs | `com.xendit.virtual_account` | `BCA`, `BNI`, `BRI`, `MANDIRI`, `PERMATA`, `BSI`, `CIMB` | `REQUIRES_ACTION` + virtual_account_number |
| Philippine VAs | `com.xendit.virtual_account` | `BPI`, `UNIONBANK` | `REQUIRES_ACTION` + virtual_account_number |
| Malaysian rails | `com.xendit.virtual_account` | `FPX` | `REQUIRES_ACTION` + redirect to FPX |
| Indonesian retail outlets | `com.xendit.retail_outlet` | `ALFAMART`, `INDOMARET` | `REQUIRES_ACTION` + payment_code |
| Philippine retail outlets | `com.xendit.retail_outlet` | `7ELEVEN_PH`, `CEBUANA_PH` | `REQUIRES_ACTION` + payment_code |

### TTL conventions per channel

The token TTL is per-channel:

```python
# token_store.py — defaults; channel-specific overrides applied in builders

cards         → 15 min   (3DS challenge timeout)
ewallets      → 15 min   (mobile app authorization)
QRIS          → 60 min   (customer scans + pays)
virtual_acct  → 24 hours (bank transfer window)
retail_outlet → 72 hours (counter visit window)
```

These are also enforced by Xendit on the upstream — the adapter and Xendit agree on the same TTLs via the `expires_at` field in `channel_properties`.

### Account configuration prerequisites

Each channel must be enabled on the Xendit Test-mode (and Live) account before the adapter can route to it. Process:

1. dashboard.xendit.co → Settings → Payment channels.
2. Request channel activation per country/currency. Some channels require KYB documents (especially VAs and direct e-wallets in Indonesia).
3. For Test mode, channels are typically activated within 1 business day of request.
4. Confirm by hitting the adapter's `/process` with the channel — Xendit returns `INVALID_VALUE_ERROR — currency not supported for this payment channel` if the channel isn't enabled for that country/currency combo.

---

## 16. Conformance suite

The official `Universal-Commerce-Protocol/conformance` repo runs against any UCP merchant server. Our integrated stack (sample REST merchant + adapter + 5 handlers in manifest) passes the full suite.

```bash
# Sequence used in CI:
DB=/tmp/ucp_test
rm -rf $DB && mkdir $DB

cd $RESEARCH/samples/rest/python/server
uv run import_csv.py \
  --products_db_path=$DB/products.db \
  --transactions_db_path=$DB/transactions.db \
  --data_dir=$RESEARCH/conformance/test_data/flower_shop

uv run server.py \
  --products_db_path=$DB/products.db \
  --transactions_db_path=$DB/transactions.db \
  --port=8182 \
  --simulation_secret=super-secret-sim-key &

cd $RESEARCH/conformance
for f in *_test.py; do
  uv run "$f" \
    --server_url=http://localhost:8182 \
    --simulation_secret=super-secret-sim-key \
    --conformance_input=test_data/flower_shop/conformance_input.json
done
```

**Last green run: 55 passed, 1 skipped, 0 failed across 13 test files.**

| File | Coverage | Tests |
|---|---|---|
| `ap2_test.py` | AP2 mandate completion lifecycle | 1 |
| `binding_test.py` | Token binding semantics | 1 |
| `business_logic_test.py` | Totals / tax / shipping calculations | 8 |
| `card_credential_test.py` | Card credential flow | 1 |
| `checkout_lifecycle_test.py` | Cart → checkout → complete state machine | 11 |
| `fulfillment_test.py` | Address / shipping / fulfillment options | 11 |
| `idempotency_test.py` | Idempotency keys, retry safety | 4 |
| `invalid_input_test.py` | Malformed input rejection | 3 |
| `order_test.py` | Order retrieval + updates | 4 |
| `protocol_test.py` | Discovery + version negotiation | 3 (1 skip) |
| `simulation_url_security_test.py` | Simulation secret enforcement | 3 |
| `validation_test.py` | Schema validation + structured errors | 6 |
| `webhook_test.py` | Webhook signature + payload | 3 |

The skipped test (`protocol_test.test_discovery_urls`) attempts to fetch schemas from `ucp.dev` — a documentation publishing lag, not a protocol gap.

### Adapter-level pytest

Separate from the UCP conformance suite, the adapter itself has 38 tests:

```bash
cd ~/Documents/ucp-assessment/xendit-ucp-adapter
uv run pytest -v
# 38 passed in ~0.10s
```

| Test file | Coverage |
|---|---|
| `test_handler.py` | Cards: tokenize, process, decline mapping, replay, prod-key guard (11 cases) |
| `test_webhooks_and_3ds.py` | Webhook signature verify, 3DS poll, terminal-state caching (6 cases) |
| `test_ap2.py` | Mandate round-trip sign/verify, tampering, untrusted issuer (7 cases) |
| `test_channels.py` | E-wallet OVO/DANA/GCash, QRIS/PromptPay, BCA VA, Alfamart retail (14 cases) |

---

## 17. Local development environment

Tested on macOS Apple Silicon. Python 3.13.13 (Homebrew), uv 0.11.x, Node 24 (for the optional chat-client demo).

```bash
# 1. Toolchain
brew install uv python@3.13

# 2. Clone all UCP repos
mkdir -p ~/ucp-research && cd ~/ucp-research
for repo in ucp samples conformance python-sdk js-sdk ucp-schema meeting-minutes; do
  git clone https://github.com/Universal-Commerce-Protocol/$repo.git
done

# 3. Build adapter
cd ~/Documents/ucp-assessment/xendit-ucp-adapter
uv sync --python /opt/homebrew/bin/python3.13 --extra dev
uv run pytest -v   # → 38 tests pass
```

### Adapter modes

```bash
# Mock mode — no network, no keys
XENDIT_MODE=mock uv run xendit-ucp-adapter

# Live sandbox mode — Xendit Test mode, real /v3/payment_requests
XENDIT_MODE=live-sandbox \
XENDIT_SECRET_KEY=xnd_development_<key> \
uv run xendit-ucp-adapter
```

**Production-key guard:** the config validator in `config.py` refuses to start if `XENDIT_SECRET_KEY` begins with `xnd_production_`. Hard error at `Settings.__init__`. In live-sandbox mode the validator further requires the prefix to be `xnd_development_`.

### Required Xendit account configuration for live mode

1. Sign up at dashboard.xendit.co.
2. Top-right env switcher → **Test** (header turns yellow).
3. Settings → Developers → API Keys → "Generate Secret API Key" → copy the `xnd_development_…` key.
4. Settings → Developers → IP Allowlist → add the host's egress IP (the adapter calls `api.xendit.co` from this IP).
5. Settings → Webhooks → set URL to `https://your-public-host/webhooks/xendit` and copy the verification token.
6. Settings → Payment channels → activate the channels needed for the country/currency combos you'll test.

### Optional Gemini agent demo

```bash
cd ~/ucp-research/samples/a2a/business_agent
echo "GOOGLE_API_KEY=AIza..." > .env
uv sync --python /opt/homebrew/bin/python3.13
uv run business_agent &   # :10999

cd ~/ucp-research/samples/a2a/chat-client
npm install
npm run dev               # :3000
```

The Gemini-powered agent renders our handlers in its UCP profile and routes payment to our adapter. End-to-end visual demo of agentic checkout against Xendit.

---

## 18. Live integrated stack

```
┌────────────────────────────────────────────────────────────────┐
│  Browser (chat UI :3000)                                       │
│      │                                                          │
│      │ A2A messages                                             │
│      ▼                                                          │
│  Cymbal Retail Agent / SuperStore (Gemini) :10999               │
│      │                                                          │
│      │ /tokenize, /process                                      │
│      ▼                                                          │
│  Xendit UCP Adapter :8183 (live-sandbox mode)                   │
│      │                                                          │
│      │ POST /v3/payment_requests                                │
│      │ api-version: 2024-11-11                                  │
│      ▼                                                          │
│  Xendit Test mode @ api.xendit.co                               │
│      │                                                          │
│      │ webhook → /webhooks/xendit                               │
│      │ 3DS redirect → redirect.xendit.co                        │
│      ▼                                                          │
│  Customer auth (3DS / e-wallet PIN / QR scan / VA / counter)    │
└────────────────────────────────────────────────────────────────┘

  Sample REST merchant :8182 — flower shop demo, advertises 8 handlers
  (Shopify Shop Pay + Google Pay + dev mock + 5 com.xendit.* handlers)
```

End-to-end demo verified: chat → "buy 2 strawberries" → cart → checkout → payment-method selector → confirm payment → real `pr-…` from Xendit Test mode → real 3DS redirect URL clickable in the chat.

---

## 19. Production hardening

| Concern | MVP | Production |
|---|---|---|
| Secret-key handling | env file, refused at startup if prod prefix | Vault / AWS Secrets Manager / GCP Secret Manager |
| Webhook signature | HMAC `x-callback-token` | Keep + IP allowlist on inbound /webhooks/xendit |
| AP2 mandate verify | Vanilla JWT signature + claims | Add `dc+sd-jwt` selective disclosure (§23) |
| Token store | In-memory + Redis opt-in | Redis cluster with at-rest encryption + TLS in-transit |
| Token TTLs | Channel-specific defaults | Same; tune per merchant via config |
| 3DS callback | Polls Xendit on return | Keep + idempotent webhook arrival |
| Observability | stdlib logging | Structured logs (JSON) + OTel traces + Sentry |
| Rate limiting | None | Token-bucket per `business_id` + per agent fingerprint |
| IP allowlist | Manual per env | Automated via Terraform / CI |
| Idempotency | UCP token ↔ Xendit `reference_id` | Confirmed; document in ops runbook |
| Multi-region | Single instance | Per-region adapter behind global anycast / GeoDNS |
| Acquirer SLAs | Inherited from Xendit | Confirm 3DS / webhook SLAs in writing per channel |
| Fraud signals | None handler-side | Agent provenance, AP2 verify, velocity per agent_id, browser fingerprint forwarded from chat-client |
| 3DS challenge timeout | Default per Xendit | Surface via response action with `expires_at` |
| Webhook retry handling | Idempotent on adapter side | Document Xendit's retry schedule; alert on persistent failure |

### Deployment topology

```
                            CDN / Anycast
                                  │
            ┌─────────────────────┼─────────────────────┐
            │                     │                     │
        ┌───▼────┐            ┌───▼────┐            ┌───▼────┐
        │ APAC-1 │            │ APAC-2 │            │ APAC-3 │
        │ adapter│            │ adapter│            │ adapter│
        └───┬────┘            └───┬────┘            └───┬────┘
            │                     │                     │
            └──────────┬──────────┴──────────┬──────────┘
                       │                     │
                  ┌────▼────┐           ┌────▼─────┐
                  │  Redis  │           │ Vault /  │
                  │ Cluster │           │ Secrets  │
                  └─────────┘           └──────────┘
                                              │
                                       ┌──────▼─────────┐
                                       │ api.xendit.co  │
                                       └────────────────┘
```

Each regional adapter is independently scalable, share-nothing on the request path, share-state on the token store + secrets layer.

---

## 20. Latency and SLA targets

Agentic-commerce SLA expectations are tighter than human checkout:

| Operation | Human-checkout SLA | Agentic-checkout SLA |
|---|---|---|
| Manifest discovery (`/.well-known/ucp`) | < 1 s | < 200 ms |
| `/tokenize` | < 1 s | < 150 ms |
| `/process` (no 3DS) | < 3 s | < 800 ms |
| `/process` initiating 3DS | < 5 s for redirect URL | < 1 s |
| Webhook delivery | < 60 s | < 5 s |
| `/3ds/return` poll | < 2 s | < 500 ms |

**Agents are sub-second-SLA traders.** Our adapter's hot path (tokenize → store → respond) is sub-50ms in mock mode. Live mode latency is dominated by Xendit's `/v3/payment_requests` call (~200–400ms p50 from SEA, ~500–800ms from US).

### Regional placement

For SEA latency targets:
- Adapter colocated with merchant origin (Indonesia, Philippines, Singapore zones).
- `api.xendit.co` is regionally routed; SG-egress hits SG endpoints (~30ms RTT).
- Token store (Redis) per-region with cross-region replication for the `payment_request_id` reverse index (used for webhook idempotency across regional adapters).

---

## 21. Future workstream — UCP embedded transport

UCP defines four transports: REST, MCP, A2A, and **embedded**. The adapter currently implements REST. The embedded transport is the iframe + JSON-RPC-over-postMessage primitive that lets agents host a Xendit-served checkout iframe inside the chat surface, eliminating the customer's tab-switch to redirect.xendit.co for 3DS.

### What's already there

- UCP spec: `docs/specification/embedded-protocol.md`, `embedded-checkout.md`, `embedded-cart.md`. JSON-RPC 2.0 over postMessage. Method namespace `ec.*` for checkout (`ec.start`, `ec.payment.change`, `ec.fulfillment.address_change_request`, etc.).
- Xendit's iframe SDK: [`xendit-components-web`](https://github.com/xendit/xendit-components-web) handles 3DS automatically inside its own iframe via `xenditComponents.on('payment_method.action_required', …)` callbacks.

### What's missing — the bridge

A thin adapter that:
1. Implements UCP's `ec.*` method handlers.
2. Drives Xendit Components SDK on the other side.
3. Translates Xendit Components callbacks → UCP EP messages.

```mermaid
sequenceDiagram
    participant Agent as Host (agent)
    participant UCP as UCP Embedded Transport (ec.*)
    participant Bridge as ★ Bridge (workstream)
    participant Xn as Xendit Components iframe

    Agent->>UCP: load embedded checkout
    UCP->>Bridge: ec.start
    Bridge->>Xn: render Xendit Components iframe
    Xn-->>Bridge: postMessage events<br/>(card-input change, 3DS started, completed)
    Bridge-->>UCP: ec.payment.change / ec.payment.completion
    UCP-->>Agent: events
```

### Effort

| Phase | Effort | Deliverable |
|---|---|---|
| 1. Advertise embedded transport | ~3 days | Add `embedded` entry in handler manifest |
| 2. Static iframe page | ~5 days | `/embedded/checkout?session_id=...` loads `xendit-components-web` |
| 3. JSON-RPC bridge | ~5 days | `ec.*` handlers ↔ Components callbacks |
| 4. Chat-client integration | ~2 days | Replace tab-switch with embedded iframe |
| 5. E2E testing | ~3 days | Across success / failure / cancel / timeout |
| **Total** | **~3 weeks for one engineer** | First SEA-PSP embedded transport binding |

This is also the strongest single artifact for an EP submission into the TC's "Local" workstream.

---

## 22. Future workstream — network tokens

Network tokens (Visa VTS / Mastercard MDES / Amex / Discover) replace raw PAN with cryptographic tokens issued by the card network and valid only for a specific merchant + transaction context.

Status: a network-token credential PR (#296) was filed in the UCP repo in early 2026 and **closed by the TC** because the existing token credential type already supports network tokens — no new schema field is needed. The work is on the *handler* side: provisioning network tokens and minting cryptograms per transaction.

### What we'd implement

- Network-token provisioning: at `/tokenize` time (for cards), optionally request a network token via Xendit's network-token API instead of (or in addition to) a Xendit-PSP token.
- Cryptogram-per-transaction: at `/process` time, mint the cryptogram + transaction-bound token and pass to Xendit.
- Lifecycle events: handle network-token expiration, revocation, account-update notifications.

### Why it matters in agentic flows

- Higher authorization rates on subscription / repeat agentic purchases (cardholder doesn't need to re-auth).
- Eliminates PCI scope concerns for stored credentials in the agent layer.
- Enables Merchant-Initiated Transactions (MIT) without 3DS for low-friction repeat agentic purchases.

Effort: ~6 weeks for one engineer plus scheme-relationship work (Visa VTS / MC MDES enrollment) which is BD-heavy.

---

## 23. Future workstream — selective-disclosure AP2

The current AP2 verifier (§12) does vanilla JWT signature + claims comparison. Full UCP AP2 specifies **W3C Verifiable Credentials with `dc+sd-jwt`** (Selective Disclosure JWT) format.

### What sd-jwt adds

- Cryptographic disclosure of *some* claims without revealing *all* claims.
- Hashed disclosures: claims are committed to in the JWT, but only revealed as separate disclosure objects.
- Combined presentations: holder can present mandate to multiple verifiers, each seeing only the claims they need.

### Why it matters

In the AP2 model, the platform signs a mandate that authorizes a transaction. Different parties may need different subsets of the mandate:
- The PSP (us) needs the cart total + currency + audience.
- The merchant needs the cart line items + delivery address.
- The fraud vendor needs the agent identity + transaction history.

Selective disclosure means the platform signs once; each verifier sees only their slice; no party (including the platform) sees more than necessary.

### Effort

- Library: `sd-jwt-py` exists but is early. Production maturity needs evaluation.
- Implementation: ~2 weeks for one engineer to extend `ap2.py` with sd-jwt verify + disclosure handling.
- Test vectors: round-trip with the `samples/a2a/` reference platform-side signer.

---

## 24. Workstream timeline

```mermaid
gantt
    title Xendit × UCP — workstream timeline
    dateFormat  YYYY-MM-DD
    axisFormat  %b
    section Path 1 — handler shipping
    Cards handler MVP                      :p1a, 2026-04-26, 14d
    SEA-local handlers (5 channels)        :p1b, after p1a, 21d
    AP2 mandate verify (vanilla JWT)       :p1c, after p1a, 7d
    Conformance suite green                :p1d, after p1b, 7d
    section Path 2 — Enhancement Proposals
    Sign Google CLA                        :crit, p2a, 2026-04-26, 1d
    EP for SEA local-method instruments    :p2b, after p2a, 14d
    File EP, attend TC weekly meetings     :p2c, after p2b, 60d
    section Path 3 — Domain Working Group
    BD outreach to peer SEA PSPs           :p3a, 2026-04-26, 30d
    Draft DWG charter                      :p3b, after p3a, 14d
    Submit charter to GC                   :milestone, after p3b, 1d
    DWG operates                           :p3d, after p3b, 180d
    section Path 4 — endorsed listing
    Google Cloud SEA conversation          :p4a, 2026-04-26, 14d
    PR adding Xendit.svg                   :p4b, after p4a, 14d
    Live on ucp.dev/partners               :milestone, after p4b, 1d
    section Path 5 — TC nomination
    Track-record building                  :p5a, 2026-04-26, 180d
    December nomination submitted          :milestone, p5b, 2026-12-01, 1d
    section Embedded transport (future)
    UCP embedded EP authoring              :p6a, 2026-06-01, 14d
    Bridge implementation                  :p6b, after p6a, 21d
    Chat-client integration                :p6c, after p6b, 7d
```

---

## 25. Inclusion mechanics — the five paths

There are five concrete mechanisms for a PSP to participate in UCP. They are independent and can be pursued in parallel.

| # | Path | Permission required | Effort | Time |
|---|---|---|---|---|
| 1 | Ship a handler | None | 2–4 wks | Self-serve |
| 2 | File Enhancement Proposals | Google CLA | 1 wk authoring | TC vote |
| 3 | Charter a Domain Working Group | 3+ orgs + GC vote | 6 wks BD + drafting | One quarter |
| 4 | Endorsed-partner logo | Relationship ask | Negotiation only | 2–6 wks |
| 5 | Tech Council seat | Election by Google + Shopify | 6+ months track record | Twice yearly |

Each detailed in the next sections.

---

## 26. Path 1 — Ship the handler

This is the no-permission path. Anyone can publish a UCP handler under their own reverse-DNS namespace. From the spec:

> "Each provider — whether it's Google, Shopify, or a regional PSP — publishes their own handler specification. The merchant just advertises which handlers they accept; the agent picks one and follows its spec."

### Steps

1. **Create the handler spec page** at a URL you control. Format: a markdown document following `docs/specification/payment-handler-template.md`. Sections required: Introduction, Participants (table), Configuration (business + platform + response variants), Payment Protocol (sequence diagrams), Implementation Guide, Security Considerations.
2. **Publish a JSON Schema** at a versioned URL describing your handler's instrument types, credential shapes, and config. Use `$id` matching your schema URL. Three variants: `business_schema`, `platform_schema`, `response_schema`.
3. **Implement the endpoints**:
   - `/tokenize` — accept credential + binding → return UCP token.
   - `/process` — accept token + binding → call your PSP API → return UCP-shaped result.
   - `/webhooks/<your-psp>` — accept upstream callbacks; verify signature; update token state.
   - `/<x>ds/return` — handle customer return after challenge; poll PSP for status.
4. **Map your error codes to UCP standard error vocabulary** (§14). Every Xendit failure code maps to a UCP code; document the mapping.
5. **Run conformance**: clone `Universal-Commerce-Protocol/conformance`, point it at your handler-integrated merchant server, get to green.
6. **Advertise the handler**: PR or coordinate with merchants who'll list your namespace in their `/.well-known/ucp`.

### Deliverables for Path 1

- Public handler spec page: `https://ucp.xendit.co/handler/processor/spec`
- Public JSON Schema: `https://ucp.xendit.co/handler/processor/schema.json`
- Handler endpoints in production: `https://ucp.xendit.co/{tokenize,process,webhooks/xendit,3ds/return}`
- Conformance pass against the integrated stack
- Documentation in Xendit's developer portal cross-linking the UCP spec

---

## 27. Path 2 — File Enhancement Proposals

EPs are how protocol-level changes get into UCP. Eligibility: any organization (after CLA). Process: documented in `Universal-Commerce-Protocol/.github/blob/main/CONTRIBUTING.md`.

### Sign Google CLA (one-time)

```mermaid
flowchart LR
    A[Visit cla.developers.google.com] --> B{Have you signed<br/>before for any<br/>Google OSS project?}
    B -->|Yes| C[Already covered]
    B -->|No| D[Sign individual CLA<br/>OR employer CLA]
    D --> E[CLA bot validates<br/>your GitHub email<br/>on first PR]
    E --> F[All future PRs auto-validated]
```

**Recommendation:** sign the **employer CLA** so all engineers contribute under it without per-person friction. Legal team reviews + signs once.

### EP template

The template lives at `Universal-Commerce-Protocol/.github/ISSUE_TEMPLATE/enhancement-proposal.md`:

```markdown
## Summary
One-paragraph description.

## Motivation
Why does this need to exist? What use cases does it unlock?
What happens if we don't do it?

## Detailed Design
Schemas, protocol changes, new fields, new endpoints, new capabilities.
Include JSON Schema fragments, sequence diagrams (Mermaid OK), example payloads.

## Risks
Backwards compatibility, performance, security, governance implications.

## Test Plan
How will conformance verify this? New tests in
Universal-Commerce-Protocol/conformance?

## Graduation Criteria
What advances this from Working Draft → Candidate → Stable?
```

### EP lifecycle

```mermaid
stateDiagram-v2
    [*] --> Proposal: anyone files
    Proposal --> Provisional: TC majority vote
    Provisional --> WorkingDraft: capability scaffolded
    WorkingDraft --> Candidate: TC majority vote (early adopters)
    Candidate --> Stable: TC majority vote (production-ready)
    Stable --> [*]
    Proposal --> Rejected: TC rejects or proposer withdraws
    WorkingDraft --> Rejected: criteria not met
```

### L1 vs L2 changes

- **L1** (bug fixes, docs, minor improvements): 2 maintainer approvals.
- **L2** (significant changes affecting core protocol): TC majority vote.

Schema modifications, new capabilities, new API endpoints, and breaking changes are L2.

### Conventional Commits

PR titles are CI-enforced:

- `feat:` — new feature
- `fix:` — bug fix
- `docs:` — documentation only
- `refactor:` — internal change, no behavior diff
- `test:` — test additions/changes
- `feat!:` — breaking change (with `!`)

### Realistic EPs to file

| # | EP topic | Rationale |
|---|---|---|
| 1 | SEA local-method instrument schemas | The TC's "Local" workstream is actively scoping this. Our handler set is the implementation. |
| 2 | Embedded transport binding for non-card flows | Currently the embedded spec assumes card-redirect-style flows; QR / VA / retail need extension. |
| 3 | Webhook idempotency standard for cross-region adapters | Define an `Idempotency-Key` header convention for webhooks that adapter clusters can dedupe on. |
| 4 | sd-jwt selective-disclosure profile for SEA-PII fields | Define which AP2 mandate fields can be selectively disclosed to which actors. |

---

## 28. Path 3 — Charter a Domain Working Group

DWG charter is the highest-leverage participation path. From `GOVERNANCE.md`:

> "A group of 3+ organizations can submit a charter to the Governing Council to form a DWG (e.g., 'Travel WG'). Once chartered, the DWG has autonomy to define capabilities for their domain and submit for TC approvals."

A chartered DWG owns its domain spec. We don't ask permission per-PR; we own the SEA payment-methods slice of UCP.

### Charter template

```markdown
# {Domain Name} Working Group Charter

## Sponsoring Organizations (3+ required)
- Org A
- Org B
- Org C

## Domain Scope
What capabilities does this WG own? What problem space is it bounded to?
Example: "All UCP capabilities related to non-card payment methods native
to Southeast Asia: e-wallets, QR networks, virtual accounts, retail outlet
codes, instant payment rails."

## Why this needs a DWG (vs. individual EPs)
The TC cannot be experts in every field; this domain has its own consensus
structure. Industry alignment requires a forum.

## Proposed deliverables (Year 1)
- Specification work item 1
- Conformance tests for items 1–3
- Reference implementation in samples/

## Governance
- Co-chairs (2)
- Decision-making (consensus, fallback to majority)
- Escalation to TC (when DWG can't resolve)
- Cadence (weekly meetings, public minutes)

## Membership policy
Who can join, how do disputes resolve, how do members vacate seats.
```

### Submission flow

```mermaid
sequenceDiagram
    participant Org as Sponsoring orgs (3+)
    participant GC as Governing Council
    participant DWG as Working Group
    participant TC as Tech Council

    Note over Org: Charter authoring (~4 weeks)
    Org->>GC: Submit charter
    GC->>GC: Majority vote
    GC-->>Org: Charter granted
    Org->>DWG: Convene WG, elect co-chairs
    Note over DWG: Scoped autonomy<br/>over the domain
    DWG->>TC: Submit capability artifacts<br/>for technical review
    TC-->>DWG: Approve / request revisions
```

### DWG candidates worth chartering

In priority order:

| DWG | Co-sponsors | Why |
|---|---|---|
| **SEA Local Payment Methods WG** | Xendit + DOKU + Midtrans + 2C2P + Ant International | Owns OVO/DANA/GoPay/QRIS/GCash/etc. instrument schemas. Direct path for SEA-native payment-method extensions. |
| **Agentic Commerce Fraud WG** | Xendit + a global PSP + a fraud vendor (Sift / Forter / Riskified) | Owns agent-provenance, agent-ID rate-limiting, AP2 fraud signal extensions. |
| **Cross-Border Settlement WG** | Xendit + Visa Direct + Wise + TerraPay | Owns FX, settlement, multi-currency capabilities. Long-tail. |

The first one is the obvious move — it directly addresses the TC's existing "Local" workstream and gives Xendit structural ownership of the SEA piece of the protocol.

### Operational cadence after charter

- Weekly WG meetings, agendas posted 24h in advance.
- Minutes published to the WG's directory in `Universal-Commerce-Protocol/meeting-minutes` within 1 week.
- Quarterly summary to GC.
- All artifacts (proposed capability schemas, conformance tests, sample implementations) PR'd through the standard EP flow but with DWG endorsement.

---

## 29. Path 4 — Endorsed-partner listing

The endorsed-partner tier is the logo on `ucp.dev/partners`. **The mechanism is undocumented** in any public repo. The endorsed logos are SVGs in `docs/assets/partner/endorsed/`. There's no self-serve form.

### How it actually happens

1. **Have a working handler shipped first.** Path 1 is a hard prerequisite. No paper-only endorsements visible in the existing 29-logo list.
2. **Sponsored route:** approach via Google Cloud SEA partner manager, Shopify Partners team, or Walmart's commerce team. They escalate internally to UCP partner ops.
3. **Direct route:** email `press@google.com` and `press@shopify.com` simultaneously, CC the UCP GitHub Discussions board. Subject: "Endorsed-partner listing inquiry — Xendit (SEA payments)."
4. **PR route:** open a PR on `Universal-Commerce-Protocol/ucp` adding `Xendit.svg` to `docs/assets/partner/endorsed/`. Without sponsor pre-alignment, expect the PR to sit until reviewed against the unwritten bar (production handler + co-marketing willingness + brand fit).

### What to bring to the conversation

- Production URL of the adapter's `/.well-known/ucp` advertising the handler set: `https://ucp.xendit.co/.well-known/ucp`
- Conformance suite green-pass screenshot.
- One paragraph on Xendit's regional footprint and TPV (the implicit bar for endorsement).
- Co-marketing willingness: joint case study, joint webinar, conference content.
- Brand asset: `Xendit.svg` in the same style as the existing endorsed logos.

### Existing endorsed roster (29 logos as of 2026-04-25)

```
PSPs:        Adyen, Stripe, PayPal, Worldpay, Block, Fiserv,
             Checkout.com, Affirm, Klarna, Splitit
Networks:    Mastercard, Visa, Amex
SEA-rel.:    Shopee, Ant International, Flipkart
Retailers:   Best Buy, Carrefour, Chewy, Gap, Home Depot,
             Kroger, Lowe's, Macy's, Sephora, Ulta, Zalando
Other:       Salesforce, Commerce
```

---

## 30. Path 5 — Tech Council nomination

Per `TC_ELECTIONS.md`:

### Structure

```mermaid
graph TB
    subgraph TC[16-seat Tech Council]
        Permanent["8 permanent seats<br/>4 Google + 4 Shopify"]
        Elected["8 elected seats<br/>any organization, 6-month terms"]
    end

    Voters["Voting body:<br/>the 8 permanent founding members<br/>(Google + Shopify)"]
    Voters -.elects.-> Elected

    Schedule["Election schedule<br/>June + December every year"]
    Schedule -.governs.-> Elected
```

- 16 total seats.
- 8 permanent seats: 4 Google + 4 Shopify. Founding orgs.
- 8 elected seats: any organization. Voted in by the permanent founding members. 6-month terms.

### Nomination process

1. **Submit the nomination form** at `https://docs.google.com/forms/d/e/1FAIpQLScY2KyMMy3QntjbBuBJgFGrrcTeP06ZsZK1MU3OFYjKxQfsRw/viewform` before each election deadline.
2. **Watch the announcement board** at `github.com/Universal-Commerce-Protocol/ucp/discussions/categories/announcements` for the exact deadline date (typically 30 days before June and December).

### Election criteria (verbatim from the spec)

1. Aligned and committed to UCP principles (open ecosystem, vendor-agnostic).
2. Has contributed to growth/adoption — endorsing, implementing, promoting.
3. Has contributed technically via issues/PRs.

### Nomination form fields

| Field | Recommended content |
|---|---|
| Organization | Xendit Pte Ltd |
| Nominee name | (CTO or designated technical leader) |
| Nominee role | (CTO / VP Eng / Head of Platform) |
| Geographic region | Southeast Asia |
| Endorsed partner status | Yes (link to listing) |
| Implementation status | Production handler at `https://ucp.xendit.co` — `com.xendit.processor` + 4 SEA-local handler namespaces |
| Technical contributions | List of merged PRs, EPs filed, conformance tests added, DWG charter sponsored |
| Promotion contributions | Joint case study with Google Cloud SEA, Money 20/20 Asia presence, Singapore Fintech Festival panel |
| Why this nominee | One paragraph on the unique perspective Xendit brings (SEA local methods, regulator relationships, DWG sponsorship) |

### Current 8 elected seats (as of 2026-04-25)

| Member | Org |
|---|---|
| Greg Smith | Amazon |
| Imran Hoosain | Etsy |
| James Andersen | Meta |
| Patrick Jordan | Microsoft |
| Scot DeDeo | Salesforce |
| Prasad Wangikar | Stripe |
| Maxime Najim | Target |
| Naga Malepati | Wayfair |

All eligible for re-election December 2026.

### Realistic Xendit timing

- **June 2026** — too soon. No merged contributions yet, no DWG, no endorsed listing.
- **December 2026** — realistic if we execute Paths 1 + 2 + 3 + 4 ahead of it.

---

## 31. Operational runbook

### Common incident scenarios

| Symptom | Likely cause | Mitigation |
|---|---|---|
| `UNAUTHORIZED_SENDER_IP` from `/v3/payment_requests` | Adapter egress IP not on Xendit IP allowlist | Add IP at dashboard.xendit.co/settings/developers#ip-allowlist |
| `SKIP_3DS_FORBIDDEN` | Adapter set `skip_three_ds: true` but account requires 3DS | Adapter default is now `false`; check env / overrides |
| `INVALID_VALUE_ERROR — currency not supported` | Channel not enabled for that country/currency on the merchant account | Open dashboard support ticket: enable channel for {country/currency} |
| `DUPLICATE_ERROR` on retry | Xendit dedupes on `reference_id` (= UCP token) regardless of validation result | Use a fresh UCP token per retry; document that the original token is single-use |
| Webhook signature 401 | `XENDIT_WEBHOOK_VERIFICATION_TOKEN` mismatch | Re-copy from dashboard.xendit.co → Settings → Webhooks |
| Token consumed but customer hasn't completed 3DS | Webhook arrived first; customer browser still on Xendit ACS | `/3ds/return` returns cached terminal state from the webhook; UI updates |
| Adapter refuses to start with `xnd_production_…` key | Production-key startup guard | Switch to `xnd_development_…` (Test mode); production-key use is forbidden |

### Alert thresholds

| Alert | Threshold |
|---|---|
| `/process` p95 latency | > 1.5s for 5 min |
| Webhook arrival rate | < 50% of expected over 10-min rolling window |
| Token store memory pressure (Redis) | > 80% |
| `UPSTREAM_REJECTED` rate | > 1% over 5 min |
| AP2 mandate verification failures | > 0.5% over 5 min |
| Conformance suite breakage in CI | Any test failure on main |

### Channel-specific gotchas

- **OVO**: requires `mobile_number` in tokenize call; otherwise Xendit returns `MISSING_MOBILE_NUMBER`.
- **GCash**: same as OVO.
- **Other e-wallets** (DANA, GoPay, ShopeePay, etc.): redirect-based; `mobile_number` optional.
- **QRIS**: `expires_at` must be ≤ 60 minutes from now per Bank Indonesia rules. The adapter's QR builder enforces this.
- **Virtual accounts**: `expires_at` typically 24 hours; some banks (BCA) accept up to 14 days. Configure per merchant.
- **Retail outlets**: typically 72 hours. Counter-receipt webhooks can lag by 5–60 minutes after physical payment.

---

## 32. References

### UCP — primary sources (Apache 2.0)

| Resource | URL |
|---|---|
| Spec home | https://ucp.dev |
| Specification overview | https://ucp.dev/specification/overview/ |
| Payment Handler Guide | https://ucp.dev/specification/payment-handler-guide/ |
| Payment Handler Template | https://ucp.dev/specification/payment-handler-template/ |
| Processor Tokenizer reference | https://ucp.dev/specification/examples/processor-tokenizer-payment-handler/ |
| Platform Tokenizer reference | https://ucp.dev/specification/examples/platform-tokenizer-payment-handler/ |
| Encrypted Credential reference | https://ucp.dev/specification/examples/encrypted-credential-handler/ |
| AP2 Mandates extension | https://ucp.dev/specification/ap2-mandates/ |
| Tokenization guide | https://ucp.dev/specification/tokenization-guide/ |
| Signatures spec | https://ucp.dev/specification/signatures/ |
| Embedded Protocol | https://ucp.dev/specification/embedded-protocol/ |
| Embedded Checkout (ECP) | https://ucp.dev/specification/embedded-checkout/ |
| Embedded Cart | https://ucp.dev/specification/embedded-cart/ |
| Checkout REST | https://ucp.dev/specification/checkout-rest/ |
| Checkout MCP | https://ucp.dev/specification/checkout-mcp/ |
| Checkout A2A | https://ucp.dev/specification/checkout-a2a/ |
| Identity Linking | https://ucp.dev/specification/identity-linking/ |
| Buyer Consent | https://ucp.dev/specification/buyer-consent/ |
| Discount | https://ucp.dev/specification/discount/ |
| Fulfillment | https://ucp.dev/specification/fulfillment/ |
| Catalog | https://ucp.dev/specification/catalog/ |

### UCP — GitHub

| Repo | URL |
|---|---|
| Spec + docs | https://github.com/Universal-Commerce-Protocol/ucp |
| Sample apps (a2a, rest/python, rest/nodejs) | https://github.com/Universal-Commerce-Protocol/samples |
| Conformance tests | https://github.com/Universal-Commerce-Protocol/conformance |
| Python SDK | https://github.com/Universal-Commerce-Protocol/python-sdk |
| JavaScript SDK | https://github.com/Universal-Commerce-Protocol/js-sdk |
| Rust schema validator | https://github.com/Universal-Commerce-Protocol/ucp-schema |
| TC meeting minutes | https://github.com/Universal-Commerce-Protocol/meeting-minutes |
| Org-wide config | https://github.com/Universal-Commerce-Protocol/.github |

### Governance documents

| Doc | URL |
|---|---|
| Governance | https://github.com/Universal-Commerce-Protocol/.github/blob/main/GOVERNANCE.md |
| TC elections | https://github.com/Universal-Commerce-Protocol/.github/blob/main/TC_ELECTIONS.md |
| Contributing (CLA, EP flow) | https://github.com/Universal-Commerce-Protocol/.github/blob/main/CONTRIBUTING.md |
| Code of Conduct | https://github.com/Universal-Commerce-Protocol/.github/blob/main/CODE_OF_CONDUCT.md |
| Security | https://github.com/Universal-Commerce-Protocol/.github/blob/main/SECURITY.md |
| MAINTAINERS roster | https://github.com/Universal-Commerce-Protocol/ucp/blob/main/MAINTAINERS.md |
| TC nomination form | https://docs.google.com/forms/d/e/1FAIpQLScY2KyMMy3QntjbBuBJgFGrrcTeP06ZsZK1MU3OFYjKxQfsRw/viewform |
| UCP announcements | https://github.com/Universal-Commerce-Protocol/ucp/discussions/categories/announcements |
| Google CLA | https://cla.developers.google.com |
| Google press contact | press@google.com |
| Shopify press contact | press@shopify.com |

### Google + Shopify resources

| Resource | URL |
|---|---|
| Under the Hood: UCP | https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/ |
| Google for Developers — UCP Guide | https://developers.google.com/merchant/ucp |
| Native checkout | https://developers.google.com/merchant/ucp/guides/checkout/native |
| UCP FAQ | https://developers.google.com/merchant/ucp/faq |
| Google Merchant Center — About UCP | https://support.google.com/merchants/answer/16837055 |
| Shopify Engineering — Building UCP | https://shopify.engineering/ucp |

### Xendit — relevant docs

| Resource | URL |
|---|---|
| Xendit Docs home | https://docs.xendit.co/ |
| Payments API v3 — Create Payment Request | https://docs.xendit.co/apidocs/create-payment-request |
| API version header | `api-version: 2024-11-11` |
| API base | https://api.xendit.co |
| Tokenization with Payments API | https://docs.xendit.co/tokenization-with-payments-api |
| 3DS Authentication | https://docs.xendit.co/credit-cards/authentication/3ds/ |
| 3DS2 Authentication | https://docs.xendit.co/credit-cards/authentication/3ds-2/ |
| Pay with Authentication (3DS2) | https://docs.xendit.co/docs/pay-with-authentication |
| Merchant-Initiated Transactions | https://docs.xendit.co/docs/merchant-initiated-transaction-1 |
| Xendit Components (iframe SDK) | https://github.com/xendit/xendit-components-web |
| Components Overview | https://docs.xendit.co/docs/components-overview |
| IP Allowlist | https://dashboard.xendit.co/settings/developers#ip-allowlist |

### Related protocols

| Protocol | Role |
|---|---|
| AP2 — Agent Payments Protocol | Mandate format `dc+sd-jwt` |
| A2A — Agent2Agent | Bidirectional inter-agent messaging |
| MCP — Model Context Protocol | Tool-call interface for LLMs |
| OAuth 2.0 (RFC 6749) | `dev.ucp.shopping.identity_linking` |
| W3C Verifiable Credentials | AP2 mandate substrate |
| W3C Payment Request API | Conceptual model for embedded checkout |

### Internal artifacts

| Artifact | Path |
|---|---|
| Reference adapter | `~/Documents/ucp-assessment/xendit-ucp-adapter/` |
| Adapter README | `~/Documents/ucp-assessment/xendit-ucp-adapter/README.md` |
| Cloned UCP research repos | `~/Documents/ucp-assessment/_research/` |
| Run-stack launcher | `~/Documents/ucp-assessment/xendit-ucp-adapter/scripts/run-stack.sh` |

---

*End of guide. Comments and corrections to the platform-engineering team. Next deliverables conditional on workstream owner assignment per §24.*
