# sync-gmail

Fetch HDFC Bank and SBI Card transaction emails (all SBI credit cards: SimplySAVE and Eternal) from Gmail and push them to the finance tracker's staging area for review.

## Steps

### 1 — Read configuration
The app URL and optional API key come from environment variables. Read them now:
- `FINANCE_TRACKER_URL` — base URL of the deployed app (e.g. `https://finance-tracker.onrender.com`). If not set, use `http://localhost:5000`.
- `SYNC_API_KEY` — optional; if set, include it as the `X-Sync-Key` request header.

The mobile app's Worker is staged separately: Render forwards the same batch to it server-to-server after this skill's single POST (see step 5). This skill never calls the Worker directly.

### 2 — Get last sync date
Call `GET $FINANCE_TRACKER_URL/api/gmail/status` with the `X-Sync-Key` header. Parse `lastSyncedAt` from the response to build the `after:YYYY/MM/DD` Gmail query clause.
- If null, default to `newer_than:90d`.

### 3 — Search Gmail for transaction emails
Use the Gmail MCP `search_threads` tool with **three separate queries** (adjust the `after:` date from step 2):

**Query A — HDFC debits & UPI:**
```
from:alerts@hdfcbank.bank.in (debited OR "UPI txn") $AFTER_CLAUSE
```

**Query B — HDFC ATM / cash withdrawals** (different email format, not caught by query A):
```
from:alerts@hdfcbank.bank.in "ATM withdrawal" $AFTER_CLAUSE
```

**Query C — SBI Card transactions (every SBI credit card):**
```
from:onlinesbicard@sbicard.com ("spent on your SBI Credit Card" OR subject:"Transaction Alert from SBI Card") $AFTER_CLAUSE
```
The subject clause is there so a transaction alert worded differently (for example a UPI payment on the RuPay version of the Eternal SBI Card) is still fetched and then handled by the Type 1 rules below, instead of never being seen.

Run all three. Deduplicate by thread ID. Call `get_thread` on every unique thread (both banks bundle alerts into mega-threads; `search_threads` silently truncates them). Fetch up to 50 threads per query.

### 4 — Parse each message into a transaction

Determine the message type first, then extract fields.

---

#### Type 1 — SBI Card transaction (`from:onlinesbicard@sbicard.com`)

The user has more than one SBI credit card (SimplySAVE, and the Eternal SBI Card added in Nov 2026). Every card's alerts come from this same address in the same format; only the `ending NNNN` digits differ, and those digits are what route each transaction to the right card. Never guess which card an alert belongs to and never hard-code a card's digits in this file: the app's Cards tab is the source of truth, and the server matches `cardLast4` against it.

Body looks like:
```
Rs.1,234.56 spent on your SBI Credit Card ending 4321 at NationalHighwaysA on 08/08/26.
Trxn. not done by you? Report at https://sbicard.com/Dispute
```

- **Amount** — match `Rs.<digits>` before the word `spent`, strip commas, ×100 → paise
  - `Rs.1,234.56` → `123456`
- **cardLast4** — match `ending (\d{4})` → `"4321"`. **This field is what routes the transaction to the card**, so never omit it for SBI messages.
- **Merchant / Description** — match `at <MERCHANT> on <date>` → `NationalHighwaysA`
- **Date** — match `on (\d{2})/(\d{2})/(\d{2})` at the end. This is **DD/MM/YY** (Indian format), not MM/DD/YY. `08/08/26` → `2026-08-08`.
  - Prefer this over the email's `date` header — the alert can arrive a day after the swipe.
  - If the body date can't be parsed, fall back to the message `date` field.
- **Category** — same keyword rules as below.
- **externalId** — message `id`.

**Alert in an unfamiliar format:** if a message from this sender is clearly a transaction (an amount and `ending (\d{4})` are both present) but doesn't fit the `spent on ... at ... on DD/MM/YY` pattern, for example a UPI payment on the Eternal card's RuPay version, stage it anyway when you can read the amount, the card digits and a merchant or payee name (date from the body if present, else the message `date`). If you can't read all three, skip it and list it under a **Needs a look** line in the report (date, amount if visible, card ending) so a new format gets noticed instead of silently dropped.

**Skip an SBI message if:**
- It says `credited to your SBI Credit Card` (refund/reversal, or Eternal SBI Card cashback credited to the statement) rather than `spent on`
- Subject or body is about a **payment received** on the card (`Payment of Rs.X received`, `payment towards your SBI Card`) — bill payments are tracked in the app by marking a statement paid, not as transactions
- It's a statement-generated notice, reward-points update, EMI-conversion offer, or OTP

---

#### Type 2 — HDFC ATM withdrawal (snippet contains `ATM withdrawal` or `for ATM`)
- **Amount** — match `Rs <digits>` (space after Rs, not dot) or `Rs.<digits>`, strip commas, ×100 → paise
  - `Rs 10000.00` → `1000000`
- **Description** — always `"Cash Withdrawal"`
- **Category** — always `Miscellaneous`
- **Subcategory** — omit (no confident mapping; ATM withdrawal is not one of the keyword rules)
- **Date** — message `date` field → `YYYY-MM-DD`
- **externalId** — message `id`
- **cardLast4** — omit (this is a bank account, not a credit card)

---

#### Type 3 — All other HDFC debits

**Amount** — match `Rs.<digits>` or `INR <digits>` (strip commas, ×100 → paise):
- `Rs.353.58` → `35358`
- `Rs.1,180.00` → `118000`

**Merchant / Description** — use these rules in order:
1. UPI pattern: `to VPA <vpa_address> <MERCHANT NAME> on` — capture MERCHANT NAME
   - `debited from account 1366 to VPA payzomato@hdfcbank ZOMATO on 14-04-26` → `ZOMATO`
2. Debit card pattern: `at <MERCHANT NAME> on <date>` or `at <MERCHANT NAME> at`
   - `debited from your HDFC Bank Debit Card ending 3482 at CLAUDE.AI SUBSCRIPTION on` → `CLAUDE.AI SUBSCRIPTION`
3. Fallback: use the email subject, trimmed.

**cardLast4** — omit. HDFC alerts are for the bank account and debit card; the `ending 3482` in a debit-card alert is **not** a credit card and must not be sent as `cardLast4`.

**Date** — message `date` field (ISO 8601) → `YYYY-MM-DD`.

**externalId** — message `id`.

---

### Merchant name casing (applies to all types)

Only title-case a merchant name **if it is entirely uppercase**. Otherwise leave it exactly as the bank sent it.

- `ZOMATO` → `Zomato`
- `COSMO PROFILE SALONS` → `Cosmo Profile Salons`
- `NationalHighwaysA` → `NationalHighwaysA` (already mixed case — do **not** mangle it to `Nationalhighwaysa`)

### Merchant name overrides

Apply category classification first using the original merchant/VPA name (so the keyword rules below still match), then replace the description with these overrides for the final staged value:

- Merchant name contains `daalchini` (any spelling variant, e.g. `Daalchini`, `Dalchini`) → description `Office Vending Machine`. Category stays `Food`, subcategory `Cafe/Restaurant` (matched via the `daalchini` keyword before the override).
- Merchant name is `Mishra pan shop` (case-insensitive) → description `C`.
- Merchant name is `Balavendra Singh` (case-insensitive, any spelling variant) → description `Office Parking`. Category `Amenities`, subcategory `Car Expenses` (this is a parking expense, matched via the `parking` keyword — not the default `Miscellaneous`).
- Merchant name is `Blinkit Commerce Private Limited` (case-insensitive) → description `Blinkit`. Category `Miscellaneous`, subcategory `Quick Commerce` (reclassified — matched via the `blinkit` keyword, which lives under Miscellaneous now, not Food).
- Merchant name is `Umesh general store` (case-insensitive) → description `C`.
- Merchant name is `Chandan Kumar` (case-insensitive) → description `C`.
- Merchant name is `Umesh Parsad` (case-insensitive, any spelling variant) → description `C`.

### Category

Map to one of exactly these 4 values (case-sensitive): `Food`, `Entertainment`, `Amenities`, `Miscellaneous`

Keyword rules (case-insensitive on the merchant name):
- **Food**: swiggy, zomato, mcdonald, pizza, domino, restaurant, cafe, food, biryani, burger, kfc, starbucks, daalchini
- **Entertainment**: netflix, hotstar, spotify, bookmyshow, prime video, apple services, youtube, disney, movie, game
- **Amenities**: jio, airtel, bsnl, internet, broadband, electricity, gas, recharge, dth, water, bill, hospital, clinic, doctor, pharmacy, medical, apollo, medplus, gym, salon, ola, uber, rapido, metro, petrol, fuel, parking, nationalhighways, fastag, toll
- **Miscellaneous**: blinkit, zepto, instamart, swiggy instamart (quick commerce), amazon, flipkart, shopping, hotel, flight, irctc, and everything else not matched above

**Zepto VPA fallback**: for a UPI transaction, if the merchant name itself doesn't match `zepto` but the VPA address does (case-insensitive, e.g. `zepto.easebuzz@axisbank`, `zeptonow.easebuzz@kotakpay`), still classify as Miscellaneous > Quick Commerce — Zepto settles through multiple legal-entity names (e.g. `Commodum Groceries Private Limited`) that don't contain "zepto" themselves. Keep the merchant name from the parenthetical as the description; only the category/subcategory classification uses the VPA.

### Subcategory

Entertainment never gets a subcategory. For the other three categories, set an optional `subcategory`
field — but only when the merchant name confidently matches one of these keyword rules (case-insensitive):

- Food > **Home Delivery**: zomato, swiggy (not "swiggy instamart" — that's quick commerce, below)
- Food > **Cafe/Restaurant**: mcdonald, pizza, domino, restaurant, cafe, biryani, burger, kfc, starbucks, daalchini
- Miscellaneous > **Quick Commerce**: blinkit, zepto, instamart, swiggy instamart
- Amenities > **Subscriptions**: jio, airtel, bsnl, internet, broadband, dth, recharge
- Amenities > **Car Expenses**: petrol, fuel, parking, nationalhighways, fastag, toll
- Amenities > **Self-Care**: gym, salon

If the merchant doesn't confidently match one of the rules above — even ones that matched a *category*
keyword (e.g. electricity, gas, water, bill, hospital, clinic, doctor, pharmacy, medical, apollo, medplus,
ola, uber, rapido, metro, or anything landing in Miscellaneous's "everything else") — omit the
`subcategory` field entirely. Do not guess. Leave it for the user to fill in during review.

### Universal skip rules

Skip a message if **any** of these hold:
- Amount cannot be parsed (no Rs./INR amount found)
- The snippet contains `credited` but NOT `debited` (refunds/incoming)
- Subject contains `OTP`
- Subject matches `Toll Paid Rs.X from FASTag Wallet` AND amount ≤ Rs.100 (10000 paise)
- Account balance / e-mandate / forex markup fee alerts
- FASTag recharge success notifications
- Merchant/narration contains `anthropic` or `claude` (e.g. `ANTHROPIC* CLAUDE SUB`, `CLAUDE.AI SUBSCRIPTION`) — the Claude subscription is already tracked in the app's Subscriptions section, so staging it would double-count

### ⚠️ Credit card bill payments — skip these

When you pay the SBI Card bill from your HDFC account, HDFC sends a normal debit alert. Staging it would **double-count** every card transaction you already imported (once as the SBI swipe, again as the lump-sum payment).

**Skip any HDFC debit whose merchant/VPA/narration matches (case-insensitive):**
- `sbicard`, `sbi card`, `sbi cards`
- `cc payment`, `credit card payment`, `card payment`
- `billdesk` **combined with** any of the above

The card's outstanding balance is derived from its own transactions, so nothing is lost by skipping the payment. Mark the statement paid in the app's Cards tab instead.

### 5 — POST to the staging API

Batch all parsed transactions in a single request to the **staging** endpoint (not sync):

```
POST $FINANCE_TRACKER_URL/api/gmail/stage
Content-Type: application/json
X-Sync-Key: $SYNC_API_KEY   ← only if SYNC_API_KEY is set

{
  "transactions": [
    { "amount": 35358, "description": "Zomato", "category": "Food", "subcategory": "Home Delivery", "date": "2026-04-14", "externalId": "19d8a285d3b1bd18" },
    { "amount": 123456, "description": "NationalHighwaysA", "category": "Amenities", "subcategory": "Car Expenses", "date": "2026-08-08", "externalId": "19d8a285d3b1bd19", "cardLast4": "4321" },
    { "amount": 89900, "description": "Amazon", "category": "Miscellaneous", "date": "2026-08-09", "externalId": "19d8a285d3b1bd20" }
  ]
}
```

`cardLast4` is optional and must be exactly 4 digits when present. At commit time the server looks it up against the `cards` table and links the expense to that card. If no card with those digits exists yet, the transaction still imports — just unlinked — so add the card in the app's **Cards** tab first for it to be routed. When the report shows an SBI card ending that isn't in the Cards tab, call that out so the user can add it.

`subcategory` is optional too — omit it entirely rather than guessing when no keyword rule confidently applies (see the third example above, an Amazon purchase with no confident subcategory match).

The response includes a `mobile` field reporting whether Render's server-to-server forward to the mobile app's Worker succeeded (`{"staged": N, "total": N}`) or failed (`{"error": "..."}`). A `mobile` error does not mean the sync itself failed — the Render stage always succeeds independently — but call it out when reporting results.

### 6 — Report results

Print a summary like:
```
✅ Gmail sync staged for review
   Fetched : 42 emails  (HDFC 30, SBI Card 12: ending 4321 ×8, ending 8765 ×4)
   Staged  : 12 new transactions
   Mobile  : forwarded (12 staged) — or: forward failed: <error>
   Skipped : 30 (already in DB, duplicates, or card bill payments)
   Needs a look : 0 SBI alerts in an unfamiliar format (list date / amount / card ending for each)

Open the finance tracker and click "Sync Gmail" to review and approve.
```

If the request fails, show the error message from the response body.
