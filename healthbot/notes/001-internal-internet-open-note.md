# 001 · The HCP "Internal Internet" — open note + first deep dive

**Status:** OPEN NOTE (Todd is thinking; nothing to build yet) · **Date:** 2026-12-10
**Home:** parked in `pma-fda-trace/secure-comms/` because this repo already holds the
HMAC-SHA256 standard (`mtc/core/auth.py`) and the hash-chained ledger. It is outside
the repo's FSMA-204 scope on purpose (standing rule: no new repos).

---

## 1. Todd's note, as read to HCP partners

> Replacing HTTP for internal secure communication. Assume every existing elliptic-curve
> and public-key standard has been cracked by AI and is wide open. Can we vertically
> integrate so far that we build our own "internal internet": move information without
> ever typing `https://`, using our own network communication language, completely
> independent and not based on any existing standard? This is possible now. Open note,
> still thinking.

---

## 2. Recommendation (one sentence)

**Yes to our own private network and our own message language, no to inventing our own
encryption math.** Build the closed system on pre-shared symmetric keys (the part of
cryptography that is *not* under attack) and drop public-key crypto from the trust path
entirely.

**Why:** a small, closed group of partners is the one case where you don't need the
public-key math (RSA / elliptic curves) that AI and quantum are attacking. You can hand
each other keys in person. That gets the independence Todd wants without the one move
that reliably loses: homemade ciphers.

---

## 3. What actually happened (as of 2026-12-10)

Todd's premise is **directionally right but stronger than the evidence.** The facts:

| Date | Event | What it means for us |
|---|---|---|
| Sep 19 | RSA-896 factored with AI-assisted GPU code (~30 GPU-years). Method not new, just faster engineering. | RSA-1024 is now within reach of big GPU fleets. RSA-2048 is not broken. |
| Nov 30 | Anthropic publishes lattice results (quantum Module-LWE algorithm). Outside review (21 cryptographers + UK NCSC) says not a practical threat to ML-KEM / ML-DSA. | Post-quantum standards still stand, with somewhat lower long-term confidence. |
| Dec 2 | NSA advisory + joint ONCD/NSA/CISA statement: AI labs disclosed discoveries affecting "some cryptography in use". Names no algorithm. NSA tells national-security systems to move to post-quantum **immediately**. NSA's allowed list excludes every curve except P-384 / P-521, and excludes EdDSA. | Read by several cryptographers as a hint that 256-bit curves (P-256, Curve25519, i.e. most of today's HTTPS) are broken or badly weakened. Disputed; not confirmed. |
| Dec 5–7 | Press reports (NYT, relayed) that OpenAI and Anthropic each found an attack on "a weaker version" of elliptic-curve crypto. No primary disclosure found. | Treat 256-bit ECC as compromised for planning. |
| 2025–26 | Quantum cost to break RSA-2048 keeps falling: Gidney (May 2025) < 1M noisy qubits, < 1 week; vendor claims in 2026 go to ~100K and ~23K qubits. Google (Mar 2026): < 500K qubits could break a 256-bit EC key in minutes. | Anything sent today under RSA/ECC can be recorded now and read later ("harvest now, decrypt later"). |
| 2026 | Real-world breaks are mostly **implementation bugs**, not math: OpenSSL hybrid-PQ downgrade (CVE-2026-2673, silently falls back to classical-only), ECC timing leaks in OpenSSL and Mbed TLS, an ML-DSA timing leak in RustCrypto. | The wire protocol and the code are where people actually get hurt. |

**What is NOT reported broken:** AES-256, SHA-256 / SHA-3, HMAC. These are symmetric.
Even a working quantum computer only halves their strength (AES-256 → ~128-bit), which is
still out of reach. **Our standing HMAC-SHA256 rule survives all of this.**

**Honest caveat:** no official document names a broken algorithm. "Assume ECC is wide
open" is the correct *planning* posture, not a confirmed fact.

---

## 4. Comment: split Todd's idea into three layers

The idea is really three ideas. Two are good. One is the classic trap.

### Layer A — our own network (no public internet, no `https://`) → **YES**
Private links or a sealed overlay between HCP machines only. No public DNS, no
certificate authorities, no browser. This removes whole attack classes: CA compromise,
TLS negotiation and downgrade bugs (see CVE-2026-2673), phishing look-alike URLs. The
always-on Mac mini is the natural hub.

### Layer B — our own message language → **YES**
A fixed, tiny, HCP-only message format instead of HTTP. Fewer features = less to attack.
No negotiation ("which cipher do you support?"), because negotiation is where downgrades
live. One format, one cipher suite, version number in every message, hard reject
anything else.

### Layer C — our own encryption math, "not based on any standard" → **NO**
This is the one part to refuse, and the AI news makes the case *stronger*, not weaker:

- **Kerckhoffs's principle (1883, still the law):** a system must stay secure when the
  enemy knows everything except the key. A secret design is not security; it buys weeks.
- **AI is best at exactly this kind of target.** The 2026 headlines are AI eating
  *reviewed* math. An unreviewed homemade cipher is the softest target there is.
- **Every famous homemade-crypto story ends the same way** (Enigma, DVD CSS, GSM A5/1,
  MIFARE Classic): secret, clever, broken.

The independence Todd wants comes from Layers A and B plus **which** proven primitives we
choose, not from inventing new ones.

---

## 5. The design sketch ("HCP Wire", working name, not a build order)

1. **Keys handed over in person.** Each partner pair gets a 256-bit shared key, delivered
   on a device or QR at a meeting. No RSA, no elliptic curves, no key exchange over the
   wire, so the AI/quantum public-key attacks have nothing to grab.
2. **Encrypt + authenticate with symmetric primitives only.** AES-256-GCM or
   XChaCha20-Poly1305, plus our existing HMAC-SHA256 envelope (key ID, timestamp, nonce,
   constant-time verify, exactly as `mtc/core/auth.py` already does).
3. **Forward secrecy without public keys.** Ratchet the key forward (hash it) after every
   message and delete the old one. A stolen laptop can't read yesterday's traffic.
4. **Hash-chained, append-only log** of every message (`mtc/core/ledger.py` already
   exists). Tampering or a missing message is visible.
5. **Only if we must onboard someone we can't meet:** post-quantum hybrid key exchange
   (ML-KEM-1024 + P-384, the NSA CNSA 2.0 set). Standard, vetted code only.
6. **Crown jewels tier (optional):** one-time pad from physically exchanged random data.
   Mathematically unbreakable, by any computer, forever. Practical only for short, rare
   messages.
7. **Rule 5:** a partner's whole job is sign in and tap Authorize. Key handling, ratchets,
   logs are invisible.

Partner count makes this practical: with *n* partners you need *n(n−1)/2* pairwise keys
(10 partners = 45 keys), or one hub key each via the Mac mini.

---

## 6. Where the real risk is (not the wire)

- **Endpoints:** a phone or laptop with malware reads the message after decryption. No
  network design fixes that.
- **People:** forwarding, screenshots, a partner's personal email.
- **Our own code:** 2026 breaks are mostly implementation bugs. Use audited libraries
  (libsodium / Apple CryptoKit) for the primitives; write only the thin HCP layer.
- **Key custody:** where the shared keys live (Keychain / Secure Enclave), and how we
  revoke one when a device is lost.

---

## 7. Open questions (for Todd, not decided)

1. Who is on the network: HCP partners only, or also the bots and operating companies
   (Instar, IBI, Moonrock)?
2. What must it carry: messages and documents only, or also money instructions and bot
   hand-offs?
3. Does it ever need to talk to outsiders (Walmart, banks, lawyers)? If yes, that edge
   stays on standard post-quantum TLS, quarantined from the inside.
4. Immediate, separate from the new network: inventory where we use RSA-1024 / 256-bit
   ECC today (SSH deploy keys are Ed25519 = on NSA's excluded list; Solana wallets are
   Ed25519 too). That audit is worth doing regardless of this project.

---

## Sources
- [The AI encryption scare, explained (Understanding AI, Dec 9 2026)](https://www.understandingai.org/p/the-ai-encryption-scare-explained)
- [Did AI Break RSA? What Anthropic Found (postquantumsecurity.org)](https://www.postquantumsecurity.org/publications/anthropic_analysis.html)
- [Did AI Break Encryption? CISO playbook (CISO Platform)](https://www.cisoplatform.com/profiles/blogs/did-ai-break-encryption-ciso-playbook)
- [Is RSA Broken? Elliptic curves are the focus (GetPageSpeed)](https://www.getpagespeed.com/server-setup/security/rsa-broken)
- [Gidney 2025, RSA-2048 with < 1M noisy qubits (arXiv 2505.15917)](https://arxiv.org/abs/2505.15917)
- [Google: tracking the cost of quantum factoring](https://blog.google/security/tracking-cost-of-quantum-factori/?hl=en)
- [Alice & Bob: 22,593 qubits to break RSA-2048 (Quantum Insider)](https://thequantuminsider.com/2026/10/29/alice-bob-22593-qubits-break-rsa-2048/)
- [CVE-2026-2673 OpenSSL hybrid-group downgrade (Arqit)](https://arqitgroup.com/resources/blog/cve-2026-2673-openssl-flaw)
- [Mbed TLS ECC side channel CVE-2026-54435](https://mbed-tls.readthedocs.io/en/latest/security-advisories/mbedtls-security-advisory-2026-07-ecc-optimized-modp-side-channel/)
- [RustCrypto ML-DSA timing CVE (Project Eleven)](https://www.projecteleven.com/blog/pq-implementation-vulnerabilities-volume-1-a-rustcrypto-side-channel-cve)
- [ML-KEM side-channel research (IACR ePrint 2025/1577)](https://eprint.iacr.org/2025/1577)

Several Dec 5–7 claims rest on press reports relayed second-hand; the NSA/CISA primary
documents were not read directly.
