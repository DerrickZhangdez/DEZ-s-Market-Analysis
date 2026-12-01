# Daily Market Report — Tuesday, December 1, 2026

**Compiled:** Tuesday, December 1, 2026, 08:15–09:25 AM ET (pre-market, ahead of the 9:30 AM open) | **Spotlight rotation:** Day-of-year 335 → 335 mod 6 = **5 → Industrials, Energy, Materials & "Picks-and-Shovels" Plays**

> **Timing note — read this first.** This report was compiled **before the opening bell** on the first trading day of December. Every "last close" figure below is **Monday, November 30** — a full session that also closed the month. Forward-looking index figures are **futures**, not closes. Where sources disagree on a price or a multiple, the disagreement is stated rather than averaged away. Valuation multiples in the Stock Picks section are computed from the most recent verifiable closes and company-issued guidance, and the vintage of each input is labelled. Several of today's most important events — the ISM and JOLTS prints at 10:00 AM, Jensen Huang's closed-door House session, and the Marvell, MongoDB and Okta earnings after the close — had **not yet occurred** when this was written.

> **Methodology note on connectivity.** The scheduled run's `curl`-based reachability probe to google.com failed on all attempts, as it has on prior runs. This environment routes outbound HTTPS through an agent proxy that refuses raw curl to non-allowlisted hosts. It was **not** an internet outage: web research tooling worked normally throughout and was used for every source cited below. No connection-failure entry was written to `error-log.md`, because logging one would have been false. Separately, `stockanalysis.com` could not be fetched directly — it is outside this session's allowed network domains — so quote-level data was sourced through search results and is flagged where it conflicts.

---

## Executive Summary

November is over, and it was ugly: the S&P 500 fell roughly **3.0–3.1%**, its worst month since March and its **third consecutive monthly decline**, while the Nasdaq Composite dropped about **3.7–3.9%**. Monday's session ended the month on a better note — the S&P 500 rose **0.65% to 7,344.73** and the Nasdaq **1.45% to 24,479.21**, with Alphabet up a remarkable **7.35%** — but the Dow managed only **+0.10%** and the Russell 2000 was flat, which tells you the bid was narrow and concentrated in large-cap technology rather than broad.

Futures are higher again this morning, up roughly **0.25–0.7%** on the S&P and **0.45–0.9%** on the Nasdaq, and the proximate reason is a headline rather than a fundamental: Semafor reported that the Trump administration is **"seriously considering" taking a government equity stake in Nvidia**, along the lines of the roughly 10% position taken in Intel. Nvidia is up about **4–4.6% to around $159.55** pre-market on that report plus a set of new AI, space and quantum deals. It is worth being precise about what this is — an unconfirmed report of an idea that, by Semafor's own account, **has not yet been raised with the company**, concerning a firm that received no CHIP Act grant to convert into equity in the first place. That is a thin reed for a 4.6% move in a company of Nvidia's size.

Two things actually matter this week and neither is about equity headlines. First, **the Fed is priced to hike on December 9** — not cut — with October core PCE at **3.3%**, the highest since November 2023, and headline at **3.8%**; market-implied odds of a quarter-point move to 4.00–4.25% run from 93% to 99.8% depending on the source. Second, **Friday's November employment report** is the last major data point before that decision, and today brings ISM Manufacturing and JOLTS at 10:00 AM. Today's spotlight sector — industrials, energy and materials — is where we think the better risk-adjusted value sits right now, precisely because the AI trade has been doing the index's work and the picks-and-shovels names that feed it have de-rated hard while their backlogs went up.

---

## Market Snapshot

Levels are the **Monday, November 30 close**. YTD computed against December 31, 2025 closes (S&P 6,845.50; Nasdaq 23,241.99; Dow 48,063.29; Russell 2000 2,481.91).

| Index | Level (Nov 30 close) | Daily Change | YTD Change |
|---|---|---|---|
| **S&P 500** | 7,344.73 | +0.65% | **+7.29%** |
| **Nasdaq Composite** | 24,479.21 | +1.45% (+349.71) | **+5.32%** |
| **Dow Jones Industrial Average** | 50,823.73 | +0.10% (+48.79) | **+5.74%** |
| **Russell 2000** | 2,751.26 | +0.03% to +0.04% | **+10.85%** |
| **VIX** | 21.68–21.96 | ≈ −7.8% | elevated vs. sub-20 norm |
| *(Nasdaq 100)* | *27,087.69* | *+1.35%* | — |

*Source conflicts, flagged:* One outlet (BozokMedia) reported an S&P 500 near 5,210, a Dow near 34,950 and a Nasdaq near 15,430 for the same session. Those levels are not plausible and the article is discounted entirely. A 247wallst **headline** claimed a 2.47% S&P 500 gain, but its own body text gives +0.65% — the headline is wrong. VIX prints vary between 21.68 and 21.96 across snapshot times. The Russell 2000's gain is reported as either +0.03% or +0.04%; either way it is a rounding error, and that is the point.

**Monthly and trend context:**
- **November 2026:** S&P 500 **−3.0% to −3.1%** (worst month since March; **third straight monthly loss**), Nasdaq Composite **−3.7% to −3.9%**. Sources differ modestly on the decimals; all agree on direction and on the three-month losing streak.
- **Breadth was poor on Monday.** Per Trefis, S&P 500 decliners outnumbered gainers **309 to 192** — on a day the index rose 0.65%. That is a cap-weighted advance, not a healthy one.
- **Monday's leaders and laggards:** Bloom Energy was the top S&P 500 gainer at roughly **+18%**; Alphabet rose **7.35%**; Lululemon was the weakest large-cap at **−6.4%**.
- **Commodities:** WTI around **$83–84**, Brent in the low **$90s**, gold around **$3,665**.

**Pre-market, Tuesday December 1 (indicative, ~04:00–09:00 ET):**
- S&P 500 futures **+0.25% to +0.7%**; Nasdaq futures **+0.45% to +0.9%**; Dow futures **+0.3%**
- **Nvidia +4% to +4.6%** to roughly **$159.55** on the government-stake report (still far below its 52-week high of **$243.37**)
- **Bloom Energy +~9%** on a Bloomberg report that SpaceX will use its systems — a second consecutive outsized move
- **Micron +6.48% to $688.86** on a KB Securities note arguing HBM demand is systematically underestimated
- **MicroStrategy +~9%**; **Robinhood** higher on a report it will launch weekend equity and ETF trading in January
- **Rubrik −15%** (one pre-market list); **Marvell** +2.62% in Monday's after-hours ahead of tonight's print

---

## Macro & Monetary Environment

**The Fed is tightening, and that remains the organizing fact of this market.** The federal funds target range stands at **3.75%–4.00%**, and the December 8–9 FOMC is priced for a **25bp increase to 4.00%–4.25%**. Implied odds across sources: CME FedWatch at **99.2%** as of November 27 per one citation, roughly **93–96%** per others, and **95%** per a third. The dispersion is in the sourcing, not in the direction — a hike is as close to consensus as these things get.

**Inflation is why.** October PCE ran at **3.8% headline** and **3.3% core** — the highest core reading since November 2023. One FXStreet piece cites core at **3.1%**, which conflicts with the 3.3% figure carried by most other outlets; treat 3.3% as the working number and note the discrepancy. Commonly cited drivers: higher oil prices earlier in the year from the Iran conflict, ongoing tariffs, and the sheer pace of the AI data center buildout bidding up power, labour and equipment.

**How restrictive is this, really?** One useful framing from the previews: after a hike, the midpoint of the target range less core PCE is about **0.8%** — only mildly restrictive by historical standards. That is the hawks' argument for why one hike will not be the end of it, and it is the single biggest reason to be careful about long-duration equity exposure into 2027.

**Communications blackout** runs through **December 10**, so no official will clarify anything before the decision. This week's price action is data-driven by construction.

> **Flagged source conflict — Fed leadership.** Search results disagree on who currently chairs the Federal Reserve, with one source naming **Warsh** and another referring to **Powell**. This report does not resolve that question and no claim below depends on it. Verify independently before relying on any commentary that turns on the identity of the chair.

### This Week's Calendar

| Date | Release / Event | Consensus | Prior |
|---|---|---|---|
| **Tue Dec 1, 10:00 ET** | ISM Manufacturing PMI (Nov) | ~55 | 55.5 |
| **Tue Dec 1, 10:00 ET** | ISM Prices Paid | ~71.0–71.1 | 75.2 |
| **Tue Dec 1, 10:00 ET** | JOLTS job openings (Oct) | 7.4–7.5M | 7.52M |
| **Tue Dec 1** | Jensen Huang — closed-door transcribed House interview | — | — |
| **Tue Dec 1, post-close** | Marvell (MRVL), MongoDB (MDB), Okta (OKTA) earnings | — | — |
| **Wed Dec 2** | Salesforce (CRM) earnings | ~$11.46B revenue | — |
| **Thu Dec 3** | Huang — public Senate Banking testimony | — | — |
| **Fri Dec 4, 08:30 ET** | **November employment report** | +86k to +92k; U-3 4.1% | — |
| **Thu Dec 10** | November CPI | — | — |
| **Dec 8–9** | **FOMC decision** | +25bp to 4.00–4.25% | 3.75–4.00% |
| **Wed Dec 23** | November PCE | — | — |

The **ISM Prices Paid** component deserves more attention than it will get. A drop from 75.2 to ~71 would be the first genuinely encouraging goods-inflation signal in months, and it lands eight days before an FOMC meeting at which the Fed has effectively pre-committed to hiking. A soft print does not stop the December move; it shapes the January one.

---

## Geopolitical Factors

**Oil had a catastrophic November and the risk premium is the reason — specifically, its disappearance.** WTI lost roughly **21%** on the month, its biggest monthly loss since March 2020; Brent fell about **19%**. ING's read is that the collapse reflects **risk-premium erosion**: the US has refrained from renewing strikes on Iran following the midterm elections, and the market has steadily discounted the tail it was pricing over the summer.

**What is still live on the upside:**
- Attacks on vessels in the **Strait of Hormuz** and strikes on **Saudi energy infrastructure** continue to put a floor under prices — WTI held above **$83** on Tuesday on exactly this.
- Houthi drone activity and US–Iran naval tension remain unresolved.
- One outlet reports Brent at **$92** and WTI at **$84** framed explicitly around a "Hormuz crisis."

**What is pressing down, and it is winning:**
- **OPEC+ failed to agree** on 2027 quotas, saying only that it would "continue consultations and assess market developments," and **postponed the decision to June 2027** with scope for an earlier move. Iraq has been vocal all year pushing for higher quotas. A cartel that cannot agree on a quota is a cartel supplying more oil, not less.
- Saudi Arabia, Iraq and Kuwait are all reporting substantial production increases.
- **US crude production is at a record ~14 million barrels/day.**
- The IEA expects a shift to **oversupply beginning in Q4**.

**The investment implication is specific and it shapes the spotlight picks below.** Oil-price-levered equities are fighting both a supply wave and a disintegrating geopolitical bid. Energy exposure this cycle is better taken through **service and equipment companies with contracted activity and real free cash flow**, and through **natural-gas-linked infrastructure tied to power demand**, than through anything whose earnings are a direct function of the WTI strip. Cheap natural gas — down nearly 28% YTD per CNBC's October reporting — hurts drillers and helps the pipelines and power buildout that consume it.

**Other threads:** US export controls on advanced AI chips are now a live equity risk rather than a policy abstraction, with Huang testifying this week on whether Nvidia complied. The reported contemplation of a US government equity stake in Nvidia — following the Intel precedent — is a genuine structural development for how Washington intends to relate to strategic semiconductor firms, and markets are so far treating it as unambiguously bullish. That reading deserves more scrutiny than it is receiving.

---

## Sector Deep Dives

### Today's Spotlight: Industrials, Energy, Materials & "Picks-and-Shovels" Plays

This is the sixth bucket in the rotation and it is, right now, the most interesting place in the market — for a reason that is almost mechanical. The AI trade has spent two years bidding up the companies that *design* and *fabricate* compute. The companies that **pour the concrete, run the conduit, build the gas plants, move the earth and supply the chemistry** have been treated as ordinary cyclicals, and in November they were sold like ordinary cyclicals. Their backlogs, meanwhile, went up.

**The structural setup.** Morningstar's sector work has the Morningstar US Basic Materials Index underperforming the broader market over the trailing twelve months, leaving **most of the sector undervalued**, with better opportunity in **chemicals and agriculture** than in metals and mining, where it considers many names overpriced. In energy, its coverage finds only **22% of stocks undervalued**, concentrated in E&P — which, given the supply picture above, is precisely where we are *least* interested.

**Where the demand actually is.** The data center construction cycle is not a forecast; it is in signed contracts:
- **Sterling Infrastructure** — signed backlog **$4.14B, +61% YoY**; combined backlog including unsigned awards **$6.14B, +78%**; management puts total scoped work near **$8B**.
- **Comfort Systems USA** — record backlog of **$14.1B, +73% YoY**, with **$1.8B net cash**, and an expanded repurchase authorization dated November 17, 2026.
- **Primoris Services** — record total backlog **$14.1B** ($8.1B Utilities, $6.0B Energy).
- **Argan** — four US gas-fired plants in backlog totalling **more than 4.1 gigawatts**, with roughly **80%** of backlog in natural gas projects.

Four companies, four record or near-record backlogs, all feeding the same buildout. And the equities have been treated as though the cycle is ending.

**Where we screened and declined, and why.** Rotation discipline means saying what was rejected, not just what was chosen:

- **Argan (AGX)** — the thesis is excellent and the backlog is real, but the stock trades at roughly **52.9x trailing earnings**, well above its sub-industry, its sector and the S&P 500. Project revenue is lumpy and non-recurring once a plant completes. **Rejected on valuation.**
- **Atkore (ATKR)** — the deep-value case is dead. **Prysmian has agreed to acquire Atkore at $95.00 per share in cash**, an enterprise value near $3.8B, a ~30% premium to the July 31 close of $72.96. What remains is deal-spread arbitrage, not equity analysis. **Rejected — pending acquisition.**
- **Primoris (PRIM)** — record backlog, but full-year 2026 guidance was **cut**: adjusted EPS to **$2.10–$2.25**, adjusted EBITDA to $290–310M, with the renewables outlook reduced to ~$1.7B from $2.0B and roughly **$450M of revenue deferred beyond 2026**. Against a market capitalization reported near **$4.8B**, that guidance does not support a value thesis at current levels on any arithmetic we can verify. Management expects 2027 margin expansion; we would rather own it after the inflection is visible. **Rejected on valuation and guidance uncertainty — revisit after Q4.**
- **Comfort Systems (FIX)** — outstanding business, roughly **$40B** market capitalization after a very large run; no current multiple we could verify supports entry here. **Rejected on valuation.**
- **Kaiser Aluminum (KALU)** — Barclays initiated Overweight with a $180 target citing 2027 contract resets, but **JPMorgan downgraded to Underweight explicitly on valuation**, saying the stock has already priced in the positive momentum, and flagged possible 2027 scrap-spread compression. **Rejected — the bear case is specifically a valuation case.**
- **Jacobs (J)** — roughly 11.7% below GuruFocus's GF Value at $144.66, but trailing P/E is well above its own historical median and financial strength screens only average. It is also a direct peer of **AECOM (ACM)**, picked on 2026-11-25. **Rejected on rotation proximity and modest upside.**
- **Applied Aerospace & Defense (AADX)** — down 60.7% YTD with a **securities-law investigation** under way. Sources conflict violently on fair value. **Rejected — uninvestable pending resolution.**
- **AAR Corp (AIR)** — the aerospace aftermarket angle is sound but the only rating data found was roughly 233 days stale. **Rejected on insufficient current data.**

**The natural gas / power nexus.** This is the most durable thread in the bucket. Antero's management expects gas demand to grow **more than 25% by 2030**; the EIA projects power-sector gas consumption up **2% in 2026 and 4% in 2027**. EQT's argument — that data center clusters self-reinforce around existing gas infrastructure — is the correct structural insight, and it favours the midstream and the EPC contractors over the producers, because cheap gas is an input cost for one and a revenue line for the other. Targa's **$13.3B cash-and-stock acquisition of Kinetik** (market cap ~$60.2B) reshapes the Permian map and signals that midstream operators are deploying capital into this, not harvesting it.

**Chemicals, the quiet corner.** MEQIRI's November 13, 2026 screen puts the specialty chemicals group median at about **26.4x**. Against that: **Innospec at ~13.9x**, **Cabot at ~17.6x**, **Quaker Houghton at ~27.5x**, **Balchem at ~32.3x**. Only the first two screen below the group, and Innospec does so while carrying net cash and growing all three segments. That is the setup we want.

**Metals, handled with tongs.** Aluminum prices hit four-year highs, and analysts could not disagree more about what happens next. **UBS upgraded Alcoa to Buy**, sees 2027 EBITDA roughly **10% above consensus**, and pegs the stock near **4.5x estimated 2027 EV/EBITDA**. **Freedom Broker cut its target to $62**, models LME aluminum near $2,930/ton for 2027–28 on a balancing market, and estimates 2027 EBITDA roughly **27% below** consensus. A 37-percentage-point spread on the same year's EBITDA is not a disagreement about valuation; it is a disagreement about the commodity. We take a position below, sized and rated accordingly.

### Artificial Intelligence

The dominant story is **political, not technical**. Semafor reports Trump is "seriously considering" a US government equity stake in Nvidia, mirroring the roughly 10% Intel position; Trump said it is "probably not too late." The mechanism is genuinely unclear — the Intel stake came from converting CHIP Act grants, and Nvidia received no equivalent funding — and Semafor reports the idea **has not been raised with Nvidia itself**. Shares nonetheless rose 4–4.6% pre-market.

**Huang goes to Washington.** A closed-door transcribed interview with three House committees today; **public Senate Banking testimony Thursday, December 3**. The subject is compliance with US export controls on advanced AI chips, with some reporting also raising allegations concerning a suspected Chinese intelligence connection. Nvidia trades far below its **$243.37** 52-week high, and the gap between that high and $159 is substantially a political risk premium.

**The capex debate has genuinely two sides now.** One camp holds AI capex is durable and November's selloff created entry points. The other points to **a slower pretraining timeline at a major AI lab**, which would mean compute demand depends less on model-scaling physics and more on how fast customers *choose* to build — a far more cyclical and far more cuttable proposition. Morningstar's framing is the sharpest: the market is already pricing "just tremendous growth" for 2027 and 2028, and what is actually missing is visibility into **2029 and 2030**. Alphabet's 7.35% Monday move suggests capital is rotating within AI toward names with their own cash flows rather than exiting it.

**Anthropic**, newly public, closed November 27 at **$91.88, +10.9%**, against an **$83** IPO price. **Baird initiated coverage at Outperform** today.

### Technology (Broad)

Monday's tape was the whole story: a 0.65% index gain on **309 decliners versus 192 advancers**. Large-cap technology carried the market while the median stock went nowhere. Alphabet **+7.35%**, Bloom Energy **+18%** as the top S&P gainer, Lululemon **−6.4%** as the worst — the consumer remains the weak link, and the AI-adjacent power names remain the strong one.

Bloom Energy's back-to-back moves — +18% Monday, +9% pre-market Tuesday on the SpaceX report — are worth flagging as a sentiment marker. Fuel cells for data centers and now for launch infrastructure is a narrative with real contracts behind it, but a stock that moves 28% in two sessions on reported rather than announced business is trading on flow, not fundamentals.

### Hardware & Semiconductors

**Memory is the leadership group and the disagreement within it is unusually sharp.** Micron rose **6.48% to $688.86** Tuesday on a KB Securities note arguing the market systematically underestimates AI demand for high-bandwidth memory. SanDisk and SK Hynix's US-listed shares moved with it.

But look at the sell-side spread on the same stock in the same week: **UBS cut its target to $1,100 from $1,625** while *maintaining Buy*; **BNP Paribas Exane downgraded to Neutral with a $775 target**. That is a $325 gap between two targets on a $689 stock, both published by major houses. The underlying dispute is the 2027–28 DRAM supply curve: Micron has warned of tightening supply, while TrendForce reportedly models prices falling. **Micron's December 17 earnings** is the resolution point. Note Micron was picked by this series earlier in the trailing month and is excluded from today's slate on rotation.

**Marvell reports tonight** and it is the day's genuine binary. Guidance was roughly **$3.15B revenue and $1.10 non-GAAP EPS**; options imply a move of **±11–12%**, and the stock has exceeded its implied range after **six of its last eight** reports. **Morgan Stanley cut its target 34.7% to $196** a day before the print, citing capacity constraints; **Cantor Fitzgerald** expects a modest beat and raised guidance. The overhang is the **all-stock Lumentum acquisition**, under which Marvell holders would own about **67%** of the combined company and the fully diluted share count would rise roughly **49%**. Shares closed Monday at **$144.93**, +2.62% after hours.

### Software & SaaS

A heavy night. **MongoDB** reports fiscal Q3 2027 after the close; the prior quarter delivered **$771.8M revenue, +30% YoY**, with contracted backlog **+91%**, and guidance of **$1.57–$1.61** adjusted EPS. Options imply **±15.9%**, and MongoDB has beaten EPS in **10 of its last 11** quarters. **Okta** also reports tonight, guiding to **$813–817M** (about 10% growth) with an implied move near **±15%**. **Salesforce** is Wednesday at roughly **$11.46B** expected revenue, and the question investors keep asking — whether AI expands or erodes seat-based pricing — will not be settled by one print.

**Rubrik fell about 15%** in one pre-market list, the sharpest software move of the session.

**Notable analyst actions today (December 1):**
- **Downgrades:** Wolfe Research cut **Stryker (SYK)** and **Zimmer Biomet (ZBH)** to Underperform; BofA Securities moved **GSK** and **Novo Nordisk (NVO)** to Underperform; **Ashland (ASH)** target cut to $74; Morgan Stanley cut **Progressive (PGR)** to Underweight, $200 target.
- **Upgrades:** DA Davidson raised **Roblox (RBLX)** to Buy, $70 target; UBS moved **Goldman Sachs (GS)** and **Affirm (AFRM)** to Buy; HSBC lifted **Cemex (CX)** from Hold to Buy.
- **Initiations:** Baird started **Anthropic (ANT)** at Outperform.

Note that **Zimmer Biomet** was a pick in this series on 2026-11-24 and received a Wolfe downgrade today. We flag that against our own prior work rather than omitting it.

---

## Stock Picks — Valuation-Based

Five names, five distinct sub-sectors, all drawn from or adjacent to today's industrials/energy/materials spotlight. Zero Magnificent Seven names. Zero companies above $1T market capitalization. Every ticker is absent from the trailing-seven-report exclusion list and from the full trailing month of industrials, energy and materials selections.

**A note on precision.** This session could not reach a live quote provider directly. Share prices below are the most recent **verifiable dated closes** found in search, and each is labelled with its date. Derived multiples built on those prices are marked **(derived)**. Where a figure could not be verified, it says so rather than being estimated into existence.

---

### 1. STRL — Sterling Infrastructure, Inc. *(E-Infrastructure — data center site development & earthwork)*

**Thesis.** Sterling does the site development, earthwork and electrical work underneath the hyperscale data center buildout, its combined backlog grew **78% year over year**, it raised full-year guidance after beating consensus for the fifth straight quarter — and the stock is down roughly **35%** from its 2026 highs. You are being offered the AI buildout at a mid-teens industrial multiple because the market has decided to worry about data center capex in the abstract while Sterling's signed contracts go the other way.

**Valuation metrics** *(price basis: **$272.25**, close of Friday, November 27, 2026, +4.43% that day; market cap approximately **$8.3–8.5B**)*
- **P/E (trailing):** ~15.6x
- **P/E (FY2026E, GAAP $19.16–$19.42):** ~14.1x **(derived)**
- **P/E (FY2026E, adjusted $21.70–$21.96):** ~**12.5x** **(derived)**
- **P/S:** ~1.8x on FY26E revenue of $4.63–4.73B **(derived)**
- **EV/EBITDA:** approximately **8x** on FY26E adjusted EBITDA of $970–981M, assuming a modest net cash position **(derived — net cash not independently verified)**
- **PEG:** well under 1.0 on any reasonable growth assumption **(derived)**
- **ROIC:** **44.2%**

**Growth profile.** Q3 2026 revenue **$1.56B, +127% YoY**, against a $1.19B consensus; GAAP diluted EPS **$6.92**, adjusted **$7.58** versus ~$6.17–6.20 expected. Full-year guidance *raised* to revenue of **$4.63–4.73B** and adjusted EPS of **$21.70–21.96**. Signed backlog **$4.14B (+61%)**; combined backlog **$6.14B (+78%)**; total scoped work near **$8B**. **Important caveat: the 127% growth figure is substantially acquisition-assisted, not purely organic.** Underwrite the multiple, not the growth rate.

**Competitive moat.** Site development for hyperscale campuses is a scale-and-schedule business: very few contractors can self-perform earthwork, concrete and electrical at the volume and timeline hyperscalers demand, and switching mid-project is effectively impossible. The 44.2% ROIC is the evidence that this is a real barrier rather than a commodity bid.

**Key risk.** Customer concentration in data center capex. If hyperscalers slow commitments, Sterling feels it fast and with little diversification to cushion it. Secondarily, CEO Joe Cutillo told the Q3 call that backlog is "really a meaningless number for us" — he meant it understates the pipeline, but it is a fair warning that the headline figure is not a contractual guarantee.

> **Data-integrity flags — read before entry.** (a) Quote sources conflict severely on this name: dated closes of **$272.25 (Nov 27)**, **$275.26 (Nov 17)** and **$361.15 (Nov 3)** are internally consistent with a ~30.5M share count and an $8.3–8.5B cap; aggregator quotes near **$517–$530** are stale mid-2026 prints, and a quoted 52-week high of **$1,005.68** is not reconcilable with any plausible market cap and should be treated as bad data. (b) Published analyst targets — Oppenheimer **$775** (cut from $950), KeyBanc **$755**, Stifel **$742**, Argus **$500** (cut from $700), with one page showing Cantor at **$565** and another at **$742** — imply 84–185% upside from $272 and appear not to have been fully reset after the drawdown. **Do not underwrite this position on those targets.** The thesis here rests on company-issued guidance and the SEC-filed Q3 release, both of which are primary sources.

**Rating: Buy.** The fundamentals support a stronger rating; the unresolved quote dispersion argues for confirming the live price before sizing.

---

### 2. IOSP — Innospec Inc. *(Specialty chemicals — fuel specialties, performance chemicals, oilfield services)*

**Thesis.** Three segments all growing, operating income up **84%** in Performance Chemicals and **40%** in Oilfield Services, roughly **$250M of net cash** against a sub-$2B market cap, and a **~13.9x** multiple against a specialty-chemicals group median near **26.4x**. This is the cheapest well-run chemistry business we can find that is not cheap for a structural reason.

**Valuation metrics** *(price basis: derived from a trailing P/E of ~13.9x in MEQIRI's November 13, 2026 screen — an explicit current quote could not be verified; market cap approximately **$1.6–1.8B** on ~24.9M shares)*
- **P/E (trailing):** **~13.9x** — versus a specialty chemicals median of ~26.4x
- **P/E (forward):** approximately **12–13x (derived)**
- **P/S:** approximately **0.9x** on TTM revenue near $1.87B **(derived)**
- **EV/EBITDA:** approximately **7x**, helped by the net cash position **(derived)**
- **PEG:** approximately **1.1–1.2 (derived)**
- **Dividend yield:** **2.3%**, with the semi-annual dividend raised **10%** and a **$75M** buyback authorized in May

**Growth profile.** Q3 2026 revenue **$473.6M, +7% YoY**; adjusted EPS **$1.29, +15% YoY**. Q2 revenue **$491.4M, +12%**; Q1 **$453.2M, +3%**. Segment detail for Q3: Performance Chemicals operating income **+84% to $16.9M**; Fuel Specialties revenue **+5%** with operating income **+1%**; Oilfield Services operating income **+40% to $6.7M**, helped by the drag-reducing-agent plant expansion. Net cash was **$250.2M** at the end of Q2.

**Competitive moat.** Fuel additive chemistry is a regulated, specification-driven business with long customer qualification cycles — refiners do not re-qualify additive packages casually, which produces unusually sticky revenue for a company this size. The DRA plant expansion adds owned capacity in a niche with few credible suppliers. The net cash balance sheet means Innospec can fund growth through a downturn without dilution.

**Key risk.** Oilfield Services exposure into a market where WTI just fell 21% in a month and OPEC+ cannot agree on quotas. Management also flagged **Middle East project delays and elevated inventory** on the Q3 call. If oilfield activity rolls over, the fastest-growing segment becomes the drag.

**Rating: Buy.**

---

### 3. LDOS — Leidos Holdings, Inc. *(Defense IT & government technology services)*

**Thesis.** A roughly **$16B** market cap trading near **10x forward earnings** with $18B+ of revenue under long-duration government contracts. In a market where the Fed is hiking and the index is carried by six technology stocks, a business whose revenue is appropriated by Congress rather than set by the business cycle is a genuinely differentiated holding — and it is priced as though its growth were zero.

**Valuation metrics** *(price basis: snapshots range **$120–$137** across sources and dates; market cap **$16.1B**; an exact current quote could not be verified)*
- **P/E (trailing):** **11.2x–12.7x** across sources
- **P/E (forward):** **9.4x–10.1x**
- **P/S:** approximately **0.9x** on FY26E revenue of $18.2–18.4B **(derived)**
- **EV/EBITDA:** not independently verified — **do not assume; check before entry**
- **PEG:** one source flags PEG **above 2**, which is the honest counterargument to this pick: the multiple is low because growth is low

**Growth profile.** FY2026 guidance, set August 4, 2026: **EPS $12.20–$12.50** and revenue raised to **$18.2–$18.4B**. Next earnings **February 9, 2027** per Yahoo Finance — note MarketBeat shows a November 3 Q4 date, which conflicts and appears to be an error. This is a mid-single-digit grower with high earnings visibility, not a compounder.

**Competitive moat.** Incumbency. Government technology contracts run five to ten years, require cleared personnel and accredited facilities that take years to build, and are recompeted against a short list of qualified bidders. Leidos is described in current coverage as the most undervalued of the major defense names at roughly 12x in November 2026.

**Key risk.** Two, and they compound. First, **contract recompetes** — losing a large program is a step-function revenue event, not a gradual one. Second, **federal budget and efficiency pressure**: government services is structurally exposed to any administration push to cut contractor spend, and the current environment is not a benign one for that. The elevated PEG says the market is pricing this risk, not ignoring it.

**Rating: Buy.**

---

### 4. WFRD — Weatherford International plc *(Oilfield services & equipment — contracted activity, not price-levered)*

**Thesis.** Roughly an **8% free cash flow yield** on a business that has raised its full-year cash-conversion guidance **three times in 2026** and just posted a sequential EBITDA rebound — into the worst oil tape since March 2020. This is the energy exposure we are willing to own, because the cash is coming from contracted service activity and working-capital discipline rather than from the strip.

**Valuation metrics** *(market cap **$5.61B** per a Q2 2026 snapshot — a current quote could not be verified)*
- **FCF yield:** approximately **8%**, per a company transcript figure (basis not fully specified)
- **P/E:** **not verified.** No reliable current trailing or forward P/E was obtainable. A GuruFocus screen called the stock ~29% *overvalued* after Q1 2026, but that note is roughly seven months stale and predates two quarters of results — **it is neither a buy nor a sell signal and should not be relied on either way**
- **EV/EBITDA, P/S, PEG:** **not verified** — this is the weakest-documented pick in today's slate and is rated accordingly

**Growth profile.** Q3 2026 (released October 20): revenue **$1,143M**, **+3% sequentially** but **−7% YoY**; adjusted EBITDA **$254M** at a **22.2% margin**, up from $223M in Q2 and $233M in Q1; diluted EPS **$1.66**; adjusted free cash flow **$155M, +57% YoY and +12% sequentially**. Full-year adjusted FCF conversion guidance raised to the **high-40% range** — the third upgrade of 2026. FY2025 adjusted FCF was **$466M** at 43.7% conversion. Management expects a **meaningful Q4 EBITDA ramp**.

**Competitive moat.** Installed base and technical specification. Weatherford's product lines — managed pressure drilling, tubular running, completions — are specified into well programs years ahead and are not trivially substituted mid-campaign. International and offshore work, where Weatherford is weighted, is contracted on multi-year terms and is far less responsive to spot crude than North American shale service.

**Key risk.** This is the highest-risk name in today's slate and the reasons are concrete. **Margin compression is real**: Q2 2026 operating margin fell to **9.7% from 19.7%** a year earlier and Q2 adjusted EPS of **$0.55** missed the $0.90 consensus badly. **Middle East events have slowed the expected recovery** by management's own account, and a **Norway labour strike** leaves Europe/Sub-Saharan Africa/Russia revenue roughly flat in Q4. Layer on OPEC+ oversupply into 2027 and record US production, and a 2027 international activity downturn would hit both the EBITDA ramp and the cash conversion thesis simultaneously.

**Rating: Accumulate** — scale in, do not take a full position, and verify current price and multiples first.

---

### 5. AA — Alcoa Corporation *(Aluminum — integrated bauxite, alumina & primary metal)*

**Thesis.** Aluminum is at four-year highs, Alcoa's Q3 adjusted EBITDA is nearly **3x** what it was a year ago, free cash flow is running at **$472M a quarter**, and the balance sheet holds **$4.4B of cash**. UBS puts the stock near **4.5x estimated 2027 EV/EBITDA** — a mid-cycle multiple on a company in a visible upcycle with a value-accretive acquisition pending.

**Valuation metrics** *(price basis: approximately **$41**, mid-October 2026 — roughly six weeks stale. **This price must be re-verified before any action.** Implied market cap approximately $10–11B on ~259M shares)*
- **EV/EBITDA (2027E):** approximately **4.5x** per UBS
- **P/E (trailing):** **not verified.** One post-earnings piece explicitly frames the valuation as a live P/E debate. Alcoa's trailing figures are distorted by the scale of the cyclical recovery — Q3 2025 adjusted EBITDA was **$270M** versus **$789M** in Q3 2026 — so trailing P/E is a near-meaningless statistic on this name right now
- **P/S:** approximately **0.75x** on annualized Q3 revenue **(derived, stale price)**
- **PEG:** not meaningful for a commodity cyclical and not computed

**Growth profile.** Q3 2026 (released October 15): revenue **$3,704M**, up from $2,995M a year earlier but **down from $3,966M in Q2**; net income attributable to Alcoa **$483M**; EPS **$1.81**; adjusted EBITDA ex-items **$789M** versus $901M in Q2 and $270M in Q3 2025. Free cash flow **$472M** in Q3, roughly **$600M** year to date. Cash of **$4.4B** including $2.6B from a September bond issue. **Note the sequential decline** — management attributed it to lower metal prices partly offset by higher alumina prices. Alcoa is acquiring **South32's AliGroup assets for $3.1B cash**, closing expected in **H1 2027**.

**Competitive moat.** Vertical integration across bauxite, alumina and primary aluminum, anchored by long-life, low-cost bauxite reserves that cannot be replicated — new tier-one bauxite is a decade-long permitting and construction proposition. That integration is what let Alcoa capture higher alumina pricing in Q3 even as metal prices fell.

**Key risk.** The analyst community is in open disagreement about 2027 and the spread is enormous. **UBS** models 2027 EBITDA roughly **10% above** consensus and upgraded to Buy. **Freedom Broker** models it roughly **27% below** consensus, cut its target to **$62**, and expects LME aluminum near **$2,930/ton** for 2027–28 on a balancing market. That is a ~37-point spread on the same metric for the same year. If Freedom Broker is right, the 4.5x multiple is 4.5x an EBITDA number that does not materialize. Secondary risks: the $3.1B South32 acquisition consumes most of the cash buffer, and energy input costs for smelting rise with the power-demand squeeze described in today's spotlight.

**Rating: Accumulate** — a genuine two-sided commodity bet, sized small, with the price re-verified first.

---

### Portfolio Construction Notes

**Sub-sector diversification (5 distinct):** E-infrastructure construction (STRL) · specialty chemicals (IOSP) · defense IT & government services (LDOS) · oilfield services & equipment (WFRD) · aluminum & integrated metals (AA).

**Deliberate factor balance.** STRL is the AI-buildout exposure; IOSP and LDOS are the cash-generative, low-multiple ballast; WFRD and AA are the cyclical options. **A concentration to be aware of:** WFRD and AA are both commodity-cyclicals and both rated Accumulate rather than Buy for that reason — but they are levered to *different* commodities (crude-linked service activity versus aluminum and alumina), and the aluminum tightness thesis is in several respects the *opposite* of the oil oversupply thesis. Sized together they should not exceed the weight of a single core position.

**A deliberate choice against the grain.** Four of five picks sit outside the AI narrative entirely. That is intentional. With the Fed hiking into 3.3% core inflation, a market that rose 0.65% on 309 decliners, and a third consecutive monthly index decline, we think the marginal dollar is better spent on businesses whose earnings do not require the AI capex cycle to accelerate from here.

### Data-Integrity Notes — verify before entry

- **Live quotes were not obtainable in this session.** `stockanalysis.com` is outside this environment's allowed network domains, and search-sourced quotes conflicted materially on several names. **Every price in this section is a dated historical close or an explicitly derived figure. Re-verify all five against a live quote before acting.** This is the most significant limitation of today's report and it is stated plainly rather than buried.
- **STRL** carries the widest quote dispersion ($272 to $530) and a 52-week high figure ($1,005.68) that cannot be reconciled with its market capitalization. Published analyst targets ($500–$775) appear unreset post-drawdown. See the flag in the pick itself.
- **AA**'s price basis is roughly six weeks stale (mid-October, ~$41). The stock has had a full earnings cycle and a brutal commodity month since. **Treat the multiple as indicative only.**
- **WFRD** has no verified P/E, EV/EBITDA, P/S or PEG. It is included on cash-flow evidence from SEC-filed releases, not on multiple analysis, and is rated Accumulate partly for that reason.
- **IOSP**'s price is *derived* from a screening P/E, not observed. The segment and balance-sheet data come from company releases and are solid; the implied share price is not.
- **LDOS** guidance dates to **August 4, 2026** and no Q3 update was found. Sources also conflict on the next earnings date (February 9, 2027 per Yahoo versus November 3 per MarketBeat — the latter appears erroneous).
- **Ticker-collision checks.** **AA** is Alcoa Corporation (NYSE), the 2016 spin-off — **not** Howmet Aerospace (HWM), the former Arconic/Alcoa Inc. parent; pre-2016 "Alcoa" financials in third-party databases are **not comparable** to the current entity and this is the most common screening error on this name. **STRL** is Sterling Infrastructure — renamed from Sterling Construction in 2022; older database entries may carry the prior name. **IOSP** is Innospec — formerly Octel Corp; its fuel-additive history predates the current three-segment structure. **WFRD** is Weatherford International plc — Irish-domiciled, reports in USD, and emerged from Chapter 11 in December 2020; **pre-2021 financials are not comparable** and fresh-start accounting makes historical multiples meaningless. **LDOS** is Leidos Holdings — the 2013 split from SAIC; the current "SAIC" ticker is a different company.
- **Fed leadership** is unresolved across sources (Warsh vs. Powell). No pick depends on it.

### Picks Rotation Check

`Exclusion list (last 7 reports — 2026-11-20, 11-23, 11-24, 11-25, 11-26, 11-27, 11-30): AMKR, PLAB, KLIC, GFS, RMBS, CME, EEFT, DLO, QTWO, MKTX, SOFI, BSX, ZBH, NBIX, WAY, ELV, ACM, CRS, FTI, FLS, KNF, ADI, MKSI, PDFS, NVMI, UCTT, GDDY, DT, SPSC, QLYS, TYL, PRGS, GMED, NVST, JAZZ, COR, HRMY (37 tickers) — today's picks (STRL, IOSP, LDOS, WFRD, AA) share 0 names. Zero re-inclusions; the one-name catalyst exception was NOT invoked.`

`Zero overlap also against the full trailing month of industrials, energy, materials and infrastructure selections, including POWL, VMI, MLI, TTEK, LNG, BKR, CMC, NEU, AVNT, FANG, EME, VST, WCC, HUBB, NVT, CLS, AAON, CEG, APH, WDC, AEIS, TTMI, CRDO, UI, ANET and CIEN.`

`Rotation note — this is the third industrials/energy/materials spotlight in nine sessions. 2026-11-25 spotlighted the identical bucket (day-of-year 329 ≡ 5 mod 6) and 2026-11-19 covered adjacent industrial-infrastructure ground. Today's slate was constructed specifically to avoid all five 11-25 picks (ACM, CRS, FTI, FLS, KNF), all five 11-19 picks (POWL, VMI, MLI, TTEK, LNG), and every name those reports screened and rejected (CW, ATI, CLH, BWXT, HXL, WWD, ACA, WLK, HUN, OLN). Today's report reaches the sector through five structurally different business models: hyperscale site-development contracting (STRL), regulated fuel and performance chemistry (IOSP), long-duration government technology services (LDOS), international oilfield services (WFRD) and integrated primary metals (AA). Additionally rejected today, with reasons documented in the spotlight section: AGX (52.9x trailing), ATKR (pending $95 cash acquisition by Prysmian), PRIM (guidance cut to $2.10–2.25 adjusted EPS unsupportive at a ~$4.8B cap), FIX (valuation after a large run), KALU (JPMorgan Underweight on valuation), J (rotation proximity to ACM, modest upside), AADX (active securities-law investigation) and AIR (data staleness).`

`Diversity mandate satisfied: five distinct sub-sectors, zero Magnificent Seven names, zero companies above $1T market capitalization (largest: LDOS at approximately $16.1B; smallest: IOSP at approximately $1.6–1.8B).`

---

## Risk Factors

**1. The Fed hikes on December 9 and signals more — severity: high, probability: high.** A 25bp move to 4.00–4.25% is 93–99.8% priced, so the hike itself is not the risk. The risk is the *statement and dot plot*. With the post-hike real policy rate at only about **0.8%** against 3.3% core PCE, the committee has ample room to argue it is not yet restrictive. A hawkish January signal would re-rate every long-duration equity in the index, and the AI complex most of all.

**2. The AI capex narrative cracks — severity: high, probability: medium.** Reports of a **slower pretraining timeline at a major AI lab** matter more than the market is treating them. If scaling slows, compute demand becomes a discretionary capital-allocation decision rather than a technical necessity — and discretionary capex gets cut in a hiking cycle. Morningstar's point stands: 2027–28 growth is priced; 2029–30 is invisible. This risk flows directly into STRL and into the entire data-center-infrastructure complex.

**3. Market breadth is failing — severity: medium-high, probability: already occurring.** Monday delivered a 0.65% index gain on **309 decliners versus 192 advancers**, with the Russell 2000 dead flat and the Dow up 0.10%. Three consecutive monthly declines on narrowing leadership is a distribution pattern, not an accumulation one. A market this dependent on six names does not need bad news to fall — it needs only for those six to stop working, as November demonstrated.

**4. Friday's jobs report breaks either way — severity: medium-high, probability: medium.** Consensus is **+86k to +92k** with unemployment at **4.1%**. A hot print hands the hawks a 50bp argument eight days before the meeting. A cold print raises the far more uncomfortable question — stagflation — because it would not stop a Fed that is hiking *into* 3.3% core inflation. This is a release where both tails are unpleasant.

**5. Energy supply overwhelms the geopolitical bid — severity: medium, probability: medium-high.** OPEC+ could not agree on 2027 quotas and punted to June; Saudi, Iraqi and Kuwaiti output is rising; US production is at a record ~14 mb/d; the IEA expects Q4 oversupply. WTI already fell 21% in November. Further downside pressures WFRD directly and IOSP's oilfield segment indirectly. The offset — Hormuz shipping attacks and strikes on Saudi infrastructure — is real but has been steadily losing to the supply arithmetic.

**6. Washington's semiconductor intervention is not unambiguously bullish — severity: medium, probability: medium.** A US government equity stake in Nvidia is being traded as good news. It is also a precedent for political involvement in strategic technology firms, arriving in the same week as congressional scrutiny of export-control compliance. The mechanism is undefined, the idea has reportedly not been raised with the company, and markets have priced a 4.6% move on it.

---

## Bottom Line

Three straight down months, a Fed that is hiking into 3.3% core inflation, and an index that rose on Monday while 309 of its 500 members fell — this is a market being held up by a handful of stocks and a government-stake headline, not by broad earnings strength. We would not chase the Nvidia move, and we would not add duration ahead of December 9.

What we *would* do is buy the backlogs. The companies pouring concrete, running conduit, supplying chemistry and building gas plants for the AI buildout have de-rated 35% while their signed contracts grew 60–80%, and they trade at 12–14x against a sector that trades at 26x. **STRL** and **IOSP** are the conviction expressions of that; **LDOS** is the ballast that does not care what the business cycle does; **WFRD** and **AA** are cyclical options sized small and rated Accumulate, not Buy, because both carry genuinely unresolved 2027 disputes. Verify every price against a live quote first — this session could not, and says so rather than pretending otherwise.

---

*Sources: [CNBC — stock market live updates, Nov 30](https://cnbc.com/2026/11/30/stock-market-today-live-updates.html) · [CNBC — US crude posts biggest monthly loss since March 2020](https://cnbc.com/2026/11/30/oil-prices-brent-wti-opec-iran-war.html) · [CNBC — Treasury yields ahead of jobs data](https://cnbc.com/2026/12/01/treasury-yields-bonds-fed.html) · [CNBC — pipeline stocks and cheap natural gas](https://www.cnbc.com/2026/10/23/cheap-natural-gas-pipeline-stocks.html) · [Forbes — Nvidia jumps on reported US government stake](https://www.forbes.com/sites/siladityaray/2026/12/01/nvidia-shares-jump-4-after-report-says-trump-is-weighing-government-stake-in-chipmaker/) · [Forbes — Fed rate hike firmly expected December 9](https://www.forbes.com/sites/simonmoore/2026/11/30/fed-rate-hike-on-december-9-firmly-expected/) · [Forbes — best undervalued stocks for December 2026](https://www.forbes.com/sites/investor-hub/article/best-undervalued-stocks-december-2026/) · [Benzinga — Dow, S&P 500, Nasdaq futures rise as investors focus on Huang hearings](https://www.benzinga.com/markets/equities/26/12/63735401/stock-market-today-dow-sp-500-and-nasdaq-100-futures-rise-as-investors-focus-on-jensen-huang-hearings-nvda-mrvl-rbrk-in-spotlight) · [Benzinga — why Nvidia stock is surging Tuesday](https://benzinga.com/markets/tech/26/12/63736750/why-is-nvidia-stock-surging-tuesday) · [Benzinga — Micron surges again Tuesday](https://www.benzinga.com/markets/tech/26/12/63738532/micron-stock-surges-again-tuesday-whats-going-on) · [Benzinga — top 5 downgrades for Tuesday](https://www.benzinga.com/analyst-stock-ratings/downgrades/26/12/63739214/this-stryker-analyst-turns-bearish-here-are-top-5-downgrades-for-tuesday) · [Benzinga — Alcoa Q3 2026 earnings call transcript](https://www.benzinga.com/news/26/10/62401644/alcoa-q3-2026-earnings-call-transcript) · [Fox Business — Huang heads to Capitol Hill](https://www.foxbusiness.com/fox-news-tech/nvidia-ceo-jensen-huang-heads-capitol-hill-chipmaker-faces-scrutiny-over-china) · [Trefis — S&P 500 movers, Dec 1](https://trefis.com/stock/spy/articles/630038/sp-500-movers-winners-be-stx-panw-losers-lulu-lvs-cdw/2026-12-01) · [Trefis — Sterling Infrastructure is down 35%](https://www.trefis.com/stock/strl/articles/626154/sterling-infrastructure-stock-is-down-35-time-to-buy/2026-11-18) · [SEC 8-K — Sterling Infrastructure Q3 2026 earnings release](https://www.sec.gov/Archives/edgar/data/0000874238/000087423826000122/a20261028ex991earningsrele.htm) · [SEC 8-K — Weatherford Q3 2026 earnings release](https://www.sec.gov/Archives/edgar/data/0001603923/000160392326000118/a2026-q3ex991earningsrelea.htm) · [SEC 8-K — Alcoa Q3 2026 earnings release](https://www.sec.gov/Archives/edgar/data/0001675149/000119312526422891/aa-ex99_1.htm) · [SEC Form 425 — Alcoa / South32 AliGroup](https://www.sec.gov/Archives/edgar/data/0001675149/000095010326015727/dp255130_425.htm) · [SEC 8-K — Primoris Q3 2026 earnings release](https://www.sec.gov/Archives/edgar/data/0001361538/000136153826000035/prim-ex99.htm) · [SEC 8-K — Innospec Q3 2026](https://www.sec.gov/Archives/edgar/data/0001054905/000119312526333724/iosp-ex99_1.htm) · [SEC 8-K — Atkore Q3 FY2026](https://www.sec.gov/Archives/edgar/data/0001666138/000162828026051510/atkr3q26exhibit991.htm) · [GuruFocus — Innospec Q3 2026 call highlights](https://www.gurufocus.com/news/9171776/innospec-inc-iosp-q3-2026-earnings-call-highlights-revenue-up-7-to-4736-million-as-adjusted-eps-climbs-15) · [GuruFocus — Alcoa Q3 2026 call highlights](https://www.gurufocus.com/news/9126930/alcoa-corp-aa-q3-2026-earnings-call-highlights-strong-cash-flow-and-strategic-growth-amid-market-headwinds) · [GuruFocus — Primoris Q3 2026 results](https://www.gurufocus.com/news/9167394/primoris-services-corp-reports-q3-2026-earnings-adjusted-eps-of-120-surpasses-analyst-expectations-while-revenue-falls-short-at-20-billion) · [Motley Fool — under-the-radar AI infrastructure stock crushes estimates](https://www.fool.com/investing/2026/11/03/this-under-the-radar-ai-infrastructure-stock-just-crushed-estimates-and-raised-guidance/) · [Motley Fool — Argan vs Comfort Systems](https://www.fool.com/investing/2026/07/13/argan-vs-comfort-systems-usa-which-ai-infrastructu/) · [Motley Fool — best defense stocks for 2026](https://www.fool.com/investing/stock-market/market-sectors/industrials/defense-stocks/) · [Morningstar — basic materials sector valuation](https://www.morningstar.com/stocks/basic-materials-sector-falls-leaving-opportunities-chemicals-agriculture) · [Morningstar — best energy stocks to buy](https://www.morningstar.com/stocks/best-energy-stocks-buy) · [MEQIRI — specialty chemicals screen, Nov 13 2026](https://meqiri.com/en/stocks/industry/chemicals-specialty) · [ING via FXStreet — OPEC+ delays 2027 quota decision](https://fxstreet.com/news/oil-opec-delays-2027-quota-decision-as-risk-premium-fades-ing-202611300709) · [FXStreet — ISM Manufacturing PMI preview](https://fxstreet.com/news/us-ism-manufacturing-pmi-set-to-show-a-moderate-slowdown-in-business-activity-202612011200) · [Investing.com — key economic data, week of Nov 30–Dec 4](https://in.investing.com/news/stock-market-news/key-economic-data-to-watch-the-week-of-nov-30dec-4-2026-93CH-5730980) · [Investing.com — Sterling Q3 2026 slides](https://www.investing.com/news/company-news/sterling-q3-2026-slides-einfrastructure-drives-tripledigit-growth-93CH-4984591) · [Investing.com — JPMorgan downgrades Kaiser Aluminum](https://in.investing.com/news/stock-market-news/jpmorgan-downgrades-kaiser-aluminum-stock-rating-on-valuation-93CH-5368370) · [Investing.com — Freedom Broker cuts Alcoa target](https://www.investing.com/news/analyst-ratings/freedom-broker-cuts-alcoa-stock-price-target-on-lower-aluminum-outlook-93CH-4960564) · [TradingView — Alcoa, Kaiser started Overweight at Barclays](https://www.tradingview.com/news/seekingalpha:0c9eaee67094b:0-alcoa-kaiser-aluminum-started-overweight-at-barclays-in-a-positive-near-term-aluminum-outlook/) · [Simply Wall St — Sterling Infrastructure backlog and valuation](https://simplywall.st/stocks/us/capital-goods/nasdaq-strl/sterling-infrastructure/news/sterling-infrastructure-strl-highlights-us7b-backlog-is-the) · [SpotGamma — Marvell earnings preview](https://spotgamma.com/marvell-earnings-preview-options) · [Seoul Economic Daily — Morgan Stanley cuts Marvell target](https://en.sedaily.com/world/2026/12/01/morgan-stanley-cuts-marvell-target-347-percent-a-day-before) · [TipRanks — stocks reporting earnings December 1 2026](https://www.tipranks.com/news/these-are-the-stocks-reporting-earnings-today-december-1-2026) · [TipRanks — Wall Street's top analyst calls](https://tipranks.com/news/the-fly/roblox-upgraded-progressive-downgraded-wall-streets-top-analyst-calls-thefly-news) · [DailyTradeAlert — analyst upgrades and downgrades for 12/1](https://dailytradealert.com/2026/12/01/analyst-upgrades-and-downgrades-for-tuesday-12-1/) · [MLQ.ai — what to watch Tuesday Dec 1](https://mlq.ai/news/what-to-watch-tuesday-dec-1-ism-jolts-marvell-and-the-characterai-auction/) · [Kalkine — what to watch this week](https://kalkine.com/news/general-news/what-to-watch-this-week-ism-jolts-nvidia-testimony-jobs-data-and-marvell-earnings) · [Eurasia Business News — US market November 30 2026](https://eurasiabusinessnews.com/2026/12/01/u-s-stock-market-today-november-30-2026-nasdaq-leads-as-tech-rally-rolls-on-oil-at-84-and-gold-at-3665/) · [STL.News — Nasdaq leads November 30 rally](https://www.stl.news/stock-market-today-november-30-2026/) · [EnergyNow — oil rebounds on Middle East shipping threats](https://energynow.com/2026/12/oil-prices-rebound-on-middle-east-shipping-threats-after-wti-and-brent-suffer-steep-november-losses/) · [Yahoo Finance — Targa and US midstream peers after the Kinetik deal](https://finance.yahoo.com/energy/articles/targa-resources-stock-2-us-060841021.html) · [Yahoo Finance — Appalachian gas and AI power demand](https://finance.yahoo.com/news/ai-endless-thirst-power-driving-095100018.html) · [Yahoo Finance — 3 infrastructure stocks fueling the data center boom](https://finance.yahoo.com/markets/stocks/articles/3-infrastructure-stocks-fueling-data-122000746.html) · [Yahoo Finance — Argan backlog 80% natural gas](https://finance.yahoo.com/energy/articles/argans-backlog-80-natural-gas-150000646.html) · [Yahoo Finance — Weatherford Q3 2026 call highlights](https://finance.yahoo.com/markets/stocks/articles/weatherford-international-plc-wfrd-q3-230235663.html) · [Yahoo Finance — Leidos quote and estimates](https://finance.yahoo.com/quote/LDOS/) · [Defense World — Sterling Infrastructure consensus targets](https://www.defenseworld.net/2026/12/01/algert-global-llc-buys-9289-shares-of-sterling-infrastructure-inc-strl.html) · [Webull — Alcoa pops after Q3 earnings](https://www.webull.com/news/15760532538008576) · [Daily Political — Leidos FY2026 guidance](https://www.dailypolitical.com/2026/08/04/leidos-nyseldos-releases-fy-2026-earnings-guidance.html) · [Stocktwits — futures climb after November rout](https://stocktwits.com/news-articles/markets/equity/dow-s-and-p-500-nasdaq-futures-climb-after-november-rout-be-lulu-ibrx-rbrk/cNPCxnfR98N) · [247wallst — Sterling Q3 2026 backlog](https://247wallst.com/cards/sterling-infrastructure-q3-2026-earnings-strl-01m62416tytxtxxdmmjpbma0bj) · [Pomegra — Fed hike priced at 95% after 3.8% PCE](https://pomegra.io/news/fed-rate-hike-on-dec-9-priced-at-95-after-38-pce) · [Bitrue — Fed rate hike December 2026 odds](https://www.bitrue.com/blog/fed-rate-hike-december-2026)*

*This report is for informational purposes only and does not constitute financial advice. Prices and multiples herein could not be verified against a live quote provider in this session and are dated or derived as labelled throughout; verify independently before making any investment decision.*
