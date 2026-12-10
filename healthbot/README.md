# HealthBot — its own deal

**HealthBot is a separate project.** It lives inside `meme-sol-futures` only because it is
connected to crypto (its health-only Solana coin builds on this repo's MTC / meme-coin
work). Nothing here is part of the futures, Golden Ticket or ACM programs, and nothing in
those programs is part of HealthBot. Standing rule: no new GitHub repos, so HealthBot is
carried here on purpose.

**What it is:** a home robot for private, face-to-face health conversations over video.
Medical AI brain licensed from our AI partner and used only by us, on NVIDIA chips. One
USB-C hardware key opens your records AND pays for your care. Three different encryption
locks on every session. A health-only Solana coin that can only be spent on care.
Prescriptions signed, ordered and paid on screen, delivered home.

## What's here

    DECISIONS.md   locked decisions D-001..D-006 (append-only)
    notes/         001-007 research + design notes, in order
    decks/         explainer deck source, v1.0.0 (11 pp) and v1.1.0 (12 pp)
    pdf/           HealthBot-Explainer-v1.0.0.pdf, -v1.1.0.pdf (current = highest)

Live deck (private): https://claude.ai/artifact/DH7k6xP6KY7CXB5YUspugD

## Notes index

    001  "Internal internet" open note + Dec 2026 AI-cryptanalysis deep dive
    002  Vertically integrated quantum-safe stack (triple lock incl. Classic McEliece)
    003  USB-C hardware key concept (envelope encryption, weak spots)
    004  Explainer deck v1.0.0, text copy
    005  Explainer deck v1.1.0, text copy (adds pharmacy page)
    006  Explainers: McEliece, NP-hard, Shor vs lattice vs ECC, speed vs smarter algorithms
    007  Partners, concept from the beginning, payments decisions

## Confidentiality

Per Jason Rosenberg (Dec 1 2026): never name Act Two (say "Walmart strategic retail
partners") or the Korean robotics company outside the group. Files here use generic
names. Origin: first filed in pma-fda-trace/secure-comms/ on 2026-12-10 (kept there,
marked superseded).
