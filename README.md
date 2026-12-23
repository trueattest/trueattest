<div align="center">

# 🛡️ TrueAttest

### **Real Apple hardware. Real Secure Enclaves. Real attestations — as an API.**

**The iOS jailbroken device farm that answers what emulators, Corellium, and iDroid never can: genuine SEP-backed App Attest attestations & assertions, served over HTTPS.**

[![Devices Online](https://img.shields.io/badge/📱_Real_iPhones-300%2B-blueviolet?style=for-the-badge)](.)
[![SEP-Powered](https://img.shields.io/badge/🔐_Secure_Enclave-Genuine_Hardware-success?style=for-the-badge)](.)
[![API](https://img.shields.io/badge/⚡_Attestation_API-HTTPS_%2F_WS-informational?style=for-the-badge)](.)
[![iDroid Ready](https://img.shields.io/badge/🤖_iDroid-Compatible-orange?style=for-the-badge)](.)
[![License](https://img.shields.io/badge/📜_SDKs-MIT-lightgrey?style=for-the-badge)](.)
[![Website](https://img.shields.io/badge/🌐_trueattest.mobile-Live-blue?style=for-the-badge)](https://trueattest.mobile)
[![Contact](https://img.shields.io/badge/✉️_hi%40trueattest.mobile-Contact-lightgrey?style=for-the-badge)](mailto:hi@trueattest.mobile)

**[Quickstart](#-quickstart) · [How It Works](#-how-it-works) · [Services](#️-what-we-provide) · [Integrations](#-integrations) · [Pricing](#-pricing) · [FAQ](#-faq) · [Keywords](#-keywords--search-phrases)**

</div>

---

## 📸 The Farm Is Real

<div align="center">
  <img src="assets/trueattest-farm.jpg" alt="TrueAttest — racks of 300+ jailbroken iPhones generating real Secure Enclave attestations" width="95%"/>
  <br/>
  <sub><i>Our racks: 300+ real, jailbroken iPhones. Broken screens welcome — every one has a working Secure Enclave. No emulators. No virtual devices. No shortcuts.</i></sub>
</div>

> 🧠 **Why a photo matters:** every emulator, cloud phone, Corellium instance, and iDroid device *structurally lacks a Secure Enclave Processor (SEP)* — Apple's dedicated crypto chip whose fused keys **cannot be exported or synthesized in software**. If your app demands App Attest, only real Apple silicon can answer. We operate the silicon.

---

## 🚀 What Is TrueAttest?

**App Attest is becoming the anti-bot gate for every high-value app** — gig platforms, banking, sneakers, ticketing, Web3. Apple's trust anchor isn't a software library; it's a **physical chip**. Attestation certificates chain to Apple's own CA, signed by a SEP key fused into the device at the factory.

TrueAttest sells the one thing software-only environments can't produce:

> **🔑 Genuine, Apple-countersigned App Attest keys, attestations, and per-request assertions — generated on our farm of real jailbroken iPhones and relayed to your app, bot, emulator, or CI pipeline in milliseconds.**

- ✅ **Already battle-tested in production** — our own gig-platform automation (Instacart App Attest, Walmart Spark `x-integrity`) is farm-signed through this exact relay today.
- ✅ **No per-app reverse engineering** in the happy path — the farm device runs the *genuine App Store build*, and our agent calls `DCAppAttestService` inside it with your challenge.
- ✅ **Survives every Apple update by construction** — the tokens aren't forged, they're *real*. Each hardening round (fraud metric, launch validation, bundle version) makes genuine-SEP supply more valuable, not less.
- ✅ **Transparent to a fault** — a public farm status page with real device counts, real latency, real enrollment headroom. Gray-market suppliers show you a website; we show you hardware.

---

## 🛠️ What We Provide

### 1️⃣ Attestation-as-a-Service API (the core product)

Three primitives, mirroring `DCAppAttestService`, over HTTPS/WS:

```http
POST /v1/keys           → { key_id }            # generateKey — on a real farm device
POST /v1/attestations   → { attestation_obj }   # attestKey(keyId, clientDataHash)
POST /v1/assertions     → { assertion_obj }     # generateAssertion(keyId, clientDataHash)
GET  /v1/keys/:id       → status, device health, fraud-metric headroom
```

- 🔗 **Sticky `key_id → device` routing** — SEP keys never leave the phone that minted them; your assertions always execute on the right SEP.
- ⚡ **Latency target: p95 < 800 ms** end-to-end for assertions (relay → device → SEP → back).
- 🔐 **Per-tenant API keys**, per-app rate limits, quota & fraud-metric-aware enrollment caps.
- 📊 **Tenant dashboard** — keys, usage, p95/p99 latency, per-app enrollment headroom, device health + public status page.

### 2️⃣ The `attest-shim` (iOS dylib) — App Attest for iDroid, repackaged IPAs & emulators

An open-source, MIT-licensed dylib injected into your (decrypted) app IPA. It swizzles `DCAppAttestService.generateKey / attestKey / generateAssertion` and fulfills them through the TrueAttest API — **no code changes to your app**.

> 🤖 **iDroid community:** this is the missing piece. iDroid fakes `AppleKeyStore` in software — there is no SEP. Your installer already ad-hoc re-signs decrypted IPAs, so "install this attest-enabled IPA" is a *native* workflow. The attestation executes on **our** hardware, so Apple never even sees your duplicated iDroid fingerprint. **→ Full guide: [docs/idroid.md](docs/idroid.md)**

### 3️⃣ Apple ID sign-in (Anisette relay)

The loudest ask in the iDroid world: Apple ID sign-in fails because iDroid can't mint **ADI/anisette device-identity data** (`ADIGetIDMSRouting failed -45059`, `AKAnisetteError -8001/-8004`). Our farm serves genuine anisette data from real Apple hardware — the same technique the SideStore/AltStore ecosystem has proven for years:

```http
POST /v1/anisette → { one-time-password, machine-uid, routing-info, … }
```

### 4️⃣ Decrypted IPA delivery

Farm phone signs in with **your** Apple ID → downloads the genuine App Store build → decrypts → ships the IPA. The same pipeline we run for our own farm, as a service. (App Store downloads stay FairPlay-encrypted; iDroid and repackaging flows need the decrypted form.)

### 5️⃣ SDKs, CLI & prebuilt artifacts

| Artifact | For whom |
|---|---|
| **TypeScript / Python SDKs** (retry, backoff, typed errors, auto-attach interceptors) | PC bots, backend services, CI |
| **`attest-cli`** (`attest create-key --app …`) | Developers, debugging, demos |
| **Prebuilt "attest-enabled IPAs"** of popular apps | iDroid users, non-technical buyers |
| **`attest-agent` (generic Frida agent)** | Self-hosted farm owners — sell/keep your own supply |

---

## ⚙️ How It Works

```
   ┌──────────────────────────── You ────────────────────────────┐
   │  iDroid (shim IPA)   PC bot (SDK)   Emulator   QA/CI        │
   └──────────────────────────┬──────────────────────────────────┘
                              │  HTTPS  /v1/*  (challenge in)
                    ┌─────────▼──────────┐
                    │  TrueAttest API    │  auth · tenants · quotas ·
                    │  gateway + queue   │  sticky key_id→device routing
                    └─────────┬──────────┘
                              │  WebSocket relay
                    ┌─────────▼──────────┐
                    │  Farm relay layer  │  per-device agents · health
                    └─────────┬──────────┘
                              │
              ┌───────────────▼────────────────┐
              │  300+ real jailbroken iPhones  │
              │  genuine App Store builds      │
              │  attest-agent in-process       │
              │  🔐 the SEP does the crypto    │
              └────────────────────────────────┘
                              │  signed attestation / assertion out
```

**Your challenge in → real SEP signature out.** The farm device runs the target app's genuine build; our agent invokes Apple's own `DCAppAttestService` with your `clientDataHash`; the Apple-countersigned object returns to your app over the API. Your server verifies it against Apple exactly as if it came from a user's pocket.

### 🛡️ Fraud-metric-aware by design (WWDC26-proof)

Apple's broker-detection metric watches how many fresh keys a device mints per app over time. We operate comfortably inside it — deliberately:

- 📉 **Conservative enrollment caps:** new keys are rationed per device and app, with free-tier enrollments shedding first.
- ♻️ **Assert, don't enroll:** assertions carry no metric cost — keys are reused for the install lifetime.
- 🧭 **Headroom-aware routing:** new enrollments spread across the fleet with live per-app headroom tracking.
- 🚫 **In-place updates only:** no reinstalls, so no forced fresh key generation.
- 🧪 **Sandbox-first testing:** integration experiments stay off production counters.
- 📏 **Empirical limits:** our caps are tuned against the real data service, not guessed.

---

## 🧩 Integrations

| Environment | How you plug in | Why you needed us |
|---|---|---|
| 🤖 **iDroid (iOS on Android)** | attest-enabled IPA (shim) + anisette relay — **[full guide](docs/idroid.md)** | No SEP, no AppleKeyStore, no ADI — now you have all three |
| 🖥️ **Emulators / Corellium / cloud phones** | HTTPS API via SDK | They run the app but can't attest — no SEP on the host |
| 💻 **PC bots & backend services** | TS/Python SDK, `attest-cli` | No device at all — we are your device |
| 👟 **Sneaker & ticket bots** | per-1k-assertion usage tier | The gray-market "Signature-as-a-Service" model, productized |
| 🪙 **Web3 / airdrop farms** | SDK + per-app key isolation | App Attest / Play Integrity gates on multi-accounting |
| 🛒 **Gig-economy automation** (Instacart, Spark, Flex, DoorDash) | the exact relay we dogfood | Production-proven `x-integrity` / App Attest signing |
| 🧪 **QA & test engineering** | `/v1` from GitHub Actions / CI | Test your own App Attest flow against real SEPs, not mocks |

---

## ⚡ Quickstart

### 🌐 cURL — your first genuine attestation in one call

```bash
# 1. Create a SEP-backed key on a real farm iPhone
curl -X POST https://api.trueattest.mobile/v1/keys \
  -H "Authorization: Bearer $TRUEATTEST_KEY" \
  -H "Content-Type: application/json" \
  -d '{"app": "com.example.targetapp"}'
# → { "key_id": "eOO3T34GdVxb…" }

# 2. Attest it (one-time enrollment — Apple countersigns)
curl -X POST https://api.trueattest.mobile/v1/attestations \
  -H "Authorization: Bearer $TRUEATTEST_KEY" \
  -H "Content-Type: application/json" \
  -d '{"key_id": "eOO3T34GdVxb…", "client_data_hash": "<sha256-of-your-challenge>"}'
# → { "attestation_obj": "o2NmbX10YXBwbGU…" }   ← CBOR, Apple-signed receipt inside

# 3. Assert per request (unlimited, zero fraud-metric cost)
curl -X POST https://api.trueattest.mobile/v1/assertions \
  -H "Authorization: Bearer $TRUEATTEST_KEY" \
  -H "Content-Type: application/json" \
  -d '{"key_id": "eOO3T34GdVxb…", "client_data_hash": "<sha256-of-request-body>"}'
# → { "assertion_obj": "…" }   ← attach as your app's integrity header
```

### 📦 TypeScript

```ts
import { TrueAttest } from "@trueattest/sdk";

const client = new TrueAttest({ apiKey: process.env.TRUEATTEST_KEY });

const { key_id } = await client.keys.create({ app: "com.example.targetapp" });
const attestation = await client.attestations.create({
  keyId: key_id,
  clientDataHash: sha256("your-server-challenge"),
});
const assertion = await client.assertions.create({
  keyId: key_id,
  clientDataHash: sha256(requestBody),
});

await fetch("https://target.example/api/offers", {
  headers: { "x-integrity": assertion.assertion_obj, "key-id": key_id },
});
```

### 🐍 Python

```python
from trueattest import TrueAttest
from hashlib import sha256

client = TrueAttest(api_key=os.environ["TRUEATTEST_KEY"])
key = client.keys.create(app="com.example.targetapp")

attestation = client.attestations.create(
    key_id=key.key_id,
    client_data_hash=sha256(b"your-server-challenge").hexdigest(),
)
assertion = client.assertions.create(
    key_id=key.key_id,
    client_data_hash=sha256(request_body).hexdigest(),
)
# headers={"x-integrity": assertion.assertion_obj, "key-id": key.key_id}
```

### 🤖 iDroid (the attest-enabled IPA path)

> 📖 **Complete walkthrough: [docs/idroid.md](docs/idroid.md)** — the three walls, shim injection, anisette sign-in, IPA pipeline, fraud-metric hygiene, FAQ.

```bash
# 1. Grab the attest-enabled IPA for your app (or shim it yourself)
attest shim inject --ipa ./target-decrypted.ipa --out ./target-attested.ipa

# 2. Install on iDroid — the same ad-hoc re-sign flow you already use
# 3. Apple ID sign-in works too:
attest anisette --device-id <your-id>   # genuine ADI data from real hardware

# 4. Launch. App Attest calls now resolve on real SEPs. Login passes.
```

---

## 🏆 Why Real SEPs Win (the honest comparison)

| Environment | Runs the app | Genuine App Attest | Apple ID sign-in |
|---|---|---|---|
| 📱 **Real iPhone (our farm)** | ✅ | ✅ **SEP in silicon** | ✅ |
| 🖥️ Emulator / Corellium / cloud phone | ✅ | ❌ no SEP | ⚠️ partial |
| 🤖 iDroid (iOS-on-Android) | ✅ | ❌ `AppleKeyStore` faked in software | ❌ no ADI |
| 💻 Bot script on a PC | ❌ | ❌ | ❌ |
| 🪄 **Your env + TrueAttest** | ✅ | ✅ **relayed from real SEPs** | ✅ relayed anisette |

**The moat:** SEP reverse-engineering is mature (xerub's SEP key, Mandt et al. BlackHat 2016, blackbird, the 2020 cache-attack work) — but **fused UID/GID keys cannot be synthesized**. A software SEP is not achievable; real-SEP relaying is the only scalable supply. That's not our opinion, that's the hardware.

---

## 💰 Pricing

| Tier | Price | What you get |
|---|---|---|
| 🆓 **Free** | $0 | 1 keyId, one app, capped free slots per app + **one free Apple ID sign-in** (anisette) — the iDroid growth engine |
| 🚀 **Starter** | ~$49/mo | 5 active keyIds, 2 apps, 5k assertions/mo |
| 💎 **Pro** | ~$199/mo | 25 keyIds, 5 apps, 50k assertions/mo, burst concurrency |
| 📈 **Usage** | per 1k assertions / per key | overage + metered tier for large bot farms |
| 🏢 **Enterprise / QA** | custom | SLAs, dedicated devices, Approov-class stealth tier, CI integration |

*Every tier rides the same real hardware, the same sticky routing, the same fraud-metric discipline.*

---

## ❓ FAQ

**Do emulators or Corellium ever work without you?**
They run the app fine — App Attest is the wall. `DCAppAttestService.isSupported` is false or the attestation chain fails because there's no SEP. Our relay is the missing hardware, not a patch to your app.

**Will Apple detect us?**
Attestations are *genuine* — SEP-signed, Apple-countersigned, chained to Apple's App Attest Root CA. Apple's broker metric watches how often a device mints fresh keys per app, and our controller keeps every device comfortably inside it: conservative enrollment caps, no reinstalls, assert-don't-enroll, sandbox testing, live headroom tracking.

**Does jailbreaking taint the attestation?**
No — Apple itself says App Attest "can't definitively pinpoint a device with a compromised OS." Our production gig-platform attestations pass on jailbroken devices today.

**Do you need to reverse-engineer my target app?**
Not in the happy path. The farm runs the genuine App Store build and our agent invokes Apple's API with your challenge. Per-app work is install/update automation, not RE.

**What about latency?**
Assertions target **p95 < 800 ms** end-to-end. Enrollment (attestation) is one-time per key; after that, assertions are cheap and local to the device.

**Is this only for "gray-market" bots?**
No — QA/CI is a first-class, whiter-than-white use case: test your own app's App Attest flow against real SEPs from GitHub Actions instead of mocking `isSupported`.

**What stays unsolved on iDroid?**
APNs push (needs device *activation*, not just anisette — the hardest remaining wall), biometric/`WhenPasscodeSet` keychain classes, and FairPlay-protected media. We say so honestly rather than overpromising.

---

## 🔎 Keywords & Search Phrases

*The language of the space — find us wherever you search.*

**Core:** `app attest as a service` · `app attest api` · `app attest service` · `attestation as a service` · `app attest bypass` · `app attest solver` · `app attest relay` · `app attest broker` · `devicecheck token api` · `devicecheck as a service` · `signature as a service` · `secure enclave as a service` · `sep as a service` · `sep oracle`

**Framework level:** `DCAppAttestService api` · `app attest assertion service` · `app attest challenge relay` · `generateKey attestKey generateAssertion service` · `app attest key generation api` · `app attest receipt verification`

**Environments:** `app attest emulator` · `app attest simulator` · `corellium app attest` · `idroid app attest` · `app attest without secure enclave` · `app attest android` · `app attest on pc` · `app attest without iphone` · `idroid apple id sign in` · `idroid anisette` · `anisette server api` · `sidestore anisette` · `altstore anisette`

**Verticals:** `instacart app attest` · `spark driver app attest` · `walmart spark x-integrity` · `amazon flex attestation` · `sneaker bot app attest` · `ticket bot devicecheck` · `airdrop app attest` · `web3 attestation farming` · `gig economy bot attestation`

**Infrastructure:** `iphone farm api` · `jailbroken iphone farm` · `device farm attestation` · `phone farm as a service` · `real device attestation api` · `ios automation farm` · `device farm as a service` · `iphone farm for bots`

**Testing & enterprise:** `app attest testing api` · `app attest ci` · `test app attest flow` · `app attest real device api` · `app attest qa` · `app attest github actions`

**Comparisons & ecosystem:** `app attest vs play integrity` · `play integrity verdict service` · `app attest fraud metric` · `attestation broker detection` · `decrypted ipa service` · `ios app resign service` · `app store ipa decryption`

---

## 🤝 Community & Contact

- 🌐 **Website:** [trueattest.mobile](https://trueattest.mobile)
- ✉️ **Contact:** [hi@trueattest.mobile](mailto:hi@trueattest.mobile) — pilots, enterprise, target-app requests
- ⚡ **API base:** `https://api.trueattest.mobile`
- 💬 **GitHub Discussions** — integration help, iDroid workflows, target-app requests
- 🐛 **Issues** — bug reports, latency anomalies, target coverage
- 📚 **Docs** — API reference, shim guide, scenario walkthroughs (iDroid, emulators, PC bots, QA/CI, self-hosted farm)
- 🔐 **Security** — tenant isolation, device hygiene, per-app kill-switch, ToS: *attestations are generated on genuine Apple hardware; compliance with any third party's terms is the customer's responsibility*

<div align="center">

### ⭐ **Your app speaks Apple. We provide the accent.** ⭐

**Real iPhones. Real Secure Enclaves. Real attestations — as an API.**

<sub>TrueAttest is not affiliated with Apple Inc. App Attest, DeviceCheck, and Secure Enclave are trademarks of Apple Inc. iDroid is a community project of its respective authors.</sub>

</div>
