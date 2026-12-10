# 003 · HealthBot: the physical USB-C key — can it be hacked?

**Status:** OPEN NOTE / concept explainer · **Date:** 2026-12-10 · builds on 002

## 1. Todd's model (2026-12-10)

Like a doctor's office with patient records on a shelf, but the records are locked.
The only key is a physical USB-C stick, issued by the bot itself. Records travel over
the ordinary internet, encrypted. To read them, you plug the stick into a computer.
Question: doesn't the key just get hacked off the USB stick?

## 2. Short answer

**It depends entirely on what kind of stick it is.**

- **A plain USB flash drive with a key file on it: yes, trivially.** The computer reads
  the file; any malware, or anyone holding the stick for ten seconds, copies it. Then
  there are two keys and you never know.
- **A hardware security key (secure-element chip, the YubiKey / smart-card / SIM
  class): no, not in any practical way.** The key is created *inside* the chip and the
  chip has no command that outputs it. The computer never sees the key. Ever.

So the design is sound, **as long as the stick is a security chip, not a storage
drive.**

## 3. How a "key that never leaves" still unlocks things

Envelope encryption, in plain terms:

1. Every record is locked with its own random **record key** (AES-256).
2. That record key is itself locked ("wrapped") with the **stick's master key**, and the
   wrapped copy is stored next to the record. The internet and our servers only ever
   hold locked records + locked record keys.
3. To read: the computer downloads the record, hands the *small locked record key*
   (32 bytes) to the stick. The chip unlocks it **inside itself** and hands back only
   that one record key. The computer decrypts that one record.
4. The master key never crosses the USB wire. What crosses is one throwaway record key
   per record.

Because the bot issues the stick, bot and stick can share a symmetric master key set at
issuance (002 lock #1). Symmetric keys are not touched by the AI/quantum attacks on
RSA/ECC. No internet involved in issuing it.

## 4. Can the chip be cracked physically?

Only in a lab: grinding the chip open, power/timing measurements, laser fault
injection. Costs tens to hundreds of thousands of dollars, usually destroys the chip,
and good chips erase themselves when tampered with. Add a **PIN with lockout** (e.g. 8
wrong tries → key wiped), and a stolen stick is a brick. This is the same protection
banks rely on for chip cards.

## 5. The real weak spots (and they're not the stick)

1. **The computer it's plugged into.** The stick protects the *key*, not the *record*.
   Once a record is decrypted, it's on that computer's screen and memory. Malware there
   can read records **while the stick is plugged in** (but still can't take the key).
   Fixes: require a **physical touch on the stick for every unlock** (malware can't
   press a button), short sessions, and ideally read on a HealthBot-issued viewer, not
   any random PC (vertical integration again).
2. **Losing the stick.** If it's the only key, a lost stick = records gone forever.
   Fix: issue **two sticks**, one for daily use, one sealed in a safe; or the bot itself
   as the second key-holder.
3. **The live conversation.** The stick protects records *at rest*. While the user is
   talking to HealthBot, the AI brain must read the conversation in the clear to answer.
   **If the brain is another company's AI service, it sees everything live no matter how
   good the stick is.** The stick model works only if the brain is ours (on our servers,
   or running on the bot itself).
4. **Who's allowed to hold a stick.** Issuance rules: who gets one (user, doctor, family
   caregiver), and how one is revoked (bot stops honoring a lost stick's key).

## 6. Verdict

Todd's concept is how high-security systems are actually built (it's the smart-card /
hardware-key model). Make the stick a secure-element device with PIN + touch, issue two,
keep the AI brain in-house, and the "shelf of records" becomes a vault that even we
can't open without the patient's stick.
