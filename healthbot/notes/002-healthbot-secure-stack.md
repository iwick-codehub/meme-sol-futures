# 002 · HealthBot: a vertically integrated, quantum-safe stack

**Status:** OPEN NOTE / design direction, nothing to build yet · **Date:** 2026-12-10
**Supersedes the framing of 001** (001 assumed a small partner group; the real use is
the public HealthBot: users talk through health concerns with a robot over video).

---

## 1. The ask (Todd, 2026-12-10)

HealthBot = users discuss health concerns with a robot through a video interface.
Everything from payments to the network built and vertically integrated together.
Use a "quantum-level" cipher that nobody is using yet. How do we build a completely
secure system for the 21st century?

## 2. Recommendation (one sentence)

**Lock every HealthBot session with three independent locks from three different kinds
of math, one of them a key we install in our own device at the factory, so an attacker
has to break lattice math, code-based math AND physically steal the device.**

**Why:** no single cipher, new or old, is "completely secure." The 2026 scare showed
one family of math can fall. Security for the century comes from *diversity* plus
*owning the hardware*. Vertical integration is what makes the strongest options usable:
the best quantum-safe cipher (Classic McEliece) is unused today only because its keys
are too big to send over the internet. If we ship the device, we preload the keys and
size stops mattering.

---

## 3. The "quantum-level" options, honestly ranked

| Option | What it is | Used today? | Verdict for HealthBot |
|---|---|---|---|
| **Classic McEliece** | Code-based encryption, 1978. Unbroken for 48 years, survived every classical and quantum attack. Public keys ~1 MB. | Almost never; keys too big for the web. NIST did not pick it (size), ISO is standardising it. | **YES, lock #3.** Our device preloads the key, so size is free. This is the "nobody uses it" cipher, and it's the most battle-tested math there is. |
| **HQC** | Code-based, NIST's 5th PQ algorithm (picked Mar 2025), standard due ~2027. | Not deployed yet. | Alternate to McEliece once final. |
| **ML-KEM-1024** | Lattice-based, NIST FIPS 203. NSA CNSA 2.0 choice. | Rolling out now (Chrome, Apple, Google internal). | **YES, lock #2.** Standard, fast, audited code exists. |
| **Factory-installed symmetric key (AES-256)** | A secret burned into the device's secure chip at manufacture. The model every SIM card has used for 30 years. | Mobile networks only. | **YES, lock #1.** No public-key math at all, so AI/quantum attacks on RSA/ECC don't touch it. |
| **Quantum random number generator (QRNG)** | Hardware that draws keys from quantum noise. | Niche. | **YES, for minting keys.** Cheap chip, real physics. |
| **Quantum Key Distribution (QKD)** | Physics-based key exchange over fibre/satellite; eavesdropping is detectable. The literal "quantum cipher". | China/EU backbone pilots. | **NO for users.** Needs dedicated fibre (~100 km) or satellite; can't reach a home or phone. NSA and UK NCSC advise against relying on it. At most between our own data centres. |
| **Homemade cipher** | New math we invent. | — | **NO.** See 001 §4: AI breaks unreviewed math fastest. |

**The combination is what's new.** Nobody ships lattice + code-based + factory key
together for consumers. Each session key = HKDF(lock1 ‖ lock2 ‖ lock3). All three must
fall to read one session.

---

## 4. The vertically integrated stack, layer by layer

1. **The device ("HealthBot unit").** Our own hardware: screen, camera, mic, secure
   element chip, QRNG. Keys installed at our factory/fulfilment. Ships ready; the user
   only signs in (rule 5). A phone/tablet app version can follow, using the phone's
   Secure Enclave for lock #1 provisioned at first sign-in.
2. **The network.** We do not need to own cables. The public internet becomes a *dumb
   pipe*: our own wire protocol (001 Layer B), triple-locked, one fixed cipher suite, no
   negotiation, no `https://`, no certificate authorities. A tapped line sees noise.
   Video encrypted end-to-end with AES-256-GCM, key ratcheted every few seconds.
3. **The servers and the AI.** Our own machines running our own model. **This is the
   biggest real decision:** if HealthBot's brain is a third-party AI API, that company
   sees every health conversation and the vertical integration breaks. Options: self-
   hosted open model on our hardware, or a vendor under a HIPAA Business Associate
   Agreement with zero retention. Run it in confidential-computing enclaves so even our
   own staff can't read live sessions.
4. **Storage / medical memory.** Each user's history encrypted with a key derived from
   *their* device. We hold ciphertext; a breach of our servers leaks nothing readable.
   Keep as little as possible; default delete video after the session.
5. **Payments.** The one layer we cannot fully own: money enters from outside through a
   card network / Apple Pay / bank. Design: **closed loop.** Money comes in once (Apple
   Pay or card via a processor, or in-app purchase), then lives in our own internal
   HMAC-signed, hash-chained ledger (the MTC engine pattern already in `mtc/`). Session
   charges are internal ledger moves; no card data ever touches our system. HSA/FSA
   eligibility worth checking.
6. **Identity.** Device + biometric on device (face/touch never leaves it). No passwords
   to phish.

---

## 5. Where it will actually break (not the cipher)

- **The AI itself:** prompt injection, the model repeating one user's data to another,
  hallucinated medical advice. Needs its own safety layer.
- **Insiders:** staff access to records. Answered by per-user keys (§4.4) + enclaves.
- **The device in the home:** physical tampering; family members on the same unit.
- **Our own code:** 2026's real breaches were coding bugs. Audited libraries for the
  primitives (liboqs for ML-KEM/McEliece, libsodium/CryptoKit), external audit before
  launch.
- **The payment edge:** the only place outside rails touch us.

## 6. Regulatory flags (for Preevå / Lori Krafte, not decided here)

- **HIPAA** applies if we bill insurance or work for providers; the **FTC Health Breach
  Notification Rule** applies to health apps regardless.
- **FDA:** if HealthBot diagnoses or recommends treatment, it may be Software as a
  Medical Device. "Discusses concerns / wellness" vs. "diagnoses" is a line to choose
  deliberately.
- **Video of faces = biometric data** (Illinois BIPA, Texas, others).
- **Stored-value ledger:** closed-loop, single-merchant prepaid is usually outside money-
  transmitter rules, but confirm with counsel.
- **Export controls** on strong crypto hardware if sold abroad.

## 7. Open questions for Todd

1. Own device first, or phone/tablet app first?
2. Whose AI brain: self-hosted model, or a vendor under a BAA?
3. Wellness conversation only, or medical advice (decides the FDA path)?
4. Which repo/company carries HealthBot long-term? (Parked here in `pma-fda-trace` for now.)

---

## Sources
- [NIST selects HQC as fifth post-quantum algorithm (Mar 2025)](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption)
- [NIST PQC standardization status](https://csrc.nist.gov/projects/post-quantum-cryptography/post_quantum_cryptography_standardization)
- [SecurityWeek on HQC](https://www.securityweek.com/nist-announces-hqc-as-fifth-standardized-post-quantum-algorithm/)
- [Help Net Security on HQC as backup](https://www.helpnetsecurity.com/2025/03/12/nist-hqc-post-quantum-encryption-algorithm)
- 001's source list for the Dec 2026 AI-cryptanalysis events.

Not re-verified this pass (from background knowledge): Classic McEliece key sizes and
ISO status, NSA/NCSC positions on QKD, regulatory scope. Confirm before any external use.
