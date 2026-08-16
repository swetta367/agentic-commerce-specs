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

### Render locally

Diagrams render automatically on GitHub. To preview elsewhere, use any Mermaid live
editor (e.g. <https://mermaid.live>) or the VS Code *Markdown Preview Mermaid* extension.

On Sun, Aug 16, 2026 at 5:26 PM Shweta Gupta <shwetagupta4@gmail.com> wrote:
# Welcome to your Lovable project

## Project info

**URL**: https://lovable.dev/projects/REPLACE_WITH_PROJECT_ID

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/REPLACE_WITH_PROJECT_ID) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/REPLACE_WITH_PROJECT_ID) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/features/custom-domain#custom-domain)

On Sun, Aug 16, 2026 at 5:12 PM Shweta Gupta <shwetagupta4@gmail.com> wrote:
# Agentic Commerce — Payment Flows & Sequence Diagrams

A study reference for **agent-initiated payments**: the open **x402** HTTP payment
protocol and the **SD-JWT mandate/delegation** model used for agentic checkout
(cart + payment mandates, immediate vs. autonomous/recurring execution).

All diagrams are [Mermaid](https://mermaid.js.org/) and render directly on GitHub.

> Educational reference built from public specifications. No proprietary content.

## Contents

- [1. x402 — pay-per-request over HTTP 402](#1-x402--pay-per-request-over-http-402)
- [2. Agentic checkout — SD-JWT mandates & delegation](#2-agentic-checkout--sd-jwt-mandates--delegation)
- [3. Immediate purchase flow](#3-immediate-purchase-flow)
- [4. Autonomous / recurring flow](#4-autonomous--recurring-flow)
- [5. Glossary](#5-glossary)

---

## 1. x402 — pay-per-request over HTTP 402

`x402` revives the dormant **HTTP 402 Payment Required** status code so an agent
(or any client) can pay for a resource inline, with no accounts or API keys. Payment
is a **gasless stablecoin transfer** (EIP-3009 `transferWithAuthorization`), verified
and settled by a **facilitator** that submits the transaction on-chain and pays gas.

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

**Key properties**
- **No pre-registration**: the 402 response advertises exactly how to pay.
- **Gasless for the payer**: signs an authorization; the facilitator broadcasts and pays gas.
- **Settlement-agnostic**: scheme/network/asset are negotiable (e.g. USDC on Base).
- **Composable**: any HTTP endpoint can become metered/paid with middleware.

---

## 2. Agentic checkout — SD-JWT mandates & delegation

When an AI agent buys **on a user's behalf**, the hard problem is **authorization**:
proving the agent is acting within limits the human approved. This uses layered
**SD-JWT** (Selective Disclosure JWT) credentials with **key binding** and two
**mandates** — a *cart mandate* and a *payment mandate*.

```mermaid
flowchart TB
    subgraph L1[Layer 1 — Issuer SD-JWT]
        A["Issuer (Network) signs<br/>vct: agentic_user_key<br/>holder key in cnf.jwk<br/>selective-disclosure claims"]
    end
    subgraph L2[Layer 2 — User KB-SD-JWT — bound to Agent]
        B["User device key-binds (aud = agent)<br/>prompt_summary: user intent<br/>+ mandate.cart<br/>+ mandate.payment"]
    end
    subgraph M[Mandates]
        C["mandate.cart<br/>items, subtotal<br/>merchant-signed cartJwt"]
        D["mandate.payment<br/>payee, finalAmount<br/>orderExecutionType<br/>recurrence?, cartHash"]
    end
    A --> B
    B --> C
    B --> D
    C -. cartHash binds .-> D
```

**Why layered**
- **Layer 1** binds the user to a holder key issued by the network — selective
  disclosure means only needed claims (email, wallet, client id) are revealed.
- **Layer 2** is signed by the user's device key and **binds the credential to a
  specific agent** (`aud`), carrying the human's intent (`prompt_summary`) and the
  two mandates.
- **cartHash** cryptographically ties the *payment* mandate to the exact *cart* so
  the agent can't pay for a different basket than the user approved.

---

## 3. Immediate purchase flow

One-time purchase — e.g. *"Purchase tennis balls within $50"* → agent buys a $20 cart.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Agent as AI Agent
    participant Merchant
    participant Wallet as Credential Provider / Wallet
    participant Network as Network (Issuer + Rails)

    User->>Agent: Intent: "Buy tennis balls within $50"
    Note over User,Network: Provisioning (once)
    User->>Network: Request agentic user key
    Network-->>Wallet: Issuer SD-JWT (agentic_user_key, holder key)

    Note over User,Agent: Delegation
    User->>Agent: KB-SD-JWT (aud=agent) + prompt_summary

    Agent->>Merchant: Browse & build cart
    Merchant-->>Agent: cartJwt (merchant-signed): 2×balls = $20
    Agent->>Agent: Create mandate.cart + mandate.payment<br/>(IMMEDIATE, $20, cartHash)

    Agent->>Network: Present delegated SD-JWT + mandates
    Network->>Network: Verify key binding, limits ($20 ≤ $50), cartHash
    Network->>Merchant: Execute payment $20 USD
    Merchant-->>Network: Payment accepted
    Network-->>Agent: Authorization + receipt
    Agent-->>User: Order confirmed ✓
```

---

## 4. Autonomous / recurring flow

Standing mandate — the agent may pay **repeatedly within pre-approved limits**
(e.g. monthly subscription) without a fresh human approval each time.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Agent as AI Agent
    participant Merchant
    participant Network as Network (Issuer + Rails)

    User->>Agent: Standing intent + limits<br/>(e.g. up to $20/month, 12 months)
    User->>Agent: KB-SD-JWT + mandate.payment<br/>recurrence: MONTHLY, count 12

    loop Each cycle (until endDate / count)
        Agent->>Merchant: Confirm this cycle's cart
        Merchant-->>Agent: cartJwt for the cycle
        Agent->>Network: Present mandate + cart (cycle N)
        Network->>Network: Check recurrence window,<br/>per-cycle & cumulative limits
        Network->>Merchant: Execute recurring payment
        Merchant-->>Network: Accepted
        Network-->>Agent: Receipt (cycle N)
    end

    Note over User,Network: User can revoke the mandate at any time
```

**Immediate vs. autonomous**

| Aspect | Immediate | Autonomous / Recurring |
|---|---|---|
| `orderExecutionType` | `IMMEDIATE` | recurring (has `recurrence`) |
| Human approval | Per purchase | Once, up front (standing mandate) |
| Limits | Single amount | Per-cycle + cumulative + time window |
| Revocation | N/A (one-shot) | User revokes mandate any time |

---

## 5. Glossary

- **SD-JWT** — Selective Disclosure JWT; holder reveals only chosen claims.
- **KB-SD-JWT** — Key-Binding SD-JWT; proves the holder controls a key and binds
  the presentation to an audience (`aud`) and nonce.
- **cnf.jwk** — Confirmation key; the holder public key bound into the credential.
- **Mandate** — A signed authorization object. *Cart mandate* = what to buy;
  *payment mandate* = how/how-much/when to pay.
- **cartHash** — Hash binding a payment mandate to a specific cart.
- **x402** — HTTP-native pay-per-request protocol using the 402 status code.
- **Facilitator (x402)** — Service that verifies the signed payment and settles it
  on-chain, paying gas on the payer's behalf.
- **EIP-3009 `transferWithAuthorization`** — Gasless, signature-authorized token
  transfer (used by USDC).

---

### Render / edit locally

These diagrams render automatically on GitHub. To preview locally, use any Mermaid
live editor (e.g. <https://mermaid.live>) or the VS Code *Markdown Preview Mermaid*
extension.
