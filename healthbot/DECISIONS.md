# HealthBot — locked decisions

Append-only. Each entry = what Todd decided, when, and why. Partners named generically
(confidentiality: see Jason Rosenberg's Dec 1 instruction).

## D-001 · 2026-12-10 · PIN wipes the key after 10 wrong tries
Built into the USB-C secure-element key. Ten, not eight: "so I remember it, base 10."

## D-002 · 2026-12-10 · Records are read on our own reader device, never a computer
The USB-C key plugs into a dedicated HealthBot reader. Closes the "infected host
computer" weak spot (note 003 §5.1).

## D-003 · 2026-12-10 · The AI brain is ours
HealthWords AI, licensed and used proprietarily, on NVIDIA hardware in the Korean robotics
partner's robot. Open diligence item: confirm the pipeline makes no calls to an outside
AI model.

## D-004 · 2026-12-10 · Payments run outside the current system
Healthcare money is a Solana coin, sold exclusively from St Lucia. HSA / US-legal framing
is out of scope by Todd's decision; do not re-raise.

## D-005 · 2026-12-10 · The coin is health-only BY CODE — key selling point
The healthcare coin carries a rule in its own code (Solana Token-2022 **transfer hook**):
every transfer is checked against an approved list, and it can **only be sent to
HealthBot payment addresses.** It cannot be spent on groceries or rent, and it cannot be
dumped on an exchange (the exchange isn't on the list). This also closes the arbitrage
drain (buy cheap on market, redeem for full-value care).

Selling line: **"Money that can only heal."** Every coin in your wallet is guaranteed by
math to go to your health, not by a rule someone can bend.

Supporting design points:
- The wallet key lives on the user's USB-C stick: one key opens your records and pays for
  your care. No separate crypto wallet to manage (rule 5).
- The approved-address list and hook program are controlled by a multi-signature
  authority (or made immutable), so no single person can quietly change where the money
  may go. Publishable as a trust point.
- Any tradable meme coin is a separate marketing/investor token, never the coin that
  pays for care.

## D-006 · 2026-12-10 · One key: records AND money — key selling point
The user's USB-C stick holds the wallet key as well as the records key. **One key opens
your records and pays for your care.** There is no separate crypto wallet, seed phrase or
exchange account for the user to manage; they plug in, enter their PIN, done (rule 5:
the user only signs in).

Selling line: **"One key. Your health, your money, nobody else's."**

Design consequences:
- Payment signing happens inside the secure element, same as record unlocking; the wallet
  key never leaves the stick and is wiped by the same 10-try PIN rule (D-001).
- The backup stick (note 003 §5.2) restores both records and funds.
- A lost/stolen stick is revoked at the HealthBot address list (D-005), and its balance is
  reissued to the backup key.
