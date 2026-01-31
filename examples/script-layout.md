# Script Implementation Checklist

A reference checklist for implementing the three scripts in this pricing toolkit. Adapt to your stack (Node.js, Python, Swift, etc.).

---

## audit-from-csv

**Purpose:** Compare exported ASC prices to your tier rules; identify territories that are off.

**Input:** Folder of CSVs (one per product), exported from ASC "Prices in places".

**Output:** `audit-report.json` + `audit-report.txt` (human-readable).

### Implementation checklist

- [ ] Parse CSV files
  - Handle UTF-8 BOM
  - Handle commas in quoted fields
  - Map headers to columns (territory, currency, price, etc.)
- [ ] Load tier rules
  - Base prices per currency
  - Multipliers per tier
  - Territory → tier mapping
- [ ] For each row, compare actual price to expected
  - Calculate expected = base × multiplier
  - Check if actual is within tolerance (e.g. ±10%)
  - Flag if not ending in .99 (or your psychological pricing rule)
- [ ] Output results
  - JSON for programmatic use
  - TXT for human review

---

## report-non-49-99

**Purpose:** Filter audit results to only those needing .99 normalization.

**Input:** `audit-report.json` from previous step.

**Output:** `report-non-49-99.json` + `report-non-49-99.txt`.

### Implementation checklist

- [ ] Load audit report
- [ ] Filter to entries where price does not end in .99
  - Or your custom rule (e.g. .49, whole numbers for certain currencies)
- [ ] Output filtered list
  - Include: product, territory, current price, expected price, currency

---

## fix-from-non-49-99

**Purpose:** Set correct prices via ASC API for entries in the report.

**Input:** `report-non-49-99.json`.

**Output:** Checkpoint file + failures file.

### Implementation checklist

#### API setup
- [ ] Generate JWT for ASC API
  - ES256 algorithm
  - Issuer ID, Key ID, private key (.p8)
  - Token lifetime ~20 min; refresh as needed
- [ ] Add delay between requests (300–500 ms)
- [ ] Handle 429 rate limits
  - Back off (e.g. 60 s)
  - Retry with exponential backoff

#### Price point fetching
- [ ] Fetch price points for subscription + territory
  - `GET /subscriptions/{id}/pricePoints?filter[territory]={TERRITORY}&limit=200`
- [ ] **Follow pagination** — always follow `links.next` until exhausted
- [ ] Cache results (optional, 24h TTL)
  - Provide `--no-cache` flag to bypass

#### Price selection
- [ ] Find best .99 price within tolerance
  - Primary: within 10% of tier expected
  - Fallback: within 40%, but also 80–120% of current (no slashing/overcharging)
  - Last resort: any .99 within 80–120% of current
- [ ] If no valid price found, write to failures file

#### Price setting
- [ ] Set price via API
  - `POST /subscriptionPrices` with subscription, price point, territory
- [ ] Handle "already set" as success (idempotent)

#### Checkpoint & failures
- [ ] After each success, append `product:territory` to checkpoint file
- [ ] On startup, load checkpoint and skip already-done entries
- [ ] Provide `--no-resume` flag to start fresh
- [ ] Write failures to separate file
  - Include: product, territory, current price, desired price, currency, reason

#### CLI flags (suggested)
- [ ] `--dry-run` — show what would be done, no API writes
- [ ] `--execute` — actually set prices
- [ ] `--no-resume` — ignore checkpoint, start from scratch
- [ ] `--no-cache` — bypass price point cache
- [ ] `--relax-tolerance=N` — use N% tolerance instead of default

---

## Testing tips

1. **Start with --dry-run** to verify logic before making API calls.
2. **Test on a single territory** before running the full list.
3. **Check the failures file** after each run to understand edge cases.
4. **Verify in ASC UI** that a few prices were set correctly before trusting the full run.
