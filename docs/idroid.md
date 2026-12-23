# 🤖 TrueAttest × iDroid

> **Run App-Attest-gated iOS apps on iDroid — with genuine Apple hardware answering the parts iDroid can't.**

This is the integration guide for the iDroid community. If you're here because your banking / Web3 / sneaker / gig app refuses to log in, or Apple ID sign-in returns **"Verification Failed"** — this page is for you.

---

## 🧱 The Three Walls (why your app fails on iDroid)

iDroid runs unmodified iOS on Android hardware. Impressive engineering — but three Apple security layers don't exist in software:

| Wall | What iDroid has | What the app needs | TrueAttest provides |
|---|---|---|---|
| **1. App Attest** | `AppleKeyStore` faked in software (`kernel/iokit.cpp`) — **no Secure Enclave** | SEP-backed keys, attestations & assertions chained to Apple's CA | 🔑 `attest-shim` → real SEP on our farm |
| **2. Apple ID sign-in** | No ADI/anisette device-identity data — `ADIGetIDMSRouting failed -45059`, `AKAnisetteError -8001/-8004`, `SecKeyCreateRandomKey -26276` | Genuine anisette from real Apple hardware | 🪪 `/v1/anisette` relay |
| **3. FairPlay encryption** | App Store downloads are encrypted — iDroid needs **decrypted IPAs** (and ad-hoc re-signs them anyway) | Decrypted, re-signed IPA | 📦 farm IPA pipeline |

**We remove walls 1–3. Two honest leftovers:** APNs push (needs full device *activation*, not just anisette — the hardest remaining wall; poll instead) and biometric/`WhenPasscodeSet` keychain classes (no SEP biometry on iDroid). FairPlay-protected media is a third niche gap.

---

## 🔑 Integration Example — the attest-enabled IPA (the main event)

The `attest-shim` is a small, MIT-licensed dylib injected into your decrypted IPA. It swizzles `DCAppAttestService` and fulfills the three App Attest calls through the TrueAttest API — **the attestation executes on a real farm iPhone, so Apple never sees your iDroid fingerprint at all.**

```
┌─────────────────── Your iDroid device ───────────────────┐
│  target app (attest-enabled IPA)                         │
│    └─ DCAppAttestService.generateKey / attestKey /       │
│       generateAssertion   ←── shim intercepts            │
└──────────────────────────┬───────────────────────────────┘
                           │ HTTPS (your API key)
                ┌──────────▼───────────┐
                │   TrueAttest API     │  sticky key_id → device
                └──────────┬───────────┘
                           │ WS relay
                ┌──────────▼───────────┐
                │  Real farm iPhone    │
                │  genuine App Store   │
                │  build of YOUR app   │
                │  🔐 SEP signs        │
                └──────────────────────┘
```

### Step-by-step

```bash
# 0. Prereqs: a decrypted IPA of your target app, and a TrueAttest API key
export TRUEATTEST_KEY=…            # from your tenant dashboard

# 1. Get the app onto the farm (we run the GENUINE App Store build)
attest apps register --ipa ./target.ipa --app com.example.targetapp
# → installs/updates the app across farm devices (no reinstall → no fraud-metric growth)

# 2. Inject the shim + ad-hoc re-sign (iDroid's native workflow)
attest shim inject --ipa ./target-decrypted.ipa --out ./target-attested.ipa
# → dylib injected, entitlements preserved, ad-hoc re-signed

# 3. Install on iDroid exactly as you install any decrypted IPA
#    (iDroid's installer ad-hoc re-signs — nothing new to learn)

# 4. Mint your SEP-backed key — ONE call, once per install
attest create-key --app com.example.targetapp
# → { "key_id": "eOO3T34GdVxb…" }   (persist it; assertions reuse it forever)

# 5. Launch the app. Login passes: generateKey/attestKey/assertion
#    now resolve on real Secure Enclaves via the API.
```

### What the app sees (unchanged behavior)

- `DCAppAttestService.isSupported` → **true**
- `generateKey` → a real SEP keyId
- `attestKey(keyId, hash)` → CBOR attestation with Apple's signed receipt inside
- `generateAssertion(keyId, hash)` → per-request assertion with a monotonic counter

Your backend verifies against Apple exactly as if the call came from a user's pocket iPhone.

---

## 🪪 Integration Example — Apple ID sign-in (anisette relay)

iDroid issue #2377 ("Verification Failed") and its ~12 duplicates all reduce to one thing: **no ADI/anisette data**. Our farm serves it from real Apple hardware — the same proven pattern as SideStore/AltStore's `AnisetteServer`:

```bash
# One sign-in = one anisette fetch from a real device
curl -X POST https://api.trueattest.mobile/v1/anisette \
  -H "Authorization: Bearer $TRUEATTEST_KEY" \
  -H "Content-Type: application/json" \
  -d '{"device": "idroid"}'

# → {
#     "one_time_password": "…",
#     "machine_uid": "…",
#     "routing_info": "…",
#     "device_serial": "…",
#     "device_unique_identifier": "…"
#   }
# Feed these into your iDroid Apple ID sign-in flow (AuthKit/akd).
```

> 💡 **Free tier:** one free Apple ID sign-in per account — the single most-demanded iDroid feature, on us. Heavy users upgrade for attest keys + assertions.

---

## 📦 Integration Example — getting the decrypted IPA

If you don't already have the decrypted IPA, the farm produces it under **your** Apple ID:

```bash
attest ipa fetch --app-id 1234567890 --apple-id you@example.com
# → farm phone signs in (your account), downloads the genuine build,
#   decrypts, and ships the IPA back. Ad-hoc re-sign handled in step 2.
```

Same pipeline we run for our own fleet. No local jailbreak needed on your side.

---

## ⚡ Full Flow Recap (copy-paste order)

```bash
attest apps register --ipa ./target.ipa --app com.example.targetapp   # farm runs the real build
attest ipa fetch --app-id 1234567890 --apple-id you@example.com      # optional: decrypted IPA
attest shim inject --ipa ./target-decrypted.ipa --out ./attested.ipa # shim + re-sign
attest create-key --app com.example.targetapp                        # one real SEP keyId
curl -X POST https://api.trueattest.mobile/v1/anisette …            # Apple ID sign-in data
# install attested.ipa on iDroid → launch → log in → app works
```

---

## 🛡️ Staying Invisible to Apple's Fraud Metric

Your key lives on a real device. Our controller keeps that device healthy:

- **Conservative enrollment caps** — new keys are rationed per device and app so the device reads as a normal user, not a broker.
- **Assertions are free** — generated on-device, never round-trip Apple, zero metric cost. Reuse your keyId for the install lifetime.
- **We never reinstall your app on the farm** — no forced fresh key generation.
- **Sandbox testing** — integration experiments stay off production counters.

---

## ❓ iDroid FAQ

**Do I need a jailbreak on my side?**
No. The shim lives inside the IPA; iDroid's own installer re-signs it. The farm handles the jailbroken side.

**Does my app need to be open-source or modified?**
No source changes. The shim intercepts Apple's public API at runtime.

**Which apps work?**
Any app that uses `DCAppAttestService` — banking, Web3, sneakers, gig, ticketing. Approov/RASP-hardened apps get our stealth tier (Frida hiding) as a premium feature.

**Will my pushes arrive?**
Not yet — APNs needs full device activation, which is beyond anisette. Poll the app's API in the meantime (our gig apps do exactly this).

**What about Play Integrity on the Android side?**
Deliberately out of scope for v1 — Android is commoditized by PIF/TrickyStore. We're the iOS specialists.

---

## 🔗 Next

- ⬅️ Back to the [main README](../README.md)
- 🌐 [Full API reference & SDKs](../README.md#-quickstart)
- 🏛️ [The business & fraud-metric deep dive](./BUSINESS.md)
- 🗣️ [Community research: what iDroid users actually ask for](./idroid-community-posts.md)
