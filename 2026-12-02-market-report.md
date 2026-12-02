# Daily Market Report — Wednesday, December 2, 2026

**Compiled:** Wednesday, December 2, 2026, 08:20–09:20 AM ET (pre-market, ahead of the 9:30 AM open) | **Spotlight rotation:** Day-of-year 336 → 336 mod 6 = **0 → Semiconductors & Semicap Equipment**

> **Timing note — read this first.** This report was written **before the opening bell**. Every "last close" figure below is **Tuesday, December 1**. Forward-looking index figures are **futures**, not closes. Today's ADP print (8:15 AM ET) landed essentially as this was being finalized and the regular session had not begun, so nothing here describes how December 2 actually traded. Where sources disagree on a price or a multiple, the disagreement is stated rather than averaged away. Valuation multiples in the Stock Picks section are computed from the most recent verifiable closes and company-issued guidance, and the vintage of each input is labelled.

> **Methodology note on connectivity.** The scheduled run's `curl` reachability probe to google.com failed on all ten attempts, as it has on prior runs. The agent proxy returned **HTTP 403 — "no rule or network setting allows this host"**, which is a network-policy denial for that specific domain, **not an internet outage**. Web research tooling worked normally throughout and was used for every source cited below. No connection-failure entry was written to `error-log.md`, because logging one would have been false.

---

## Executive Summary

Markets enter Wednesday with the December bounce already losing its grip. Tuesday was genuinely strong — the S&P 500 rose **0.81% to ~7,404**, the Nasdaq Composite **1.31% to ~24,800**, and the index notched its **first three-day winning streak since before Halloween** — but that rally was built substantially on a Semafor report that Washington was weighing an equity stake in Nvidia, and it is unwinding this morning. Nasdaq 100 futures are down roughly **0.5% to 1%** as the chip complex reverses: Marvell is off **6–8%** after guiding well but carrying a ~50% dilution overhang from its all-stock Lumentum purchase, and its CEO's remark about customers migrating toward Ethernet-based architectures has knocked **Astera Labs down ~11%** and **Credo ~10%** by association.

Two things genuinely matter and neither is an equity headline. First, **the Fed is priced to hike on December 9** — not cut. October core PCE at **3.3%** is the hottest since November 2023, Governor Waller has said a **50bp** move "should be considered," and a Reuters poll published today has economists expecting a December hike *and* another in Q1 2027. Friday's November payrolls report is the last major data point before that decision. Second, and more acutely, **the Strait of Hormuz is being mined**. The US Navy counts **17 tankers struck since November 1**; Brent is back to roughly **$95–96** after a **$4+** jump Tuesday, having fallen ~19% in November. That is a genuine supply shock layered on top of a market the IEA still expects to run a record 4.0 mb/d surplus.

Today's spotlight — semiconductors and semicap equipment — is where we think the asymmetry sits, but **not** in the AI-adjacent names being marked down this morning on sentiment. Bernstein and JPMorgan have both sharply raised 2027 wafer-fab-equipment forecasts to **$217–225B**, roughly **+38–39%**, and the growth is **memory-led** (DRAM tools +57%, NAND +58%). The names that capture that are the toolmakers, the metrology vendors and the consumables suppliers — not the networking silicon currently being repriced on an offhand earnings-call comment.

---

## Market Snapshot

Levels are the **Tuesday, December 1 close**. YTD computed against December 31, 2025 closes (S&P 6,845.50; Nasdaq 23,241.99; Dow 48,063.29; Russell 2000 2,481.91).

| Index | Level (Dec 1 close) | Daily Change | YTD Change |
|---|---|---|---|
| **S&P 500** | ~7,404 | **+0.81%** | **+8.16%** |
| **Nasdaq Composite** | ~24,800 | **+1.31%** | **+6.70%** |
| **Dow Jones Industrial Average** | ~50,935 | **+0.22%** | **+5.97%** |
| **Russell 2000** | 2,766.06 | **+0.54%** | **+11.45%** |
| **VIX** | 19.26 | **−12.3%** (−2.70) | back below 20 |

*Source conflicts, flagged:* Business Upturn gives more precise prints — S&P **7,406.73**, Nasdaq **24,810.47**, Dow **50,934.41** — versus the AP-derived rounded figures above; on the Business Upturn levels YTD becomes +8.20% / +6.75% / +5.97%. Motley Fool puts the S&P gain at 0.83% rather than 0.81%. A Yahoo Finance piece labelled the session "Monday," which is wrong — December 1, 2026 was a Tuesday. Yahoo's index widgets show VIX at 19.69 and 19.95, which look like intraday snapshots rather than the official close; the 19.26 figure is corroborated by two independent recaps and is used here. Russell 2000 is 2,766.06 per one recap and 2,765.65 per Yahoo's historical table — immaterial.

**Context that the one-day table hides:**
- **November was ugly.** S&P 500 **−3.1%**, Nasdaq Composite **−3.8%**, Dow **−1.8%** — the S&P's **worst November since 2008** and its **third consecutive monthly decline**.
- **The index is still well off its high.** The S&P 500's record close is **7,818.93, set October 6, 2026**. Tuesday's close leaves it roughly **5.3% below** that. The November 20 low of **6,910.39** was **11.62%** below the record — a genuine correction that has only partially retraced.
- **Volatility has collapsed fast.** VIX is down about **34% in a week** and briefly touched **40** during last month's rout. A sub-20 VIX eight days before a likely Fed hike and three days before payrolls is a market pricing in very little.
- **Commodities:** Brent **~$95–96**, WTI **~$86.54**, both sharply higher on Hormuz. Brent fell roughly **19%** across November before this reversal.

---

## Macro & Monetary Environment

### The Fed is hiking, and the only live question is by how much

This remains the single most mispriced fact in retail market commentary: the December 8–9 FOMC meeting is expected to deliver a **rate increase**, not a cut. The policy range is expected to move to **4.00–4.25%**, and sources put that as fully priced. A **50bp** move has not been entirely ruled out — Governor **Christopher Waller** said in mid-November that "a 50-basis-point hike in the policy rate should be considered at the December meeting," which is a remarkable sentence from a governor who spent 2024–25 on the dovish wing.

A **Reuters poll published today (December 2)** found a majority of economists expect a hike on December 9 **and another in Q1 2027**. One respondent: "We're currently forecasting December and March hikes."

### The inflation data forcing the issue

| Measure | Latest (October) | Prior | Comment |
|---|---|---|---|
| **Core PCE (YoY)** | **3.3%** | 3.1% (Sept) | Hottest since **November 2023** |
| **Core PCE (MoM)** | **+0.3%** | +0.3% | Matching, not decelerating |
| **Headline PCE (YoY)** | **3.8%** | — | Well above target |
| **Cleveland Fed nowcast (Dec core PCE)** | **~3.34%** | — | Updated 12/01 — no relief forecast |

Core inflation is not drifting back toward 2%; it is drifting away from it, and the nowcast says December brings no improvement. That is the entire explanation for why a tightening cycle has resumed.

### This week's calendar

| When | Release | Consensus | Why it matters |
|---|---|---|---|
| **Wed Dec 2, 8:15 AM** | **ADP employment (Nov)** | **80K** (prior 86K) | First private read before Friday. One source lists 72.5K — consensus is not settled. |
| **Thu Dec 3, 10:00 AM** | **ISM Services PMI** | **54.5** (unchanged) | The **prices paid** sub-index (prior **73**) is the real tell on whether cost pressure has reached services. |
| **Fri Dec 4** | **November Employment Situation (NFP)** | — | **The** data point before December 9. |

A hot payrolls number Friday makes 50bp a live conversation. A weak one does not get you a cut — it gets you a hike into a slowing labor market, which is a materially worse backdrop for equities than the one currently priced by a 19 VIX.

---

## Geopolitical Factors

### The Strait of Hormuz is the story

This has escalated from a risk premium into an actual supply disruption, and markets are still treating it as the former.

- **The attacks are systematic.** Iran's Revolutionary Guards said two tankers caught fire after striking mines Tuesday night — one near **Khasab, Oman**, one in the eastern strait — and claimed **four** "non-compliant" tankers were hit over the preceding 24 hours. Iran links the strikes to vessels using a southern route it considers unauthorised.
- **The cumulative count is large.** The **US Navy's Maritime Trade Operations** centre says **17 tankers have been struck since November 1**. Maritime intelligence firm **Kpler** counted **19** attacks during November. Outlets differ on individual incident counts.
- **Flows are measurably down.** One outlet reports attacks now average roughly **one per day**, with oil flows through the strait falling to **10–12 million bpd** from a late-September peak of **17 million bpd**. *This is a single source and should be treated with caution* — but if even directionally right, it is a loss of 5–7 mb/d from the world's most important chokepoint, through which roughly **a fifth of global seaborne oil** passes.
- **Context:** this sits inside a **nine-month Iran conflict**, with Trump stating the US "no longer needs a deal." A full closure of the strait remains unconfirmed.

### The bearish offset is real

The reason oil is at $95 and not $130 is that the supply backdrop was extraordinarily loose going in:
- The **IEA forecasts a record global surplus of 4.0 mb/d for 2026**.
- **US output** hit **14.065 million bpd** in the week to November 20, near record levels.
- **OPEC+ failed to agree quotas** at its November 29 meeting, heightening oversupply concerns.
- The US has pressed **Venezuela and Iraq** to consider leaving OPEC. Venezuela is **<1% of global output**, so the direct price impact is negligible, but it raises medium-term spare-capacity additions that could cap prices once the risk premium fades.

As one Reuters-cited analyst put it, "The oil market is caught in this tug of war between the physical and geopolitical risk." **Our read:** a 4 mb/d surplus is a thick cushion, but it is a cushion against *gradual* oversupply, not against the sudden loss of a chokepoint. The asymmetry in oil is to the upside, and equity markets at a 19 VIX are not paid to be short that tail.

---

## Sector Deep Dives

### Today's Spotlight: Semiconductors & Semicap Equipment

#### The setup: forecasts have been revised up violently, and the stocks have not followed

The most important development in this sector over the past six weeks has nothing to do with Nvidia's share price. It is that the sell side has **dramatically raised** its wafer-fab-equipment (WFE) outlook, and the revisions are concentrated in **memory**.

| Forecaster | 2026 WFE | 2027 WFE | 2028 WFE | Note |
|---|---|---|---|---|
| **Bernstein** (Nov 2026) | $156B | **$217B** | $279B | 2027 plans "largely locked in"; **DRAM tools +57%, NAND +58%** in 2027 |
| **JPMorgan** (~7 wks ago) | $163B (+31%) | **$225B (+38%)** | — | Memory supply-demand gap through 2028; **HBM prices +54% in 2027** |
| **SEMI** (~1 yr ago) | — | $135.2B | — | **Stale** — predates the upgrades, ignore |

The spread between the stale SEMI number and the current bank numbers is roughly **60%**. That is the gap the market is still digesting. Two independent houses now model 2027 WFE growth of **~38–39%**, driven by memory capex that Bernstein describes as already committed.

Meanwhile the equipment group's **forward P/E sits in the mid-teens** against a trailing multiple near **25** — the classic signature of a group whose earnings are expected to inflect upward faster than its price has moved. One sector piece frames this explicitly as a "valuation reset" with profitability still well above industry averages.

#### Why we are not chasing the AI-networking silicon

This morning offers a clean illustration of the risk in the crowded part of the trade. Marvell reported a **record $3.16B quarter**, beat on EPS ($1.11 vs $1.09), and guided the current quarter **above** expectations — and the stock is down **6–8%**. Two reasons: HSBC's Frank Lee notes the all-stock Lumentum acquisition implies roughly **50% dilution**, an overhang that will not clear quickly; and CEO Matt Murphy's comment about customers shifting toward **Ethernet-based architectures** was read by TD Cowen as a negative for custom-interconnect names. **Astera Labs fell ~11.2% to ~$201** and **Credo ~10%** on that read-through alone — neither of them reported.

When good results plus raised guidance produce an 8% decline, and peers drop 10%+ on a sentence in someone else's call, the group is priced for perfection and positioned accordingly. That is a reason to own the **picks and shovels** rather than the architecture bets.

#### Where the durable value sits

Three structural observations shape today's picks:

1. **Consumables beat tools on cyclicality.** Materials and process chemicals scale with **wafer starts**, not with tool purchase orders, which makes revenue far smoother than equipment through a capex cycle — while still capturing the volume growth.
2. **Advanced packaging is the genuine bottleneck.** ASE's Q3 commentary was the clearest supply-chain confirmation yet that the binding constraint on AI hardware has moved from end demand to advanced packaging capacity. ASE raised 2026 LEAP revenue guidance above **$4B** (from $3.7B), expects 2027 LEAP revenue to **roughly double again**, and lifted 2026 capex by **$2.0B to $10.5B**. Everyone selling metrology, inspection and bonding equipment into that build is a beneficiary.
3. **Memory-led WFE favours implant, metrology and materials** over lithography, which is already fully valued.

#### Names screened and deliberately excluded

Discipline matters more than breadth here, so the following were examined and rejected, with reasons:

- **Qorvo (QRVO)** — **no longer independently traded.** It completed a combination with Skyworks and has ceased to exist as a separate listed security. Any screen still surfacing it is stale. *Flagging this because several aggregators still carry it.*
- **Cohu (COHU)** and **FormFactor (FORM)** — both carry a Zacks **Value Score of F**. Cohu's forward P/S of **5.8x** sits far above its own five-year average of **2.4x**, and one fair-value estimate ($35.50) sits *below* its $45.59 close. Good businesses, wrong entry point for a valuation-based report.
- **Camtek (CAMT)** — genuinely well-positioned in advanced-packaging inspection, but at **~33x normalized P/E and ~9x sales** (and a GAAP P/E cited as high as 146.9x) the multiple already reflects it.
- **ASE Technology (ASX)** — excellent operational momentum (Q3 revenue **+45% YoY**, record NT$244.2B, EPS beat by 12.7%), but the ADR at roughly **$683** sits near the top of a **$206–765** 52-week range. The thesis is right; the price is not a value entry.
- **Tower Semiconductor (TSEM)** — fair-value estimates range from GuruFocus's **$59.84** ("significantly overvalued") to TickerSpark's **$320**, with quoted trailing P/Es between **58x and 98x** and price snapshots between **$134 and $279**. That dispersion is too wide to underwrite responsibly.
- **Lattice (LSCC)** — strong growth (~76% sales, ~103% EPS consensus for 2026) but at **~15.4x forward sales** versus Silicon Motion's 3.7x for comparable growth, it is the more expensive way to express the same idea.
- **Teradyne (TER)** — spectacular quarter (revenue +75%, earnings +218%, ~32% operating margin) but at roughly **45x P/E and ~35x EV/EBITDA**, already re-rated. *Note: Yahoo's market-cap figures for TER are internally inconsistent ($34.8B vs $62.7B) — treat that page with caution.*

### Artificial Intelligence

**The Nvidia overhang turned legal and political this week.** Jensen Huang sat for **closed-door congressional interviews on Tuesday** — not a public hearing, a distinction several outlets blurred. The accounts conflict in a way that matters:

- **CNBC**, citing lawmakers who questioned him, reports Huang **acknowledged that some Nvidia chips had been diverted to China**. Rep. Gregory Meeks said Huang conceded diversion occurred — but, importantly, **did not specifically say Huang believed Nvidia chips were being diverted**. That gap between "diversion happened" and "we knew" is the entire legal question.
- **Huang's own position:** Nvidia complied with all applicable export-control and national-security laws and did not sell restricted chips to any customer it believed was diverting them. His written testimony argued that restricting US suppliers would hand **Huawei a protected home market** to build scale.
- **NPR** reports lawmakers describing **"willful blindness,"** with one Democrat laying out a roadmap for further investigation of Huang, Nvidia and the administration. Under US export law, **willful avoidance counts** — which is precisely why the "belief" framing in Huang's testimony is being scrutinised.
- Huang also said he did not believe he ever provided sensitive information to **Alice Huang**, described in reporting as a suspected Chinese intelligence asset.

Nvidia is **−1.7% pre-market**. Note the whipsaw: Tuesday's rally was substantially driven by a Semafor report that the administration was "seriously considering" an equity stake in Nvidia along the lines of its ~10% Intel position — an unconfirmed report of an idea that, by Semafor's own account, had not been raised with the company. Today the same name is down on testimony read-through. **A stock moving 4% up and 2% down on successive unconfirmed Washington narratives is not being priced on fundamentals.**

**The capex-versus-revenue debate remains unresolved.** The bear case centres on two loss-making labs underwriting the build-out: OpenAI's roughly **$20B ARR** against **$1.4 trillion** in data-centre commitments, partly debt-funded. Bulls counter that Powell has noted today's highly valued companies "actually have earnings," and Anthropic has pointed to a profitable quarter with revenue above $10B. Combined 2026 hyperscaler capex is estimated near **$690B**, with 2027 projections ranging from **$1.2T (Street) to $1.3T (Nvidia) to $1.5T (Morgan Stanley)**. The **IMF named an AI-related correction a top financial-stability risk on October 13**. No hyperscaler has yet cut capex guidance — that remains the signal to watch, along with data-centre debt pricing.

*Caveat: the freshest available sourcing on this debate is roughly two weeks old and much of it is advocacy writing rather than neutral analysis. Treat the capex figures as estimates, not filings.*

### Technology (Broad)

Tuesday's advance was **led by chips and AI names**, with one report also tying gains to the Nvidia-stake story and another noting oil's jump. The three-day winning streak — the first since before Halloween — came after a November in which the Nasdaq lost 3.8%.

This morning the leadership is reversing, and the dispersion is extreme. **GitLab is up 25–30.5% to ~$62.09**; **MongoDB is down ~12.4% to ~$294.41**; **Okta −8–9%**; **Marvell −6–8%**; **Astera Labs −11.2%**; **Credo −10%**. Nasdaq futures are down 0.5–1% while **Dow futures are up ~0.22%** and S&P futures are off ~0.29% — a clean rotation signature out of high-multiple growth and into the index with the least AI beta.

*Note on premarket data: stockanalysis.com's biggest premarket gainer is a micro-cap (Verde Clean Fuels, +152%) — standard low-float noise, not a signal.*

### Hardware & Semiconductors

Covered in depth in the spotlight above. The one-line summary: **the 2027 equipment forecast has been revised up ~38–39% by two independent banks, memory is the driver, and the group's forward multiple is in the mid-teens against a trailing 25x.** Today's weakness is concentrated in AI-networking silicon on a sentiment read-through, not in the capital-equipment chain.

Worth watching: **HBM pricing is forecast up 54% in 2027** (JPMorgan), with the memory supply-demand gap persisting through 2028. The principal risks to the WFE thesis are **Samsung and SK hynix 2027 DRAM capex decisions** and **China memory tool orders**, which hinge on export controls — the same controls now the subject of the Huang investigation. Those two stories are more connected than they look.

### Software & SaaS

A brutal, highly bifurcated print cycle. All three of Tuesday night's major reporters **beat on headline numbers and fell anyway** — the market is paying for guidance and margin quality, not beats.

| Company | Result | Reaction | What actually mattered |
|---|---|---|---|
| **GitLab (GTLB)** | Adj EPS **$0.24** vs $0.20; revenue **+20% YoY to $293.6M**; FY27 revenue guide raised to **$1.156–1.158B** | **+25% to +30.5%** | Raised guidance *and* strong bookings. Piper Sandler lifted its target to **$65** but **kept Neutral**; Needham to **$75**. |
| **Okta (OKTA)** | Adj EPS **$1.04** vs $0.93; FY27 guidance **raised** | **−8% to −9%** | Q4 adj EPS guide of **$0.97–0.99** sits **below** $1.03 consensus. Raising the year while guiding the quarter down reads as back-loading. |
| **MongoDB (MDB)** | Beat; full-year outlook **raised** | **−11% to −12.4%** | Q3 non-GAAP **gross margin** came in slightly below estimates. A few basis points of margin outweighed a raised outlook. |

**The lesson for positioning:** in a tape where the Fed is hiking, multiple compression is the dominant risk for long-duration software. A beat-and-raise is no longer sufficient; the market is demanding that margin trajectory be intact too. GitLab cleared that bar. Okta and MongoDB did not.

### Analyst Actions (December 2)

Upgrades outnumbered downgrades. Confirmed moves: **Citi** raised **ABB** neutral → buy; **Wells Fargo** raised **Amgen** to overweight; **RBC** lifted **Cemex** to outperform; **Goldman Sachs** moved **Danske Bank** and **Elia Group** to buy. Also in play across the day's roundups: Gilead, Target, Marvell, Phillips 66, Marathon Petroleum, Siemens Energy, Munich Re, Newell Brands.

*Tuesday's notable downgrades:* BofA's Sachin Jain cut **GSK** Neutral → Underperform; BMO's John McNulty cut **Ashland** Outperform → Market Perform; a **Stryker** downgrade also landed.

*Flagged as unconfirmed:* a Finwire roundup reports JPMorgan cutting **Hammond Power Solutions** to neutral and Roth initiating **Lycos Energy** at buy, but that article's date is ambiguous and it is not treated as confirmed for December 2. The full downgrade table for today was truncated in available sourcing, so this list is **incomplete on the downgrade side**.

---

## Stock Picks — Valuation-Based

Five names, five distinct sub-sectors, all within or directly adjacent to today's semiconductor spotlight. **Zero Magnificent Seven names. Zero companies above $1T market capitalization** — the largest here is roughly $25B. Every ticker is absent from the trailing-seven-report exclusion list and from the full trailing month of semiconductor selections.

The organizing thesis: **own the capital-equipment and materials chain into a memory-led 2027 WFE upcycle that two independent banks have just revised up ~38–39%, rather than the AI-networking silicon currently being repriced on sentiment.**

---

### 1. ACLS — Axcelis Technologies, Inc. *(Ion implantation equipment — WFE)*

**Thesis.** Axcelis sells ion implanters, a tool category levered to both the mature-node/power-device recovery and to memory, where Bernstein models **DRAM tool spending +57% and NAND +58% in 2027**. Management's own tone has inflected over the year: the Q1 release expected 2026 revenue roughly **flat**, and by Q2 it expected **year-over-year growth** — guidance moving up through a year is the signature of a cycle turning.

**Valuation metrics** *(price/cap from a December 2 MarketBeat-syndicated note; multiples trailing)*
- Price: **$110.29** (Dec 2 open) · Market cap: **~$3.41B** · Trailing P/E: **~32.8x**
- Consensus target: **$145.33** (≈ **+32%**), rating **Moderate Buy**
- *Reference point:* closed **$100.07** on Oct 30 with a ~$3.1B cap — the stock has moved ~10% in a month, so the entry is less attractive than it was.

**Growth profile.** Q3 2026 revenue **$237.8M**, non-GAAP EPS **$1.26** (vs $1.21 a year earlier). Q4 2026 guidance: revenue **~$275M**, non-GAAP EPS **~$1.50** — roughly **+16% sequential revenue** and **+19% sequential EPS**. That is an acceleration, not a plateau.

**Competitive moat.** Ion implantation is a consolidated, high-barrier niche with deep process-recipe lock-in; implanters are qualified into specific fab processes and are extremely sticky once designed in. Axcelis holds a strong position in power devices (SiC/IGBT) where it is not competing head-on with the large-cap WFE vendors.

**Key risk.** **China export-control exposure** is the dominant one — Axcelis has historically carried meaningful China revenue, and the Huang investigation signals the policy direction is toward tightening, not loosening. Secondary: mature-node and power-device demand (autos, industrial) is softer than AI demand, and orders are lumpy quarter to quarter.

**Rating: Buy.**

---

### 2. ONTO — Onto Innovation Inc. *(Process control, metrology & advanced-packaging inspection)*

**Thesis.** The purest listed expression of the advanced-packaging bottleneck that ASE just confirmed is the binding constraint on AI hardware. Management guided **advanced packaging to grow over 80% in 2026** with **panel revenue doubling**, and the backlog has gone vertical.

**Valuation metrics** *(dispersion flagged — see caveat)*
- **Forward P/E: ~17x** (Zacks, ~16 days old) to **~30x** (Zacks, ~1 day old). Older sources cite 38–42x but reflect earlier share prices.
- Trailing GAAP P/E screens near **82x** on the twelve months to June 2026 — **this is misleading**: it predates the revenue ramp, during which trailing profit had *fallen* to $133M from $200M. The forward/trailing gap is the earnings inflection, not a valuation trap.
- Simply Wall St raised fair value to **$220** from $160; forecast EPS growth **31.6%/yr**, revenue **18.9%/yr**.

> ⚠️ **Caveat, stated plainly:** the forward P/E range across sources (17x–30x) is unusually wide and the dates are inconsistent. Verify a live quote before acting. We are comfortable with the *direction* of the fundamentals because they come from the company's own 8-K and call; we are less comfortable with any single multiple quoted here.

**Growth profile.** Q3 2026 revenue **$409.7M, +88% YoY**. Non-GAAP diluted EPS **$2.44** (beat the $2.31 consensus by $0.13); GAAP EPS $0.95. Q4 guidance: revenue **$430–450M**, non-GAAP EPS **$2.59–2.79**. Full-year 2026: **~$1.485B at the midpoint, over +45% growth**. **Backlog topped $1.3B.** Shares rose ~12% on the print.

**Competitive moat.** Metrology and inspection are qualified per-process and per-customer, with switching costs measured in quarters of requalification. Onto's position in **panel-level packaging** — a format shift the industry is only beginning — is a genuine first-mover advantage rather than a share-gain story.

**Key risk.** The multiple leaves little room for a packaging-capex digestion quarter. If ASE or the OSATs pause capex even one quarter, a stock carrying a 30x forward multiple and an 88% growth comp de-rates hard. Concentration in a handful of packaging customers amplifies this.

**Rating: Buy.**

---

### 3. ENTG — Entegris, Inc. *(Semiconductor materials, consumables & process chemistries)*

**Thesis.** The smoothest way to own semiconductor volume growth. Entegris sells filtration, advanced materials and process chemistries that scale with **wafer starts**, not with tool purchase orders — so it captures the volume upcycle without the order-book whiplash that makes equipment names unownable for many mandates. It has de-rated alongside the group despite that structurally better revenue profile.

**Valuation metrics**
- Consensus target: **$187.17**, implied upside **≈ +46%**. *(An earlier aggregator put the target at $181.67 with only 14% implied upside — the gap reflects the share price falling between those two snapshots, which is itself the opportunity.)*
- November 2026 Capital Markets Day: long-term revenue **CAGR target ~15%**, plus a **$500M buyback** authorization.

**Growth profile.** Q2 2026 net sales **$883M**, non-GAAP diluted EPS **$0.93**. The 15% long-term CAGR target set at the November analyst day is management putting a stake in the ground *after* the WFE upgrades — a reasonable signal of confidence in 2027 visibility. The $500M repurchase alongside it indicates the board views the shares as undervalued.

**Competitive moat.** The strongest in this list. Process chemistries and filtration media are **qualified into specific customer process flows** and changing a supplier requires requalification that can take a year or more and risks yield. That produces recurring, consumable-like revenue with pricing power — the closest thing to a razor-blade model in semis.

**Key risk.** China revenue exposure under tightening export controls, and timing risk on node transitions — Entegris's content-per-wafer gains depend on customers actually moving to advanced nodes on schedule. A delayed node transition defers the revenue rather than destroying it, but the multiple would compress in the interim.

**Rating: Strong Buy.**

---

### 4. SIMO — Silicon Motion Technology Corp. *(NAND flash & SSD controllers — fabless)*

**Thesis.** A fabless controller business undergoing a genuine mix shift from commodity client SSDs into **enterprise storage**, where margins are structurally higher — and it is being valued as though the shift is not happening. At roughly **3.7x forward sales**, it trades at under a quarter of Lattice's 15.4x for a comparable growth profile.

**Valuation metrics**
- **~3.7x forward sales** (vs. LSCC at ~15.4x) · Market cap **~$6.0B**
- Zacks 2026 consensus: **sales +113%, EPS +214%**
- *Bear-case multiples, stated fairly:* one analysis rates SIMO a **Sell** on **~7.0x EV/revenue and 37.2x EV/EBITDA**, with TTM **levered free cash flow of −$197M**.
- Simply Wall St fair-value estimates span **$145 to $243.70** — wide.

> ⚠️ **Caveat:** Motley Fool cites a trailing P/E of **~8.0** in one piece and **~30** in another. Do not rely on any trailing P/E quoted for this name without checking the earnings basis. The forward sales multiple is the more reliable anchor.

**Growth profile.** Q2 2026 net sales **$451.0M, +127% YoY**, with gross margin **50.2%** — margin expansion to 50% is the explicit output of the enterprise pivot, and it has already landed rather than being promised.

**Competitive moat.** Controller design is a multi-year, firmware-heavy discipline with deep NAND-vendor co-development relationships; qualification cycles with hyperscale storage customers run long and are sticky once won. Silicon Motion is one of very few merchant alternatives to in-house controller teams.

**Key risk.** **NAND price cyclicality is brutal and it is the single biggest threat to this thesis** — controller volumes track NAND bit demand, and a memory price reversal would compress both volume and mix. Add customer concentration and the negative trailing levered FCF noted above. This is the highest-beta name in today's list and is sized accordingly in our thinking.

**Rating: Buy.**

---

### 5. POWI — Power Integrations, Inc. *(Power-conversion ICs & GaN — analog/power)*

**Thesis.** A margin turnaround that the market marked flat. Non-GAAP operating margin reached **21.4%**, up **more than 7 points** versus full-year 2025, on only ~6% revenue growth — that is operating leverage arriving ahead of the revenue cycle. **GaN** is leading growth with design wins in energy infrastructure, automotive and data centres, and the stock sits far below consensus value.

**Valuation metrics**
- Consensus target **$71.33**, implied upside **≈ +59%** · Shares ~**$46.80** post-Q3
- Market cap **~$2.81B** *(as of Sept 20, 2026 — the most recent figure located; treat as approximate)*

**Growth profile.** Q3 2026 revenue **$125.5M**, **+5% QoQ / +6% YoY**. Non-GAAP EPS **$0.46**, GAAP **$0.32**. Non-GAAP gross margin **55.2%** — **above the top of company guidance**. Non-GAAP operating margin **21.4%**, up >4 points sequentially.

**Competitive moat.** Power Integrations holds a large, defensible patent estate in high-voltage power conversion and integrates the controller and high-voltage switch on a single die — a genuine architectural advantage that competitors have struggled to replicate at comparable efficiency and BOM cost. Its GaN position is internally developed rather than acquired.

**Key risk.** **The Q4 guide is the clear weak spot** and must be stated plainly: revenue of **$118–126M (midpoint $122M)** sits **below** the ~$124.4M consensus, with non-GAAP operating margin guided down to **19–21%**. Management expects **elevated channel inventory** and **supply constraints in packaging and PCBs** to persist through at least the next quarter. This is a name where the next print could be soft even if the multi-year thesis is right.

**Rating: Accumulate.** *(Deliberately not "Buy" — the near-term guide does not support an aggressive entry, but the 59% gap to consensus value and the margin inflection justify building a position patiently.)*

---

### Picks Rotation Check

**Diversity mandate audit:**
- **Five distinct sub-sectors:** ion-implantation capital equipment (ACLS) · metrology & advanced-packaging inspection (ONTO) · materials, filtration & process chemistries (ENTG) · fabless NAND/SSD controllers (SIMO) · power-conversion ICs & GaN (POWI). ✅ *(mandate: ≥3)*
- **Magnificent Seven names: zero.** ✅ *(mandate: ≥2 outside)*
- **Companies above $1T market cap: zero.** Largest is ENTG at roughly $25B; smallest is POWI at ~$2.8B. ✅ *(mandate: ≤1)*
- **Coverage-reference tickers used as picks: zero.** None of NVIDIA, Microsoft, Google, Meta, TSMC, AMD, Intel, Broadcom, ASML, AMAT, Oracle, Salesforce, ServiceNow, Snowflake or SAP appears among the picks; they are discussed only as sector context, as instructed.

`Exclusion list (last 7 reports — 2026-11-23, 11-24, 11-25, 11-26, 11-27, 11-30, 12-01): CME, EEFT, DLO, QTWO, MKTX, SOFI, BSX, ZBH, NBIX, WAY, ELV, ACM, CRS, FTI, FLS, KNF, ADI, MKSI, PDFS, NVMI, UCTT, GDDY, DT, SPSC, QLYS, TYL, PRGS, GMED, NVST, JAZZ, COR, HRMY, STRL, IOSP, LDOS, WFRD, AA (37 tickers) — today's picks (ACLS, ONTO, ENTG, SIMO, POWI) share 0 names. Zero re-inclusions; the one-name catalyst exception was NOT invoked.`

**Additional rotation discipline.** Because the semiconductor spotlight also fell on **2026-11-26** (ADI, MKSI, PDFS, NVMI, UCTT) and **2026-11-20** (AMKR, PLAB, KLIC, GFS, RMBS), today's slate was constructed to avoid **all ten** of those names plus the full trailing month of semiconductor, hardware and AI-infrastructure selections — **MU, LRCX, SNDK, SWKS, ICHR, NXPI, CDNS, MPWR, BESI, LFUS, OLED, CRDO, TTMI, AEIS, ANET, CEG, UI, CLS, CIEN and COHR**. Today's sector exposure is therefore reached through **ion implantation, panel-level packaging metrology, process consumables, storage controllers and GaN power conversion** — five entry points none of the prior semiconductor reports used. Names screened and rejected with documented reasons (QRVO, COHU, FORM, CAMT, ASX, TSEM, LSCC, TER) appear in the spotlight section above.

---

## Risk Factors

**Ranked by severity for the week ahead.**

**1. A hawkish surprise at the December 9 FOMC — severity: high, probability: moderate.**
A 25bp hike is fully priced; a **50bp** hike is not, and Waller has explicitly put it on the table. With core PCE at 3.3% and the Cleveland Fed nowcasting no December improvement, a hot ISM prices-paid print Thursday or a strong payrolls number Friday makes 50bp a live outcome. **A 19.26 VIX eight days ahead of that meeting is the single most complacent number in this report.**

**2. Strait of Hormuz escalation — severity: high, probability: moderate and rising.**
Seventeen tankers struck since November 1, attacks running roughly daily, and flows possibly down 5–7 mb/d from September levels. The 4.0 mb/d IEA surplus is a real cushion, but it offsets *gradual* oversupply, not the loss of a chokepoint carrying a fifth of seaborne oil. A confirmed closure would move Brent well beyond $96 and reignite exactly the goods inflation the Fed is already fighting — the two top risks on this list are **correlated**, which is what makes them dangerous together.

**3. AI capex narrative cracking — severity: high, probability: low near-term.**
Roughly **$690B** of 2026 hyperscaler capex rests on demand substantially underwritten by two loss-making labs; OpenAI's ~$20B ARR against **$1.4T** in data-centre commitments is the number bears cite. No hyperscaler has cut capex guidance, which is the signal that matters. But this morning demonstrated the fragility of positioning: **Astera Labs −11% and Credo −10% on a single sentence from a competitor's earnings call.** Watch data-centre debt pricing and lab financing terms.

**4. Multiple compression in long-duration software — severity: moderate, probability: high.**
Already underway and visible in last night's prints. Okta raised full-year guidance and fell 9%; MongoDB raised its outlook and fell 12% on a modest gross-margin miss. In a hiking cycle, beats are necessary but no longer sufficient — margin trajectory has become the binding criterion. Expect this to persist through the December prints.

**5. Export-control tightening on semiconductors — severity: moderate, probability: moderate.**
The Huang investigation, with lawmakers alleging "willful blindness" and at least one laying out a roadmap for further inquiry, points toward tighter rather than looser controls. This is a direct risk to **ACLS** and **ENTG** (China revenue) and an indirect one to the entire WFE thesis, since Bernstein's and JPMorgan's 2027 forecasts embed China memory tool orders. **This risk is specific to today's picks and is not hedged by the diversification within the list.**

---

## Bottom Line

Tuesday's three-day winning streak was real but thinly founded — built on an unconfirmed report about a government stake in Nvidia — and it is unwinding this morning as the chip complex reverses on nothing more substantial than a competitor's offhand remark about Ethernet. Beneath that noise, two facts are not in dispute: **the Fed is hiking into 3.3% core inflation on December 9, and the Strait of Hormuz is being actively mined.** A VIX at 19.26 prices neither, which argues for owning cash flow and consumables rather than narrative and multiple.

Within today's semiconductor spotlight, the asymmetry is **not** in the AI-networking silicon being marked down on sentiment — it is in the capital-equipment and materials chain that Bernstein and JPMorgan have just revised up **~38–39% for 2027**, memory-led, with the group's forward multiple still in the mid-teens against a trailing 25x. **Own the picks and shovels; let someone else trade the architecture bets.**

---
*Sources: [Yahoo Finance — Dec 1 market news](https://finance.yahoo.com/markets/stocks/articles/stock-market-news-dec-1-075900786.html), [Motley Fool — Stock Market Today, Dec. 1](https://www.fool.com/coverage/stock-market-today/2026/12/01/stock-market-today-dec-1-stocks-roar-back-after-a-brutal-november-is-wall-street-setting-up-for-a-december-rally/), [Business Upturn — US stocks close](https://businessupturn.com/usa/money/us-markets/us-stocks-rise-at-close-as-nasdaq-leads-december-gains/), [CappNotes — Closing Look, Dec 1](https://cappnotes.substack.com/p/closing-look-tuesday-december-1-2026), [247wallst — S&P worst November since 2008](https://247wallst.com/investing/2026/12/01/its-official-the-sp-500-just-had-its-worst-november-since-2008/), [247wallst — VIX drops 34%](https://247wallst.com/investing/2026/12/01/cboe-volatility-index-vix-drops-34-in-a-week-but-4-major-catalysts-could-reignite-wall-streets-fear-gauge/), [Portfolio Terminal — market close data](https://portfolio-terminal.com/markets/stock-market-close), [Bloomberg — Dec 2 live updates](https://www.bloomberg.com/news/articles/2026-12-01/stock-market-today-dow-s-p-live-updates), [CNBC — biggest premarket movers Dec 2](https://www.cnbc.com/2026/12/02/stocks-moving-the-most-today-live-updates.html), [CNBC — biggest movers Dec 1](https://www.cnbc.com/2026/12/01/stocks-moving-the-most-today-live-updates.html), [Benzinga — Marvell, Credo, MongoDB premarket](https://www.benzinga.com/trading-ideas/movers/26/12/63784719/marvell-posts-mixed-q3-results-joins-credo-technology-mongodb-and-other-big-stocks-moving-lower-in-wednesdays-pre-market-session), [Benzinga — GitLab +30%](https://www.benzinga.com/trading-ideas/movers/26/12/63780271/why-gitlab-shares-are-trading-higher-by-over-30-here-are-20-stocks-moving-premarket), [Seeking Alpha — biggest movers Wednesday](https://seekingalpha.com/news/4678525-biggest-stock-movers-wednesday-gtlb-crdo-mrvl-and-more), [GuruFocus — GitLab premarket](https://www.gurufocus.com/news/9234747/gitlab-gtlb-stock-jumps-266-premarket-raised-fy2027-outlook), [Investing.com — GitLab target raised](https://www.investing.com/news/analyst-ratings/gitlab-stock-price-target-raised-to-65-by-piper-sandler-on-strong-bookings-93CH-5061428), [Capital Brief — Marvell, Okta slide](https://www.capitalbrief.com/briefing/marvell-okta-slide-despite-upbeat-earnings-updates-bd478940-0a99-4646-83e1-2916800d20ee/), [MarketScreener — Okta, Marvell, MongoDB](https://www.marketscreener.com/news/stocks-to-watch-okta-marvell-mongodb-ce7851dcd988fe24), [KuCoin — core PCE 3.3%](https://www.kucoin.com/blog/core-pce-at-3-3-is-the-december-fed-rate-hike-already-priced-in), [Admiral Markets — Fed Dec 8–9 preview](https://admiralmarkets.com/analytics/traders-blog/fed-rate-decision-december-2026-preview), [Motley Fool — Dec 9 could be a huge day](https://www.fool.com/investing/2026/12/01/dec-9-could-be-a-huge-day-for-the-stock-market/), [Reuters poll via WABX — Fed to raise rates](https://wabx.net/2026/12/02/fed-to-raise-interest-rates-this-month-and-again-early-next-year-reuters-poll/), [Cleveland Fed — inflation nowcasting](https://www.clevelandfed.org/indicators-and-data/inflation-nowcasting), [Investing.com — week ahead data](https://investing.com/news/stock-market-news/key-economic-data-to-watch-the-week-of-nov-30dec-4-2026-93CH-5056669), [Rio Times — Dec 2 intelligence brief](https://www.riotimesonline.com/usa-canada-intelligence-brief-wednesday-december-2-2026), [CNBC — oil rises on Hormuz attacks](https://www.cnbc.com/2026/12/02/oil-price-shipping-hormuz-wti-brent.html), [CNBC — oil rises 4% on Mideast disruptions](https://www.cnbc.com/2026/12/01/oil-mideast-disruptions-supply-wti-brent-hormuz.html), [CBS News — Iran war live updates](https://www.cbsnews.com/live-updates/iran-war-trump-no-need-peace-deal-strait-of-hormuz-attacks-continue/), [EnergyNow — oil rebounds after November losses](https://energynow.com/2026/12/oil-prices-rebound-on-middle-east-shipping-threats-after-wti-and-brent-suffer-steep-november-losses/), [FXStreet — oil turns blind eye to geopolitics](https://fxstreet.com/analysis/oil-turns-a-blind-eye-to-geopolitics-202612011153), [TD Securities — Venezuela oil expectations](https://www.tdsecurities.com/ca/en/venezuela-intervention-oil-expectations), [TechCrunch — Huang defends China chip strategy](https://techcrunch.com/2026/12/01/huang-defends-china-chip-strategy-denies-national-security-violations/), [CNBC — Huang on chip diversion](https://www.cnbc.com/2026/12/02/jensen-huang-nvidia-chips-china-testimony.html), [NPR — lawmakers describe "willful blindness"](https://www.npr.org/2026/12/01/nx-s1-6059384/congress-nvidia-jensen-huang-hearings), [EE Times — SEMI equipment forecast](https://www.eetimes.com/ai-drives-capex-chip-equipment-to-record-156b-in-2027/), [VLSI — Bernstein WFE 2028 forecast](https://www.vlsi.kr/en/bernstein-wfe-2028-en/), [BigGo — JPMorgan WFE +38% in 2027](https://finance.biggo.com/news/65658813-4ae6-421a-b148-3f35de948d35), [ChartMill — semi equipment valuation reset](https://www.chartmill.com/news/AMAT/Chartmill-59280-Semiconductor-Equipment-Stocks-Face-a-Valuation-Reset-Despite-Still-Strong-Growth-and-Returns), [Axcelis Q3 2026 8-K (SEC)](https://www.sec.gov/Archives/edgar/data/0001113232/000110465926123080/tm2629011d1_ex99-1.htm), [Axcelis Q3 2026 10-Q (SEC)](https://www.sec.gov/Archives/edgar/data/0001113232/000110465926123333/acls-20260930x10q.htm), [The Cerbat Gem — ACLS Dec 2 price/cap](https://thecerbatgem.com/2026/12/02/axcelis-technologies-inc-acls-stock-virtu-financial-llc-reduces-stake.html), [StockTitan — ACLS](https://www.stocktitan.net/overview/ACLS/), [Onto Innovation Q3 2026 8-K (SEC)](https://www.sec.gov/Archives/edgar/data/0000704532/000119312526453582/onto-ex99_1.htm), [Onto Q3 2026 earnings call transcript](https://www.fool.com/earnings/call-transcripts/2026/11/10/onto-innovation-onto-q3-2026-earnings-call-transcript/), [GuruFocus — Onto Q3 highlights](https://www.gurufocus.com/news/9187112/onto-innovation-inc-onto-q3-2026-earnings-call-highlights-record-revenue-surging-backlog-and-a-bullish-2027-outlook), [VLSI — Onto Q3 flash](https://www.vlsi.kr/en/onto-q3-2026-flash-en/), [Zacks — ONTO up 126%](https://www.zacks.com/stock/news/2999914/onto-stock-up-126-in-a-year-is-more-upside-on-the-horizon), [Simply Wall St — ONTO forecast](https://simplywall.st/stocks/us/semiconductors/nyse-onto/onto-innovation/future), [Entegris Q2 2026 8-K (SEC)](https://www.sec.gov/Archives/edgar/data/0001101302/000110130226000146/entgq22026ex991.htm), [The Cerbat Gem — Entegris vs Camtek review](https://www.thecerbatgem.com/2026/11/08/critical-review-entegris-nasdaqentg-camtek-nasdaqcamt.html), [Silicon Motion Q2 2026 6-K (SEC)](https://www.sec.gov/Archives/edgar/data/0001329394/000119312526188049/d285401dex991.htm), [Yahoo/Zacks — SIMO vs LSCC](https://finance.yahoo.com/markets/stocks/articles/simo-vs-lscc-semiconductor-stock-145200336.html), [Motley Fool — Silicon Motion 2026 outlook](https://www.fool.com/coverage/moneyball/2026/09/28/silicon-motions-2026-outlook-enterprise-storage-pivot-powers-margin-expansion-to-50/), [Power Integrations Q3 2026 release (SEC)](https://www.sec.gov/Archives/edgar/data/833640/000083364026000152/powi-20261104xexx991.htm), [StockStory — POWI Q3 deep dive](https://stockstory.org/us/stocks/nasdaq/powi/news/earnings-call/powi-q3-2026-deep-dive-gan-growth-and-inventory-build-shape-outlook), [ChartMill — POWI Q3 mixed results](https://www.chartmill.com/news/POWI/Chartmill-57860-Power-Integrations-NASDAQPOWI-Posts-Mixed-Q3-2026-Results-as-EPS-Beats-but-Revenue-and-Q4-Guidance-Lag-Consensus), [Daily Political — POWI vs ASX](https://www.dailypolitical.com/2026/10/14/head-to-head-analysis-power-integrations-nasdaqpowi-versus-ase-technology-nyseasx.html), [Yahoo/Zacks — FORM vs COHU](https://finance.yahoo.com/markets/stocks/articles/form-vs-cohu-semiconductor-testing-174200542.html), [Simply Wall St — Cohu valuation check](https://simplywall.st/stocks/us/semiconductors/nasdaq-cohu/cohu/news/cohu-cohu-valuation-check-after-upgraded-2026-outlook-and-st), [Morningstar — Camtek quote](https://www.morningstar.com/stocks/xnas/camt/quote), [Investing.com — ASE Q3 2026 slides](https://www.investing.com/news/company-news/ase-q3-2026-slides-record-revenue-margins-surge-on-advanced-packaging-93CH-4982424), [GuruFocus — Tower Semiconductor valuation](https://www.gurufocus.com/news/9233651/tower-semiconductor-tsems-true-value-is-it-overpriced-an-indepth-exploration), [Wikipedia — Qorvo/Skyworks combination](https://en.wikipedia.org/wiki/Qorvo), [Daily Trade Alert — upgrades/downgrades Dec 2](https://dailytradealert.com/2026/12/02/analyst-upgrades-and-downgrades-for-wednesday-12-2/), [Benzinga — Tuesday downgrades](https://benzinga.com/analyst-stock-ratings/downgrades/26/12/63739214/this-stryker-analyst-turns-bearish-here-are-top-5-downgrades-for-tuesday), [MatterFact — AI capex tracker](https://www.matterfact.com/newsletter/2026-09-07-ai-trade-rests-on-two-money-losers), [Goldman Sachs Research — AI: In a Bubble (PDF)](https://www.goldmansachs.com/pdfs/insights/goldman-sachs-research/ai-in-a-bubble/report.pdf)*

*This report is for informational purposes only and does not constitute financial advice.*
