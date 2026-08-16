# x402 — Agentic Pay-per-Request over HTTP 402

A hands-on reference for the open **x402** protocol: how an AI agent (or any HTTP
client) pays for a resource *inline*, with no accounts or API keys, using a
**gasless stablecoin transfer** settled by a facilitator.

All diagrams are [Mermaid](https://mermaid.js.org/) and render directly on GitHub.

> Built from the public x402 specification and my own working test on Base Sepolia.

## Contents

- [1. What x402 is](#1-what-x402-is)
- [2. The payment handshake](#2-the-payment-handshake)
- [3. Inside the X-PAYMENT (EIP-3009 authorization)](#3-inside-the-x-payment-eip-3009-authorization)
- [4. What I built & tested](#4-what-i-built--tested)
- [5. Glossary](#5-glossary)

---

## 1. What x402 is

`x402` revives the dormant **HTTP 402 Payment Required** status code so a client can
pay for a resource in the same request/response cycle. Instead of API keys or
pre-funded accounts, the server responds to an unpaid request with a `402` that
**advertises exactly how to pay**; the client signs a payment authorization and
retries; a **facilitator** verifies it and settles it on-chain (paying gas), then
the server returns the resource.

**Why it matters for agents**
- **No pre-registration** — the 402 response is self-describing.
- **Gasless for the payer** — the client signs; the facilitator broadcasts and pays gas.
- **Machine-native** — any HTTP endpoint becomes metered/payable with middleware.
- **Settlement-agnostic** — scheme / network / asset are negotiable (e.g. USDC on Base).

---

## 2. The payment handshake

```mermaid
sequenceDiagram
    autonumber
    actor Agent as Client / AI Agent
    participant Server as Resource Server
    participant Facilitator as x402 Facilitator
    participant Chain as Blockchain (e.g. Base)

    Agent->>Server: GET /resource
    Server-->>Agent: 402 Payment Required<br/>accepts: {scheme, network, maxAmount, payTo, asset}
    Note over Agent: Build & sign USDC<br/>transferWithAuthorization (EIP-3009, gasless)
    Agent->>Server: GET /resource<br/>X-PAYMENT: <signed payload>
    Server->>Facilitator: POST /verify (payload + requirements)
    Facilitator-->>Server: valid ✓
    Server->>Facilitator: POST /settle
    Facilitator->>Chain: submit transferWithAuthorization (pays gas)
    Chain-->>Facilitator: tx confirmed
    Facilitator-->>Server: settlement receipt (tx hash)
    Server-->>Agent: 200 OK + resource<br/>X-PAYMENT-RESPONSE: <receipt>
```

---

## 3. Inside the X-PAYMENT (EIP-3009 authorization)

The payer never sends a private key or pays gas. It signs an **EIP-3009
`transferWithAuthorization`** message — an off-chain signature that authorizes a
specific USDC transfer, which the facilitator submits on-chain.

```mermaid
flowchart TB
    A["402 accepts:<br/>scheme=exact, network, asset=USDC,<br/>payTo, maxAmountRequired"] --> B
    B["Client builds authorization:<br/>from, to=payTo, value,<br/>validAfter, validBefore, nonce"] --> C
    C["Sign with payer key (EIP-712)"] --> D
    D["X-PAYMENT header:<br/>base64(payload + signature)"] --> E
    E["Facilitator verifies signature,<br/>amount & window, then settles<br/>transferWithAuthorization on-chain"]
```

**Key fields**
- `payTo` — recipient address the server wants paid.
- `maxAmountRequired` / `value` — price of the resource.
- `validAfter` / `validBefore` — time window the authorization is valid.
- `nonce` — one-time value preventing replay.
- Signature — EIP-712 typed-data signature over the authorization.

---

## 4. What I built & tested

I ran a full x402 payment end-to-end on the **Base Sepolia** testnet:

- A small **Express resource server** protected a `GET /weather` route priced at
  `$0.001` using x402 middleware.
- A **client** wrapped `fetch` with x402 payment: on the `402`, it signed the USDC
  authorization and retried automatically.
- The **facilitator** verified and settled the transfer on-chain (paying gas); the
  server then returned the data with an `X-PAYMENT-RESPONSE` receipt.

**Result:** the payer's wallet showed a real `0.001 USDC` debit, the server returned
`HTTP 200` with the resource, and settlement was confirmed on-chain — a complete
agent-initiated, gasless pay-per-request.

```mermaid
sequenceDiagram
    autonumber
    participant Client as fetch (x402 wrapper)
    participant Server as Express + x402 middleware
    participant Facilitator
    participant Base as Base Sepolia

    Client->>Server: GET /weather
    Server-->>Client: 402 (price $0.001 USDC)
    Client->>Server: GET /weather + X-PAYMENT
    Server->>Facilitator: verify + settle
    Facilitator->>Base: transferWithAuthorization
    Base-->>Facilitator: confirmed
    Facilitator-->>Server: receipt
    Server-->>Client: 200 OK + weather data
```

---

## 5. Glossary

- **x402** — HTTP-native pay-per-request protocol using the `402` status code.
- **Facilitator** — Service that verifies the signed payment and settles it on-chain,
  paying gas on the payer's behalf.
- **EIP-3009 `transferWithAuthorization`** — Gasless, signature-authorized token
  transfer used by USDC; the payer signs, a third party broadcasts.
- **EIP-712** — Standard for signing structured/typed data (used for the authorization).
- **X-PAYMENT / X-PAYMENT-RESPONSE** — Request header carrying the signed payment;
  response header carrying the settlement receipt.

---
