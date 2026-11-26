<p align="center">
  <img src="docs/hero.png" alt="Revender finds the profitable lots in online liquidation auctions" width="100%">
</p>

Revender is a private tool for online liquidation auctions, where one auction can have hundreds of lots and only a few are worth buying. It reads the catalog, prices every item with AI, works out the highest bid that still leaves a profit and alerts me on my phone. After a win, it also writes the listings with AI and keeps track of expenses and sales.

- **In real use** since October 2026, on my own server.
- **Production setup:** Docker, two app replicas behind nginx, deploys without downtime, encrypted backups with restore drills and 534 automated tests.
- **My role:** I decided what it had to do, set the business rules and tested it in real auctions. Claude Code wrote the code, in about six weeks.
- **Stack:** Python, FastAPI, PostgreSQL, React, TypeScript and the Claude API.

## Screenshots

The app is in Spanish. These screenshots use a made-up auction house, products and prices.

**An auction, lot by lot:** current bid, recommended maximum bid, expected profit and what to do with each lot. Lots that declare a problem are discarded automatically.

<p><img src="docs/auction.png" alt="An auction in Revender, lot by lot" width="100%"></p>

**One lot:** the maximum bid already includes the auction fee, VAT and shipping, and the prices come from similar listings that Claude found.

<p><img src="docs/lot.png" alt="A lot in Revender with its maximum bid and similar listings" width="100%"></p>

## Why I built it

I built it to decide faster which lots to bid on. An auction can have hundreds of lots, and checking each one by hand means looking up what it sells for and working out what it would really cost after fees, VAT and shipping.

Once I win a lot, the same app writes the listings with AI, saves the link to each listing and keeps a record of expenses and sales.

## How it works

```mermaid
flowchart LR
    ext["Browser extension<br/>reads the auction catalog"] --> api["FastAPI backend"]
    api --> db[("PostgreSQL<br/>data and job queue")]
    db --> worker["Worker"]
    worker -->|"comparable prices"| claude["Claude API<br/>web search"]
    worker --> calc["Rules and bid calculator"]
    calc --> alerts["Phone alerts"]
    api --> web["React web app"]
```

1. **Read the catalog.** A browser extension sends the title and details of every lot to Revender from my own browser.
2. **Filter out the risky lots.** Lots whose listing declares any problem (broken, incomplete, connectivity issues…) are discarded automatically.
3. **Value every item.** Claude searches the web for comparable listings, and fixed rules check every price before it's used. When there are no comparables, Claude's own estimate is used but marked as provisional.
4. **Work out the maximum bid.** A calculator adds the auction fee, VAT and shipping, runs pessimistic scenarios and returns the highest bid that still leaves the margin I want.
5. **Alert me.** I get a phone notification for the lots worth bidding on, and another one 30 minutes before they close.
6. **After winning.** Revender tracks payment and collection, and shows the real profit of every lot once it's sold.

## Problems I hit and how they were fixed

- **The AI accepted wrong prices.** A code review found it reading "128 GB" as €128 and a €199 repair as the price of a phone. Since then every price goes through fixed rules before it counts.
- **Batches that looked stuck.** After about 100 minutes without results, the app cancelled several batches and carried on in immediate mode, which costs almost twice as much. They were actually almost done, so part of the work was charged twice. Now a batch never switches mode on its own: it waits until it's processed (up to 24 hours), and I can skip the wait by hand.
- **A generic warning read as "broken".** The auction house adds "may be broken, dirty or incomplete" to many lots, and the AI treated all of them as broken. It became "unchecked return", and later I decided to discard those lots altogether.
- **Finished auctions that looked open.** The auction site reused an old page for a new auction, and Revender moved the closing date a week later. Now an auction stays closed once its catalog says it's finished or its closing time has passed.
- **The server ran out of memory during a deploy.** The new replicas started while a browser on the server was already using swap, and the server lost its network. Now the deploy checks free memory first and refuses to run with less than 1.2 GB.

## My decisions

I use Revender in real auctions and turn what I see into rules:

- **Analyse every lot,** not only the ones matching keywords.
- **Discard any lot that declares a problem,** even whole pallets. Damage to the box doesn't count, and lots I saved by hand are never discarded.
- **Coverage over strict evidence.** In the first real auction only 25 of 152 searched products got a price, because Claude gave most prices without a quote that contained the amount. I chose to accept those prices when the missing quote was the only problem, and to accept a price with one comparable instead of five.
- **Count €30 of bulky shipping per item** when the auction charges it.
- **Default minimum selling price:** 30% profit over what the lot cost, after marketplace fees.
- **The AI doesn't count as a cost** in each lot's profit for now, because it runs on free API credits.
- **"Closes soon" means 30 minutes,** not a day before the end.
- **Cut what I don't use:** packs, file imports and eBay prices were removed after checking in my data that I had never used them.

## Technical details

<details>
<summary><b>How Revender works inside</b> (click to open)</summary>

<br>

**Jobs that survive restarts.** Reading catalogs, pricing items and sending alerts are background jobs in a queue stored in PostgreSQL. Workers take jobs with `SELECT … FOR UPDATE SKIP LOCKED` and hold them with a lease and a token, so no job runs twice and the job of a crashed worker is picked up again. A scheduler starts the jobs that run on their own, like following an auction or the nightly clean-up, even when nobody has the web app open.

**AI with guardrails.**
- The AI runs on Claude API credits. Whole auctions are priced through the Batch API, which uses about half the credits of immediate calls, unless they close too soon to wait for it. Six auctions with 5,405 lots were sent for analysis at once.
- Every AI call reserves its estimated cost before it runs and is logged. Daily, monthly and per-lot limits block any call that would go over them, and I get a warning at 80% of the daily and monthly ones.
- The SDK's automatic retries are off, so the queue decides when to retry and no call is charged twice by accident.
- A price only counts if the cited text has a full euro amount. Storage sizes, repair quotes, monthly payments, "from" prices, accessories and bundles are rejected.

**Money logic.**
- What isn't known stays unknown: a missing value is `null` and makes the result provisional or blocks it. It never becomes zero.
- The bid calculator tries a grid of bids and checks pessimistic scenarios before recommending the highest safe one.
- Bids that are open at the same time reserve capital, so I never commit more money than I have.
- Every analysis is saved once and never edited. It keeps the method version, a hash of its inputs and the comparables it used, so any number can be traced back.

**Running in production.**
- Docker Compose on a VPS: nginx in front of two app replicas, a worker and PostgreSQL. Access goes through two logins or a private Tailscale network, and I get a phone alert when someone logs in.
- Deploys don't take it down: a script runs the tests, builds an image tagged with the commit, migrates the database and replaces the replicas one at a time. It can roll back to any previous version and refuses to start if the server is short of memory.
- The database user has no admin rights, secrets live outside the repository and the Claude API key is stored encrypted.
- Backups are encrypted, copied to my NAS and checked with full restore drills.

**Testing.** 534 automated tests (unit tests and integration tests against a real PostgreSQL), end-to-end tests in a real browser and tests for the browser extension.

**How it was built.** With Claude Code, in about six weeks and 183 commits. Every decision is recorded in a decision log with 125 entries, and the code was reviewed by a second AI model, whose findings were fixed and tested.

| Part | Technology |
| --- | --- |
| Backend | Python, FastAPI and SQLAlchemy 2 |
| Database and job queue | PostgreSQL 17 |
| Frontend | React 19, TypeScript and Vite |
| AI | Claude API with web search and the Batch API |
| Capture | Browser extension (Manifest V3) |
| Hosting | Docker Compose, nginx and Tailscale on a VPS |
| Alerts | Push notifications with ntfy |

</details>

## About the code

The code is private because it's a personal tool tied to my own buying and selling.
