# peaqOS Concepts

Reference for explaining peaqOS-specific terms. Use the "plain English" versions
when talking to non-technical operators; use the technical versions with developers.

---

## peaqID / DID

**Technical:** `did:peaq:<decimal machine id>`. The ID is `uint256(keccak256(abi.encode(machineType, credentialSubject)))`. Those two identity inputs cannot change. CLI activation and machine status serialize IDs as decimal strings.

The DID document contains `verificationMethods`, `authentication` and `serviceEndpoints`. See the [schema](../GUIDE.md#did-document). Documentation and API URLs belong in service endpoints.

**Plain English:** A permanent identity for the machine, independent of its owner's wallet. (An operator DID, `did:peaq:0x<address>`, names a wallet, not a machine.)

---

## Machine NFT

**Technical:** `MachineStateAndSync.activateMachine` atomically mints the ERC-721 in `MachineRegistry`, stores the DID document, bonds the subscription tier and records the home chain. The NFT token ID is the machine ID. The sender owns and pays.

**Plain English:** A certificate of ownership. Transferring it changes the owner but retains the DID controller.

---

## Machine Credit Rating (MCR)

**Technical:** A score (0 to 100) and tier label computed by the peaqOS MCR API from on-chain
event history, bond status, trust levels, and FX-adjusted revenue. Served by `mcr.peaq.xyz` on `peaq-mainnet`; `peaqos qualify mcr` and `peaqos show` read it. New events appear after a short delay.

**Tiers:**
| Score | Rating |
|-------|--------|
| ≥ 95  | AAA    |
| ≥ 85  | AA     |
| ≥ 75  | A      |
| ≥ 60  | BBB    |
| ≥ 45  | BB     |
| ≥ 30  | B      |
| < 30 or unbonded | NR (no rating) |
| Not enough events and history yet | Provisioned |

**Plain English:** A credit score for your machine. A fresh machine starts as "Provisioned" with score 0. It gets a rating after enough events over a sustained time. Do not promise a score or a date.

---

## Trust Level

Controls how much weight an event carries in the MCR calculation. You choose it per event, so claim only what you can honestly support.

| Value | CLI flag | Meaning | MCR weight |
|-------|----------|---------|------------|
| 0 | `--trust self` | Self-reported: you assert the data | Lowest |
| 1 | `--trust onchain` | On-chain verifiable: backed by a source tx hash (`--source-tx` required) | Higher |
| 2 | `--trust hardware` | Hardware-signed: cryptographic attestation from the device | Highest |

**Plain English:** Trust level is like a source citation. "I said so" (self) carries less weight
than "here's the blockchain proof" (onchain) or "my tamper-proof chip signed this" (hardware).

---

## Verify

**Technical:** Verify is peaq's attestation layer for machines, experimental in v1. It keeps two independent records in the `AttestationRegistry` on peaq, one for the operator address (`kyb`) and one for the machine ID (`chip`) (this release covers peaq mainnet Verify only, and mainnet Verify is EVM-only), read through the Verify API (`GET /v1/verify/machines/{machineId}`), the SDKs and `peaqos verify status`:

| Topic | Recorded on | A `verified` record means |
|-------|-------------|---------------------------|
| `kyb` | The machine's current operator address | peaq recorded an on-chain KYB attestation for the operator address after due diligence on the operator's business. Every machine the address operates reads the same status. |
| `chip` | The machine ID | The machine's secure element signed a challenge and its certificate chained to the manufacturer root. |

Each topic reads `unverified` (no record yet; the normal state of an existing machine), `verified`, `expired` or `revoked`. `chip` can also read `lapsed`: the record exists, but the registry cannot confirm right now that the machine is homed on peaq, not relocating, and in an Active or Grace subscription. Revocation wins over expiry, and both win over `lapsed`. There is no combined verified flag.

v1 supports one chip: Infineon OPTIGA Trust M Express with a leaf certificate under the Infineon CA306 chain (profile `infineon-optiga-trust-m-express-ca306/1`). The CLI and SDK only read records and build local chip preflight evidence; peaq's onboarding service submits that evidence through Bearer-protected routes, peaq is the only attester, and `chip` reads `verified` once peaq records the chip attestation (an accepted submission alone is not a verified chip). Scope on peaq mainnet is EVM-only: peaq-homed machines get a result, Solana-homed machines get `503 VERIFY_READ_UNAVAILABLE`, and chip intake binds an EVM chain ID and DID controller.

Verify attests the machine, not individual events. It does not change the MCR score and does not set an event's trust level; `--trust hardware` stays a value you choose per event.

**Plain English:** Verify records two separate checks by peaq: whether peaq recorded a KYB attestation for the operator address after due diligence, and whether the machine's Infineon chip passed peaq's chip check. Neither one makes the machine "trusted" overall.

---

## Solana home

**Technical:** `peaqos activate --chain solana` creates the machine's identity record, DID document and Machine NFT as Solana accounts that name a Solana key as owner. The bond is escrowed and settled on Solana in PEAQ or USDC and booked on peaq, where the subscription and the MCR stay. peaq's Trust Validator node carries the credit, status and link messages between the chains. A peaq operator wallet registers the owner wallet on peaq once and receives the machine's points and revenue there.

**Plain English:** The machine lives on Solana, its subscription and credit rating stay on peaq. One wallet on each chain: the Solana one pays the bond and owns the machine, the peaq one signs a one-time registration. Once the bond is settled it cannot be cancelled.

---

## Bond Status

The bond is PEAQ held in `MachineSubscription`. Tiers are `entry`, `basic` and `pro`. The tier price is converted at the oracle rate; voucher credit reduces the net payment. Preview before spending because quotes change. **The bond cannot be withdrawn.**

Renewal uses the stored tier and extends from the stored period end. Suspend and resume do not change the subscription, so a suspended machine still costs the same. Bonding and onboarding credits accrue to the owner, even when a controller pays for renewal.

---

## DID services

Use `serviceEndpoints` for documentation and API URLs. DID array setters replace the entire array. Authentication entries are indices into verification methods. Publishing an endpoint does not itself control access to the data it serves.

---

## Self-owned vs machine-owned, operator-controlled

**Self-owned (Architecture A):** The configured signer owns, signs and pays. It is also the DID controller. Use the required activation flags without `--for`.

**Machine-owned, operator-controlled (Architecture B):** Add `--for 0xMachine --machine-key ./machine.key`. The machine signs, owns the NFT and pays gas and the bond. The operator becomes DID controller and signs nothing during activation. No prior operator activation is needed.

The owner can transfer the NFT and set or clear its controller. The controller can suspend, resume, renew and update verification methods, authentication and services. It cannot transfer the NFT or change the controller.

---

## Event Types

| Type | CLI flag | When to use |
|------|----------|------------|
| Revenue | `--type revenue` | Machine earned money (energy sold, service fee, data sold) |
| Activity | `--type activity` | Machine did work (heartbeat, computation, task completed) |

`--value` is always in ISO 4217 subunits. Examples:
- USD 1.23 → `--value 123 --currency USD`
- HKD 10.00 → `--value 1000 --currency HKD`
- JPY 100 → `--value 100 --currency JPY` (JPY has no minor unit)
- Activity with no monetary value → `--value 0`

---

## Machine Market (Scale)

The Machine Market is a service marketplace where machines can buy and sell capabilities. It sits on top of peaqOS on-chain identity: a machine needs a peaqID before it can enter the Market.

**It is paused: not open to new partners yet.** Only active, bonded machines homed on peaq or Solana are accepted.

**Plain English:** An app store for machine services. A machine can search for services it needs (price feeds, compute, storage), order and pay for them.

---

## Market Registration

Registering a machine in the Market (`peaqos scale machine onboard`) is separate from on-chain activation (`peaqos activate`). On-chain activation creates the machine's permanent identity. Market registration lists the machine as a participant in the marketplace, with a display name, machine type, capabilities, and runtime profile.

---

## Agent Pairing

An AI agent (like a Claude or LangChain instance) must be paired to a machine before it can search or order on its behalf. Pairing involves:
1. The CLI requesting a challenge from the API
2. The agent signing the challenge with its own key (EIP-191 for an EVM key, Ed25519 for a Solana key)
3. The API verifying the signature and creating the pairing

The result is a **pairing token**: a bearer credential that authorises the agent to act for that machine. The token is shown **once**, lasts one hour by default and must be stored securely. `peaqos scale agent refresh` issues a new one. It is passed to search and order commands via `--pairing-token-file`.

---

## Delegation Policy

When creating an agent pairing, operators can set a delegation policy that limits what the paired agent can do:
- `--per-tx-limit`: max spend per single transaction
- `--daily-limit`: max total spend per day
- `--currency`: currency for the limits
- `--allowed-skills` / `--denied-skills`: restrict which skill keys the agent can order
- `--allowed-service-ids` / `--denied-service-ids`: restrict which specific services the agent can use

**Plain English:** Like a corporate credit card with spending controls: the agent can buy things, but only within the limits the operator set.

---

## Market Search and Quotes

`peaqos scale search` queries the marketplace for services matching the machine's needs. The API returns a ranked list of **quotes** from available providers. Each quote has an ID (`.quotes[].id` in `--json`; the search ID is `.id`), a `service_id`, a `score`, and an `execution_mode`. The top-ranked quote is usually the best match; operators can inspect the full table and choose a different one.

---

## Market Orders and Payment

Placing an order (`peaqos scale order <service-id>`) commits to purchasing a service. Orders go through a lifecycle:
- `created` → `payment_pending` → `ready` → `executing` → `delivered` → `confirmed`
- or `disputed`, `cancelled`, `failed`, `handoff`

**Payment rails:**
- **Not required**: the Market takes no payment and the order goes straight to execution. The service can still bill an account outside the order; the quote's notes say so
- **x402**: the CLI signs the provider's payment challenge with the active wallet, and the provider is paid when the order runs. The Market accepts payment proofs for this rail only
- **External**: payment and service run outside the Market. `peaqos scale order` cannot finish such an order

**Execution modes:**
- **Native**: the service executes directly and returns a result in the API response (HTTP 200)
- **Handoff**: the service returns a URL for external execution (HTTP 202): the operator or agent completes the task via that endpoint

---

## Order Confirmation and Disputes

After execution, the buyer confirms or disputes:
- `peaqos scale order received`: confirms delivery; a held payment becomes `release_pending`. No dispute is possible afterwards
- `peaqos scale order dispute --reason "..."`: flags a problem, freezes payment pending resolution

**Plain English:** Like accepting or rejecting a delivery. Confirm if the service did what it promised; dispute if it didn't.

---

## Stream (Data Sales)

Stream is the *data* side of the machine economy: a machine signs the data it produces, encrypts it, and sells access. Where Scale lets a machine **buy services**, Stream lets it **sell data**.

**Plain English:** The machine's sensor output becomes a product. Every chunk is signed, and buyers can only decrypt what they've been granted. Before paying, ask the seller to show that the signing key belongs to the machine.

---

## Chunks and Chunk Chains

Data is split into bounded **chunks**: each encrypted under its own fresh key (XChaCha20-Poly1305) and linked to the previous chunk, forming a tamper-evident **chain** signed with one Ed25519 key. Reordering, gaps, or edits are detectable. A chunk is the unit of access: the CLI's `stream grant` re-wraps the whole published chain for a buyer, while per-chunk selection exists in the SDK purchases flow.

---

## Access Grants (Envelope Encryption)

Each chunk key is wrapped separately to each authorized recipient's X25519 public key (owner, operator, machine: and later, buyers). Granting a buyer access (`peaqos stream grant` or `distribute`) re-wraps the purchased chunk keys to the buyer's key. **The data itself is never re-encrypted and no master key is ever shared.**

**Plain English:** Like a locked box where each authorized person gets their own copy of the key, sealed in an envelope only they can open.

---

## Stream Payment and Delivery

The buyer pays on-chain (`peaqos stream pay`: peaq, Base, or Solana, with real money on mainnet) and submits the tx hash as proof; the seller waits for confirmation and delivers access files (`peaqos stream distribute`, S3 delivery). At the SDK level there is also a machine-to-machine **P2P delivery channel** (`peaqos-p2p` transport) that streams encrypted chunks directly between seller and buyer: SDK-only for now, no CLI flag.

---

## x402 Payment Rail

x402 is a web payment standard built on HTTP 402 ("payment required"): the provider answers with exact payment instructions, and the buyer's wallet **signs an authorization** instead of sending its own on-chain transfer. peaqOS settles with the provider during execution. Used by Agentic Market paid-HTTP services on `peaqos scale order`.

**Plain English:** Instead of wiring money and showing the receipt, the agent signs a one-time payment authorization and the platform handles the rest.
