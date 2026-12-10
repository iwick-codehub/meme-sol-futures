# Versions — meme-sol-futures

## 0.24.0 — 2026-12-10
- HEALTHBOT moved in as its own deal: healthbot/ (README, DECISIONS D-001..D-006, notes 001-007, explainer decks v1.0.0 + v1.1.0, PDFs). Separate from futures / Golden Ticket / ACM; here because its health-only Solana coin is crypto. Copied from pma-fda-trace/secure-comms/ (kept there, marked superseded). New notes 006 (math explainers) + 007 (partners, concept, payments decisions).

## 0.23.0 — 2026-08-12
- GOLDEN TICKET AUTO-TWEET LIVE: golden_ticket/tweet_top10.py renders a Top-10 PNG (headless Chrome), writes a movement caption, posts image + text to @AladdinsCastleM via X API v2 with OAuth 2.0 user tokens (PKCE-authorized with tweet.write/media.write/offline.access; auto-refresh persists rotated tokens to gitignored .x.env). First live post: tweet 2089487215931892100
- POLICY: post ONLY when the Top-10 Peerage changed since the previous checkpoint; crons at 12:03 AM + 12:03 PM ET (3 min after each checkpoint)
- Golden Ticket board this session: PRV movement column vs noon/midnight checkpoints (▲/▼/NEW + former-rank tooltips), Peerage-change banner, permanent checkpoint history (JSON+CSV, seeded 5:13 PM ET Aug 12) + public Movement Log page (/pages/golden-ticket-log), fully-diluted %, Peerage #9 Apprentice / #10 Acolyte, mobile + desktop layouts verified, Todd's liquid account excluded

## 0.22.0 — 2026-08-12
- TOP 100 GOLDEN TICKET built and LIVE at /pages/golden-ticket (linked from the ACM page): golden_ticket/top100.py reads ALL ACM token accounts via getProgramAccounts (4,288 accounts / 806 owners), aggregates by OWNER, excludes non-humans (2 Streamflow lock escrows, PumpSwap pool, creator + lock-recipient house wallets, Contract One escrow — shown separately for transparency), ranks top 100
- Page: aladdinscastle.xyz look (Press Start 2P, #ffd84a gold / #8a520f bronze / #07050b), live countdown to the freeze instant, top-10 gold rows, Solscan links, info section (what the Golden Ticket MTC is — info not sale; how the freeze works; after the freeze) — visually verified live
- Freeze = 12:00 PM ET Mon Sept 7 2026 (16:00 UTC): records the Solana slot, leaf = sha256(rank|wallet|raw_balance), Merkle root + per-holder proofs -> golden_ticket/out/ certificate JSON, page flips to SEALED with root; freeze cron installed (Mac confirmed America/New_York) + auto commit/push; live cron every 5 min
- Simple by design (Todd): no anti-gaming rule

## 0.21.0 — 2026-08-12
- OPEN ORDERS / EXECUTION BOARD live at /pages/orders (unlisted): renders futures/orders.json via orders_build.py (order entry = Todd declares -> Claude posts -> board republishes); seeded with ORDER-001 (house ACM bid, corridor-priced, $10K cap, disclosed principal); fill flow = runbook via contact

## 0.20.0 — 2026-08-12
- ONE NUMBER ratified: the flat 10% spread is ALL-IN — 2% in-kind float RETIRED (dust liability; directional bets live only in the disclosed principal book) and 1.5 SOL writing fee FOLDED IN; buyer receives 100% of coins at the quoted strike, seller nets exactly 90%
- Swept through everything: MARKET-SPEC (+ remind-don't-relitigate note), THESIS, RUNBOOK (settlement = 3 transfers), WALLETS register (FUT FLOAT wallet retired pre-birth — only BUYER + TREASURY needed), InstarLock program (float leg + fee constant deleted; smaller audit surface), meme-futures page (pricing table, waterfall, worked example, trust bullets), terminal fine print — all published live

## 0.19.2 — 2026-08-12
- Two-sided OPEN ORDERS ratified: posted bids escrow SOL up to a declared cap (mirror of the firm-ask law), partial fills by lot, every fill = a tickered physical contract; no coinless all-SOL variant (= cash settlement, retired); venue vs principal accounting law — house-principal orders are SPEND, never commission revenue

## 0.19.1 — 2026-08-12
- Phase 2 REDESIGNED on Todd's forced-cover insight: fully-covered OPTIONS market — covered calls with ATOMIC FORCED PURCHASE of the underlying inside the write tx (the corn-can't-do-this move) + cash-secured puts (the true short = buying a put, premium-only); physical settlement only, no oracle/no cash settlement (capped-cash design obsolete); write-time buy-pressure dynamic flagged as feature + gaming surface; hero book reframed as the empirical premium study for 2x launch-day calls

## 0.19.0 — 2026-08-12
- HERO BOOK added to the radar (second paper simulation, side by side with the dragnet): Claude-codified hero bar (holders>=800, liq>=$40K, mcap>=$250K, top-holders<=40%, organic medium/high), conviction-ranked; strike = 2x detection valuation (the ACM/Contract-One shape); $2K per hero, $10K/day cap; buyer wins only if the coin >2x by day 14
- Day one heroes (settle 2026-08-26): Plumber, MARIO64, BOT, ORANGE, TOADPUNK — $10K deployed at 2x strikes
- Dragnet running autonomously via hourly cron: 44 open positions and growing

## 0.18.1 — 2026-08-12
- Phase roadmap encoded in MARKET-SPEC per Todd's market-structure call: Phase 1 covered forwards (live, covered-only by construction) -> Phase 2 capped fully-collateralized CASH-SETTLED contracts for naked longs/shorts (no margin/liquidation ever; settlement = TWAP on our own tape index; CFTC counsel gate) -> Phase 3 publish the futures/spot basis as the venue's forecast data product

## 0.18.0 — 2026-08-11
- NEW-COIN RADAR (hidden research DB, never published): futures/research/newcoin_radar.py — every sub-24h coin hitting the top-traded tape gets a PAPER long forward at the live corridor ask (1M lot, 14-day expiry); full detection snapshot captured (price/mcap/fdv/liq/holders/organicScore/audit/dev/all stats windows); positions self-settle at expiry vs live price with buyer P/L; hourly cron installed (:25)
- First sweep: 25 new coins on the paper book (incl. MARIO64 16.7h, Plumber 20.6h, BOT 9.4h, cc 1.1h)
- Terminal: root-cause fix for white bands top/bottom-right — vw full-bleed hack REMOVED (page painted dark via main/body, no canvas overflow: measured 1135 <= 1150 viewport, zero overflowing elements)

## 0.17.0 — 2026-08-11
- LAYOUT ROOT CAUSE FIXED (measured, not guessed): the Shopify theme confines page content to a ~726px article column — the terminal content now breaks out and centers on the viewport (width min(1220px, 94vw)); table font viewport-clamped, em-based paddings; verified fits:true at 1150px with MCAP on-screen; visible green scrollbar as fallback
- 1,000,000-COIN LOT made unmissable: banner headline, BID (1M)/ASK (1M) headers, legend line, status line
- EXECUTED tab rebuilt per Todd: flat contract list (ALL/ACM filter chips on top), no drill-down hiding details; count computed from data
- MCAP last column (live board); visual-inspection-before-commit law adopted

## 0.16.0 — 2026-08-11
- Terminal: EXECUTED tab added (LIVE BOARD / EXECUTED toggle) — seeded with Contract One as ACM2432026 (Aug 31 = day 243): lot, strike, ESCROWED status, receipt-publishes-at-settlement; cleared trades join with escrow link + sealed record hash
- Ticker example in the legend now computed by the page daily (TRUMP + rolling DOY + date) — never goes stale
- Earlier tape polish this session: STRIKE per coin beside PRICE, wider CONTRACT/PRICE columns, tightened legend, INSTAR wording, plain-English BID/ASK status lines

## 0.15.0 — 2026-08-11
- GO-LIVE PREP for the ACM bid: Todd declared as funded buyer behind the live ~$230 corridor bid; Bid Board REPRICED to the live Terminal quote (fixed $500k/$200k tiers retired — closes the 2x-overpay/adverse-selection flag); Whale tier = quoted at hit time
- futures/RUNBOOK-DESK.md — the manual execution rails: 9-step zero-risk order of operations (verify -> quote+ticker -> fresh escrow per contract -> coins firm the quote -> buyer SOL -> seal+anchor+watcher -> settle to the hour -> publish receipt), pre-first-hit checklist (fund buyer wallet, designate treasury+float wallets, counsel sign-off), the step-5/6 gap documented as what InstarLock's atomic match eliminates
- Terminal: CONTRACT column widened

## 0.14.0 — 2026-08-11
- CONTRACT TICKERS ratified + live: SYMBOL5+DOY+YYYY (TRUMP2372026 = expires day 237 = Aug 25 2026; day-of-year kills US/EU ambiguity); tape's COIN column is now CONTRACT, ticker computed daily from the rolling 14-day expiry, hover shows coin + ISO expiry date
- BID/ASK two-sided quote on every standard 1M-coin contract: ASK = full strike (buyer pays), BID = strike x 90% (desk pays seller now) — THE SPREAD IS THE 10% COMMISSION; size discounts live in the ask's distance below spot; convention encoded in MARKET-SPEC
- SIZE column removed (the strike states the clearing price); Mac power settings confirmed for the 9:10 cron (sleep 0 on AC, display-only sleep)

## 0.13.0 — 2026-08-11
- Terminal quotes the STRIKE (the convention): PRICE and STRIKE per coin side by side + 1M LOT value; SIZE = strike discount beyond the standard 5% buyer edge ("—" when none); seller-net framing retired from the tape
- 24H / 7D / 2W change columns: 24H live from Jupiter; 7D/2W from OUR OWN rolling daily tape history (futures/tape_history.py — snapshots top-traded+ACM daily, bakes 7/14-day reference prices into the page, page computes live-vs-reference so the columns stay live between snapshots; "—" until history deep enough; started 2026-08-11, first snapshot 101 mints)
- Daily cron installed on this Mac: 9:10 AM tape_history.py -> snapshot + republish
- /pages/meme-futures: "Who pays what — everything hangs off the STRIKE" waterfall section + worked example
- All verified on the live rendered page (30 memes, ACM pinned, SIZE showing TRUMP -2.5% / ANSEM -6.0%)

## 0.12.1 — 2026-08-11
- Terminal upgrades (all live-verified in rendered browser): MCAP default sort + click-to-sort all columns (asc/desc toggle) + proportional high/low bars in every numeric column; ACM always listed — pinned top + gold-highlighted until user sorts, then sorts with the rest; coin names clickable (ACM -> /pages/acm, others -> DexScreener); NET 1M FWD renamed SELL 1M and moved (with DISC) to first data columns; PRICE -> PRICE/COIN; top explainer box ("EVERY QUOTE IS A 2-WEEK FUTURES PRICE") + acronym legend

## 0.12.0 — 2026-08-11
- PRICING ENGINE RATIFIED; futures/pricer.py built — exact corridor via Jupiter quote (pool-exit floor, 95% ceiling, k=0.25), with liquidity-approx x*y=k fallback when the free-tier quota is exhausted (hcp-arb scanner shares this Mac's quota); live-tested on ACM
- INSTAR TERMINAL live at /pages/terminal (unlisted, reached via new 4th box on /pages/crypto): dark DEX-style tape, top-traded Solana memes via Jupiter lite-api (client-side fetch = each visitor's own quota, CORS verified), NET 1M FWD column = indicative corridor-priced seller net + DISC column, 60s refresh, infra/stables filtered
- LIVE PRICER FLAG: ACM FDV now ~$272k -> corridor net for 1M ACM = ~$232; the Bid Board's $500k Standard bid pays ~2x market (see chat flag)

## 0.11.1 — 2026-08-11
- Main menu restructured (Todd's order): Catalog · Crypto Market (-> /pages/crypto, NEW 2nd slot) · Aladdin's Castle (3rd) · Partner with Us · About Us; Locations item deleted, /pages/btc unpublished (content preserved). NOTE: crypto section is now NAV-LINKED — quiet launch over, counsel item now urgent

## 0.11.0 — 2026-08-11
- /pages/acm rebuilt as an owned-content mirror of aladdinscastle.xyz (hero, four tiles, contract address, mission, doxxed-dev/press/X/Telegram links, tokenomics) — LIVE; tokenomics corrected from the .xyz site's stale "40% dev allocation locked permanently" to the verified claim: 50.00% of total supply locked until July 4, 2027 (lock-record precision doctrine); added Bid Board cross-link
- Main menu: "Chipso" item renamed "Aladdin's Castle" -> /pages/acm (verified on live homepage, desktop+mobile); Chipso page unpublished (404s, content preserved)
- PRICING ENGINE drafted in MARKET-SPEC (Todd to ratify): corridor pricing — floor = on-chain simulated PoolExit%(lot), ceiling 95% FDV, strike = floor + k*(ceiling-floor), k~0.25 baseline adjusted by depth ratio / 14d vol / turnover / overhang / KRW temperature gate; flat 90% rejected (adverse selection); inputs public, weights proprietary; optimize flow*edge

## 0.10.1 — 2026-08-11
- ALL THREE PAGES PUBLISHED LIVE by Todd's explicit order (quiet launch, unlinked from nav): instarbrands.com/pages/crypto, /pages/meme-futures, /pages/acm-bid-board — all verified 200 with content rendering
- Publication gates: lifted by the author; counsel conversation REMAINS OPEN (upstairs-market/delayed-print framing); Derek's name + escrow address still absent from all pages (that gate holds)

## 0.10.0 — 2026-08-11
- SHOPIFY LIVE (hidden): claude-site-manager app installed on instar-brands.myshopify.com; token mint via client-credentials proven; publish.py upsert tool built; THREE pages created hidden — /pages/crypto, /pages/meme-futures, /pages/acm-bid-board
- $ACM Bid Board built: Standard tier (1M lots @ $500k valuation, net $450/lot) + Whale tier (10M+ lots @ $200k valuation, $200/million) — standing funded bids, 4-step hit-a-bid flow, dollars-for-readability/SOL-at-signing disclosure
- House-coin exemption RATIFIED: ACM exempt from 50 SOL floor, flat fee waived, 10% commission applies
- CONTRACT-001 AMENDMENT 1 sealed (prior anchor in history): settles under venue economics, seller nets $450; $100 pre-payment = sweetener (agreed by both parties)

## 0.9.1 — 2026-08-11
- Balance-gated menu RATIFIED: level menu is COMPUTED from the seller's verified on-chain balance (running sum as ladder builds; same level repeatable), capped by 500M/50% float, floored by 50 SOL notional; paste to browse, signature at escrow = the ownership proof. Notional-floor math flagged: at ACM's current FDV the first clearing level is ~50M coins (1M lot = dust); Contract One predates the spec

## 0.9.0 — 2026-08-11
- InstarLock BUILT (source complete, build pending toolchain): Anchor program at instarlock/ — post (firm quotes, coins vault at posting, freeze/mint-authority vetoes enforced ON-CHAIN) / lift (atomic match: strike SOL locks + contract goes irrevocable in one tx) / cancel (refund only after 7d quote life) / settle (permissionless crank: 98/2 coins, strike -10% -1.5 SOL to seller); economics baked as constants, no admin instructions, classic SPL only (transfer-tax coins excluded by construction)
- Name locked: InstarLock (Instar Brands) — clear with Lori; "SolStream" rejected (Streamflow conflict)
- Road-to-mainnet gates in instarlock/README.md: localnet tests -> devnet lifecycle -> 2 audits -> deploy + BURN upgrade authority -> TVL cap

## 0.8.0 — 2026-08-11
- ORDER BOOK ratified: users make the market (house never takes a side); 5 standard rungs (10/50/100/250/500M, max 50% float); FDV basis incl. locks excl. true burns; ladders priced in SOL; dual minimums (1M lot AND 50 SOL notional, both binding); FIRM BOOK both sides (seller coins escrow at posting w/ 7-day expiry; buyer SOL locks at lift; counters escrow-backed); locked-token indicative rule + lock-recipient-as-escrow playbook
- Seller commission LOCKED: 10% of cleared strike, deducted at settlement (venue language, never dealer)
- Escrow engine Phase 2 committed: own Anchor program, atomic match, bulletproof discipline (upgrade authority burned, dual audits, TVL cap, zero hot keys); name candidates Deadbolt/Strongbox/SOLock (NOT SolStream)
- Open to ratify: max-ask rule (<=95% of live FDV), quote-expiry dial (7d), engine name

## 0.7.0 — 2026-08-11
- futures/THESIS.md filed — the founding argument: two prices (shelf vs pallet), the venue sells certainty, seller/buyer taxonomies, the dev-as-buyer signal trade ("insider buying without the pump"), the term-structure data asset, named risks (incl. selective-disclosure theater + wash-trade tell for screening)

## 0.6.0 — 2026-08-11
- TWO-ASSET LAW ratified and locked: every contract touches exactly SOL + the underlying coin, nothing else ever; USD-settled-via-USDC flavor KILLED (decision context recorded — do not re-litigate)
- Treasury policy locked: all fee revenue stays in SOL, never swept to dollars; directional views live only in treasury + float, never the instrument menu
- Canon page copy + preview render updated to SOL-only

## 0.5.0 — 2026-08-11
- All three dials RATIFIED ("yes to all"): 1.5 SOL flat writing fee, 50 SOL minimum notional, 90-95% FDV strike band — MARKET-SPEC + canon page copy updated
- Draft page renders built for testing: futures/shopify/preview/{crypto_landing,meme_futures}.html (what the hidden Shopify pages will be, pending the API token)

## 0.4.1 — 2026-08-11
- Seller-pays doctrine RATIFIED and locked in MARKET-SPEC: no premiums to sellers after Contract One; seller compensates the market via strike discount + flat SOL writing fee

## 0.4.0 — 2026-08-11
- futures/MARKET-SPEC.md — the market spec: fee doctrine LOCKED (one flat SOL writing fee covers ALL expenses + 2% of the coin in-kind as the house float, carried at zero); two settlement flavors (SOL-settled / USD-settled via USDC escrow); 2-week rotating term; listing criteria (freeze/mint authority = hard vetoes); per-contract Streamflow escrow architecture
- Proposed dials awaiting ratification: 1.5 SOL flat fee, 50 SOL minimum notional, 90-95% FDV strike band

## 0.3.0 — 2026-08-11
- Shopify crypto section drafted (canon-deposit pattern): futures/shopify/ = source of truth for /pages/crypto + /pages/meme-futures on the Instar Brands store
- Publication gates recorded: counsel review, Aug 31 settlement (name + escrow address non-public until then), Todd's final approval on live preview
- .gitignore: .shopify.env / *.env — API credentials never ride the auto-push

## 0.2.0 — 2026-08-11
- CONTRACT-001 escrow recorded + verified on-chain: wallet DsP3…2BNH holds exactly 1,000,000 ACM (Solscan + independent RPC read)
- futures/records/contract_001.json — canonical terms record, SHA-256 sealed (anchor f7de3b38…)
- futures/tools/anchor.py — seal/verify hash anchors, amendment history preserved
- futures/watcher.py — read-only escrow watcher (INTACT/BREACH/RELEASING/RELEASED), hash-chained observation log, state JSON for the dashboard; first live run: slot 438678202, balance 1,000,000, INTACT

## 0.1.0 — 2026-08-11
- Repo seeded from aladdins-castle (full ACM programs + MTC engine, history preserved)
- futures/ charter: SOL meme coin futures program, design laws (KRW, HMAC, auto-push, read-only)
- CONTRACT-001 recorded: 1M $ACM, settles 2026-08-31 noon EST, $500k valuation ($500 flat), $100 premium paid, Phantom "Futures Contract" escrow — executed in X DM with @derekdlc
