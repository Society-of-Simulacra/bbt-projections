# BBT Projections: Review and Recommendations

**Short take:** The [BBT Projections calculator](https://society-of-simulacra.github.io/bbt-projections/) is impressively thorough, but it should be treated as an interactive hypothesis rather than a validated business case. At its default settings, it projects **$372 net across each channel’s first three live months** and **$2,696 for calendar 2027**. Those figures depend on several important assumptions that remain untested.

## What is strong

- Assumptions are editable, sourced, and often explicitly labelled as estimates.
- Shared overhead is counted once, and cross-channel attribution overlap is addressed rather than naively adding channel results.
- The stop rules, compliance checklist, and warnings about Amazon pricing and TikTok timing are valuable.
- The self-contained page is easy to deploy and share.

## What I would change

### 1. Make the headline periods clearer

The headline combines January–March, February–April, March–May, and July–September. That is disclosed, but it is still easy to misread as a common quarter. Lead with calendar-month results and cumulative cash; keep “first 90 days per channel” as a secondary view.

### 2. Separate profit from cash flow

The “$27 behind at its lowest point” figure looks like cumulative accounting profit, not the actual cash trough. Inventory purchases, advertising bills, marketplace payout delays, returns, and annual fees could require substantially more cash. A **minimum cash required** output would be more useful than the current headline.

### 3. Turn fragile assumptions into scenarios

Amazon competitor pricing and Buy Box eligibility, CPC and conversion rates, the 0.25/0.5 organic-sales halo, 30% channel overlap, and the July 2027 TikTok start are all major uncertainties. Add **downside, base, and upside cases**, together with break-even CAC and ROAS. A conservative default could exclude the unearned organic-sales halo until real evidence supports it.

### 4. Use a more conservative risk baseline

Insurance is off by default, which makes the projection look better. For a children’s product, include insurance and compliance/testing costs in the base case because the potential downside dwarfs the projected profit. Consider relabelling “net profit” as **pre-tax operating surplus**, and state clearly how returns, payment fees, and taxes are treated.

### 5. Temper some own-brand claims

Brand Registry and your own listing do not necessarily guarantee an exclusive Buy Box or that nobody else can sell the product. That section is somewhat too absolute.

## Presentation and engineering

- The directory helps, but the page is extremely dense. Put a one-screen verdict first: **downside/base/upside profit, cash required, and which assumptions remain unvalidated**.
- The [repository README](https://github.com/Society-of-Simulacra/bbt-projections#readme) says `index.html` is generated and should not be edited directly, but the generator/source is not included. Publish the source, build command, and tests—especially for shared costs, overlap, and calendar-versus-channel totals—to make the project easier to trust and maintain.

## Bottom line

Use this calculator to design small experiments, not to justify launching all four channels immediately. Validate one channel’s real acquisition cost, conversion rate, and pricing competitiveness first, then feed those actuals back into the model.
