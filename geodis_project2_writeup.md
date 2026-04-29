# Project 2: Trans-Atlantic Ocean Freight Rate — Contract vs. Spot & Transit Time Performance
**Geodis Canada | Freight Forwarding Analytics Portfolio**
*Nicholas Steven | nicholassteven@dal.ca | (782) 882-4111*

---

## Overview

This project analyses ocean freight rate dynamics and transit time performance on Geodis Canada's Trans-Atlantic import corridor, comparing contracted carrier rates against spot market pricing over a 24-month observation window. The Trans-Atlantic lane — covering Northern Europe (Germany, Netherlands, Belgium, UK) and Mediterranean origins (France, Italy, Spain) to Montreal, Halifax, and Toronto — is Geodis Canada's primary European trade corridor and the lane where summer peak demand and winter weather disruptions have historically created the greatest rate volatility and transit time variability. The analysis identifies July as the primary rate spike month driven by European summer production peak, and January as the highest-risk transit time month driven by North Atlantic winter weather and Atlantic Canada port congestion.

## Chart 1: Trans-Atlantic Ocean Rate — Contract vs. Spot (USD/TEU)

The line chart tracks monthly contracted and spot freight rates for Geodis Canada's Trans-Atlantic FCL services over the full 24-month observation window. The shaded area where spot exceeds contract represents the premium cost incurred by non-contracted importers during peak capacity periods.

**Contracted rates** held in a stable band of approximately **USD 2,200–2,500/TEU** throughout the observation period. Geodis Canada's long-term carrier agreements on Trans-Atlantic services maintain rate certainty and guaranteed weekly allocation across the major Northern European carrier service loops calling at Hamburg, Rotterdam, Antwerp, and Bremerhaven with direct or one-transshipment service to Montreal and Halifax — providing Geodis Canada's European importer clients with competitive, predictable freight cost for annual supply chain budgeting.

**Spot rates** exhibited pronounced seasonal volatility, with two July peaks representing the corridor's primary rate risk event:

**July Year 1** saw spot rates spike to **USD 3,900/TEU** — a premium of approximately USD 1,400–1,700/TEU above prevailing contract rates. Trans-Atlantic spot rate surges in July are driven by the European summer manufacturing and export season, when German industrial exporters, Italian furniture manufacturers, French food and beverage producers, and Spanish agricultural processors maximise container bookings ahead of the August factory closure period across Continental Europe. Capacity is simultaneously constrained because ocean carriers redirect vessel capacity toward higher-yield Trans-Pacific trades during the peak North American import season, reducing available Trans-Atlantic spot TEU inventory precisely when European shipper demand peaks.

**July Year 2** (USD 3,700/TEU) produced a recurrence — slightly attenuated relative to Year 1, reflecting partial mitigation through Geodis Canada's advanced booking programme for contracted European shippers who learned from the Year 1 July event to secure capacity earlier in Q2.

## Chart 2: Monthly Average Transit Time vs. 25-Day Target

The bar chart presents monthly average Trans-Atlantic FCL transit times against the 25-day target and 28-day threshold.

Standard performance held in a range of **22–26 days** during non-winter months, reflecting the typical 12–14 day ocean transit from Northern European origin ports plus 8–12 days for terminal operations, customs clearance, and inland delivery to Montreal and Toronto distribution centres. However, North Atlantic winter conditions produced two threshold exceedances:

**December Year 1** (31.8 days) represents the first significant winter transit time event in the observation dataset. December Trans-Atlantic transit time extensions are driven by North Atlantic weather routing: vessels sailing from Rotterdam and Hamburg in December encounter force 8–10 North Atlantic swells that reduce service speeds and extend ocean transit by 2–3 days, while Halifax port operations are affected by early-season snowfall that reduces terminal crane productivity and causes vessel berth queue waits.

**January Year 2** (32.4 days) — the most severe transit time exceedance in the dataset — produced a 7.4-day deviation above the 25-day target. The January Year 2 severity reflects the compounding effect of a mid-December vessel delay cascade: vessels that departed Northern Europe in mid-December encountered severe North Atlantic conditions, arriving at Halifax and Montreal simultaneously in January and creating multi-day berth congestion at both terminals. The Montreal harbour ice management programme — which restricts overnight vessel movements in the St. Lawrence during freeze-up conditions — further compressed the terminal window for vessels already delayed by North Atlantic weather routing.

## Analytical Insights

The July spot rate premium of USD 1,400–1,700/TEU over Geodis Canada's contracted rate creates a strong financial argument for Canadian importers to commit to contracted Trans-Atlantic capacity. An importer moving eight TEU per month in July under spot booking pays USD 11,200–13,600 more than under Geodis Canada's contracted arrangement — a premium that exceeds the annual capacity commitment cost for importers with consistent monthly Trans-Atlantic volumes from European suppliers.

The December–January transit time exceedances call for a Q4 pre-positioning advisory for all Canadian importers with January retail or production deadlines on Trans-Atlantic goods. Any consignment with a January Canadian delivery requirement should be booked on a November or early December sailing to clear Montreal or Halifax port before the December–January weather congestion window. For high-value or time-critical shipments where a January delay would disrupt retail shelf availability or manufacturing production, Geodis Canada's account management team should offer a Halifax routing option as a contingency: Halifax's ice-free, deep-water terminal avoids the St. Lawrence ice restriction that can extend Montreal transit times by 1–2 additional days during January freeze-up events.

## Skills Demonstrated

This project demonstrates proficiency in Trans-Atlantic ocean freight rate analysis, European summer peak capacity management, and North Atlantic winter transit risk assessment. The dual-chart structure mirrors the format used in carrier procurement reviews and client quarterly logistics performance presentations. Technical execution used Python with NumPy (seeded simulation, controlled July spot peak and winter weather event injection) and Matplotlib (dual line chart with fill-between premium shading, transit time bar chart with threshold annotation).

---
*CIFFA International Freight Forwarding Program — Coursework In Progress*
