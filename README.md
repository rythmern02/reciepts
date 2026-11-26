

# Receipts

**Every Solana token has a receipt.**

Paste a Solana token and get a one-page evidence card in under ten seconds: who the team is, what they shipped, whether they're still shipping, and where the money went. Every line links to its source.

[X @receipts_sol](https://x.com/receipts_sol) · Built for the Solana Request for Startups



---

## 1. What this is and who it's for

Receipts turns any Solana startup token into a single evidence card with five sections: **Team, Work, Pulse, Money, Wallet**. Each line on the card carries one of four statuses (Verified, Found, Not found, Disputed), a link to its source, and the time it was read. The headline is an **evidence level** (Strong, Partial, Thin) that says how much of the card can be checked. It is never a buy or sell rating.

It's for three people:

- **Traders** who have about a minute before a buy and want to know if there's a real team behind the ticker.
- **Founders** who want to prove they're real and stand apart from wrapper tokens, by claiming their receipt.
- **Holders** who already bought and want to be told when the team goes quiet.



## 2. Story & inspiration

Solana's Request for Startups asked for discovery tools that show founder history, shipped work and repository activity instead of a social feed. Startup tokens rarely fail fast. They fail slowly: the raise happens, the token trades, and the team quietly stops building. Every scanner we tried answered "is the contract safe?" None answered "is anyone still working on this?" Receipts started as the card we wanted open next to every chart.

## 3. Problem

The fast failure is solved. Free scanners already show mint authority, liquidity, holder concentration and deployer history in seconds.

The slow failure is not. Before buying a startup token, a careful trader has to answer four questions by hand:

1. Is the founder a real person with a history of shipping?
2. Is the code real, and is anyone still committing to it?
3. Where did the raised money go, and is the team selling?
4. Has this team launched tokens before, and what happened to them?

That means a block explorer, GitHub, X and the launchpad page: six tabs and roughly twenty minutes. Most traders decide in under a minute, so they skip it.

## 4. Solution

One lookup, one card, every line sourced.

- **Look up** by mint address or ticker. Ticker lookups are resolved through Jupiter's verified token list, so a squatter using the same ticker never wins.
- **Read** the chain, the market, the repository and the live site in parallel, and watch each source report back live.
- **Print** a receipt with a permanent link whose preview image is the card itself, so pasting it into X or Telegram shows the evidence.
- **Watch** a token and get alerted when Pulse drops to Quiet or liquidity moves sharply.
- **Claim** (founders) with a wallet signature, a DNS TXT record, or a GitHub proof. Claimed lines move from Found to Verified. Verification is free and never sold.
- **Dispute** any line with a counter-source. It shows Disputed until reviewed.



## 5. How it works

1. **Resolve.** Input becomes a mint. Tickers go through Jupiter's verified list first, then DexScreener ranked by 24h volume on SOL/USDC/USDT pairs.
2. **Collect.** Collectors run in parallel, each with a hard timeout:
  - **Chain** (Helius RPC + DAS): metadata, mint and freeze authority, top holders, the deployer (fee payer of the mint's very first transaction), and the deployer's earlier launches. A token only counts as an earlier launch if the same wallet paid for its creation, earlier.
  - **Market** (DexScreener): price, liquidity, market cap, volume, on canonical quote pairs only.
  - **Links** (DexScreener profile + CoinGecko): website, GitHub, X.
  - **Repository** (GitHub REST): commits, distinct authors and releases over 12 weeks, repo age, burst detection.
  - **Live site** (HTTP): reachability and status.
3. **Normalise.** Every finding becomes a line: status, text, source link, read time. No source, no line.
4. **Summarise.** A short summary per section, written only from sourced lines. Deterministic by default; optional Claude summaries follow the same rule.
5. **Score evidence.** Strong needs at least 70% of lines sourced and real evidence in Team or Work.
6. **Render & cache.** Web page, OG card image, Telegram message. Cached receipts return in under a second; fresh ones typically build in 1 to 5 seconds.



## 6. Target users


| User                           | Their moment                                              | What Receipts gives them                                 |
| ------------------------------ | --------------------------------------------------------- | -------------------------------------------------------- |
| Trader                         | Sees a startup token on X or Telegram, has about a minute | A card with a plain evidence level and links to check it |
| Founder                        | Launching, or about to                                    | A claimed, verified receipt to post at launch            |
| Holder                         | Already bought, checks back weekly                        | A watchlist with alerts when the team goes quiet         |
| Launchpads & terminals (later) | Listing pages and token panels                            | An embeddable, neutral evidence card                     |




## 7. Features

- Five-section evidence card with four statuses, per-line sources and read times
- Evidence level headline (Strong / Partial / Thin), never a buy/sell rating
- Live lookup with streamed progress (server-sent events) and a real-time 3D printer that prints the actual receipt
- Ticker-squatter protection via Jupiter's verified list; verified tokens get the bare-ticker link (`/t/jup`), others get ticker plus mint prefix
- Permanent links with generated OG card images
- Pulse: 12-week activity bars from real commits and releases, with burst flagging
- Deployer history: origin transaction, creation date, earlier launches and how many still trade
- Founder claim: ed25519 wallet signature, DNS TXT, GitHub proof, X proof
- Disputes with counter-source and a public change log per receipt
- Watchlist with alerts (Telegram and web), scheduled refresh endpoint
- Graveyard of hand-reviewed failed tokens, frozen at the raise
- Telegram bot (webhook or long-polling)
- JSON API and streaming API
- Fully responsive, keyboard accessible, respects reduced motion



## 8. Addresses & revenue

- **On-chain addresses:** none. Receipts deploys no custom program and issues no token. It only reads public chain data. If a program or attestation account is deployed later, its address will be listed here.
- **Revenue to date:** none. Lookups are free. See the business model below for how revenue is planned.



## 9. Sponsor & partner integrations

These are technical integrations with public APIs, not sponsorships or endorsements.


| Integration                 | Used for                                                                       |
| --------------------------- | ------------------------------------------------------------------------------ |
| Solana                      | Everything is read from Solana mainnet                                         |
| Helius                      | RPC, DAS (`getAsset`, `getAssetsByAuthority`) and enhanced transaction history |
| Jupiter                     | Verified token list for safe ticker resolution and the "verified" line         |
| DexScreener                 | Market data and project profiles (display only)                                |
| CoinGecko                   | Project links (GitHub, website, X)                                             |
| GitHub REST                 | Repository activity for Work and Pulse                                         |
| Telegram Bot API            | The bot and watchlist alerts                                                   |
| Anthropic Claude (optional) | Section summaries, constrained to sourced facts                                |
| ElevenLabs                  | Voiceover for the demo video only                                              |




## 10. Tech stack

- **App:** Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Framer Motion
- **3D:** three.js, React Three Fiber 9, drei
- **Chain:** `@solana/web3.js`, Helius RPC/DAS, `tweetnacl` + `bs58` for signature checks
- **Images:** `next/og` for card images
- **Storage:** JSON file store behind a narrow interface (swap for Postgres in production)
- **Bot:** Telegram Bot API
- **Demo video:** Playwright (screen recording), Remotion (composition), faster-whisper (local caption timing), ffmpeg



## 11. Architecture

```mermaid
flowchart LR
  U[Web / Telegram / API] --> R[Resolve<br/>mint or ticker]
  R -->|Jupiter verified list| R
  R --> C{Collect in parallel}
  C --> CH[Chain<br/>Helius RPC + DAS]
  C --> MK[Market + profile<br/>DexScreener]
  C --> LK[Links<br/>CoinGecko]
  LK --> GH[Repository<br/>GitHub]
  LK --> WS[Live site<br/>HTTP]
  CH & MK & GH & WS --> N[Normalise<br/>status + source + time]
  N --> S[Summarise<br/>sourced facts only]
  S --> E[Evidence level]
  E --> ST[(Store / cache)]
  ST --> P[Receipt page]
  ST --> OG[OG card image]
  ST --> TG[Telegram card]
  ST --> W[Watchlist refresh<br/>→ alerts]
```



Claims, disputes and watch entries are written to the same store and reflected on the receipt immediately.

## 12. Competitors


| What exists                                  | What it covers                                         | What it leaves out                              |
| -------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------- |
| Token scanners (RugCheck and similar)        | Mint/freeze authority, liquidity, holder concentration | Anything about the people or the product        |
| Deployer-reputation scanners                 | A deployer's past launches and rug rate                | Code, founder, life after launch                |
| Trading terminals (GMGN, Axiom and similar)  | Safety panel and dev-wallet sells next to the chart    | Built for memecoin speed, not judging a company |
| Wallet-cluster maps (Bubblemaps and similar) | Which holders are connected                            | Nothing on the team or its work                 |
| Launchpad vetting                            | Review of their own listings                           | Not neutral about their own launches            |


Receipts reuses the wallet checks as one section and spends its effort on what nobody shows: the team, the work, and the money after the raise. It is neutral across launchpads, which no launchpad can be.

## 13. Go to market

1. **Fill the shelves.** Pre-build receipts for every live startup token on the first launchpads covered, plus a graveyard of well-known failures.
2. **Launch thread.** "We pulled receipts on every startup token on Solana", led with findings from our own data.
3. **Founders first.** Send every founder with a strong receipt their card and a claim link. They have a reason to repost.
4. **Telegram groups.** Add the bot to active trading groups with admin permission.
5. **Embeds.** Offer the card to launchpads and terminals as a neutral, embeddable source.

The one number that matters is receipts shared per week, because sharing is both the value and the growth.

## 14. Business model

- **Free forever:** lookups.
- **Pro for holders:** watchlist alerts and history, around $10 to $20 a month.
- **API and embeds:** for launchpads and terminals, priced by volume.
- **Referral fees:** from trade links, once a buy action exists.
- **Never:** charging founders for verification or placement.



## 15. Roadmap


| Stage | Scope                                                                                                                                                                                                    | Status                                            |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| P0    | Lookup by address, five sections, statuses and sources, cached and fresh receipts, permanent links with card images, Telegram bot, wallet section, work and pulse, money, not-advice notice and disputes | Done                                              |
| P1    | Founder claim (GitHub, X, DNS, wallet), watchlist and Telegram alerts, graveyard, ticker lookup                                                                                                          | Done (graveyard entries are added by an operator) |
| P1    | Lookup by pasting an X post link; X bot that replies when tagged                                                                                                                                         | Planned                                           |
| P2    | Public API and embeddable card for launchpads and terminals                                                                                                                                              | API live, embed planned                           |
| P2    | Verified claims written on-chain as attestations                                                                                                                                                         | Planned                                           |
| P2    | Buy button via a shareable Solana Action link                                                                                                                                                            | Planned                                           |
| Infra | Postgres store, job queue for collectors, per-launchpad adapters for treasury and raise terms                                                                                                            | Planned                                           |




## 16. Team

> **TODO:** add team members, roles and links before publishing.

- Contact: [X @receipts_sol](https://x.com/receipts_sol)



## 17. Run locally

Requirements: Node 20+ (tested on Node 24).

```bash
git clone https://github.com/rythmern02/reciepts.git
cd reciepts
npm install
cp .env.example .env.local   # then add your keys
npm run dev                  # http://localhost:3000
```

Environment variables (all optional; the app degrades gracefully without them):


| Variable               | Why                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------ |
| `HELIUS_API_KEY`       | Recommended. Deployer history, holders and DAS metadata. The public RPC rate-limits these calls. |
| `SOLANA_RPC_URL`       | Use any RPC instead of Helius                                                                    |
| `GITHUB_TOKEN`         | Raises GitHub's limit from 60 to 5,000 requests an hour                                          |
| `NEXT_PUBLIC_BASE_URL` | Public base URL used in shared links                                                             |
| `TELEGRAM_BOT_TOKEN`   | Enables the bot                                                                                  |
| `ANTHROPIC_API_KEY`    | Optional Claude summaries                                                                        |


Other scripts:

```bash
npm run build && npm run start   # production
npm run seed                     # pre-build receipts for a few live tokens
npm run bot                      # Telegram bot via long polling
```

For the Telegram webhook instead, point `https://api.telegram.org/bot<TOKEN>/setWebhook?url=<BASE>/api/telegram` at your deployment. Point a cron at `/api/cron/refresh` to refresh watched tokens and send alerts.

## 18. Verify / tests

There is no automated unit-test suite yet. To verify a build:

```bash
npx tsc --noEmit        # type-check
npm run build           # production build must succeed
npm run start
```

Then smoke-test against live mainnet data:

```bash
curl "http://localhost:3000/api/receipt?q=JUP"            # full receipt JSON
curl -N "http://localhost:3000/api/receipt/stream?q=JUP"  # streamed stages
curl -o card.png "http://localhost:3000/t/jup/opengraph-image"
```

Every line in the returned receipt should either link to a source or have status `not_found`.

## 19. Repo layout

```
src/
  app/                    Next.js routes
    api/receipt/          lookup + streaming (SSE) endpoints
    api/claim/            claim challenge + verification
    api/watch, dispute, graveyard, telegram, cron/refresh
    t/[slug]/             receipt page + OG card image
    claim/, watch/, graveyard/
  components/             UI, incl. three/ (3D printer + receipt texture)
  lib/
    engine/               build-receipt, normalise, summarise, evidence, pulse, claim, watch
    engine/collectors/    onchain, market, coingecko, jupiter, repo, site
    solana.ts             RPC/DAS/enhanced-history reads
    store.ts              persistence (JSON file, swappable)
    telegram.ts, bot-handler.ts
scripts/                  seed, Telegram polling bot, icon generation
public/                   static assets (banner, icons)
video/                    demo video: Playwright recorder, Remotion project, timing scripts
```



## 20. Security notes

- **Secrets** live in `.env.local`, which is gitignored. Never commit API keys; rotate any key that was ever shared in plain text.
- **No custody, no transactions.** Receipts never asks for funds. Wallet claims are a message signature only, verified server-side with ed25519.
- **Claims are single-use** nonces tied to one token. Identity links must be self-published; Receipts never unmasks anonymous founders.
- **Outbound fetches** (sites, GitHub, X proofs) have hard timeouts. Note that site checks fetch user-provided URLs; deploy behind egress controls if you're worried about SSRF to internal networks.
- **Disputes require a valid counter-source URL.** There is no auth on dispute or watch endpoints yet; add rate limiting before a public launch.
- **Evidence rules:** no source, no line; "Not found" is never an accusation; the card never says scam, rug or fraud.
- Not investment advice.



## 21. License

> **TODO:** choose a license (for example MIT or Apache-2.0) and add a `LICENSE` file. Until then, all rights are reserved by default.

