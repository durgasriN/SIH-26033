# Smart India Hackathon Workshop
# Date:26.11.2026
## Reference Number:26019019
## Name:N.Durgasri

## Problem Title
SIH 26033: Multiple intermediaries reduce farmers earnings and increase consumer prices.

## Problem Creater's Organization
Ministry of Consumer Affairs, Food & Public Distribution

## Theme
Agriculture, FoodTech & Rural Development

## Problem Description
Expected Solution: Create a digital marketplace that:

• Connects farmers/FPOs directly with consumers and bulk buyers.
• Provides logistics support.
• Uses AI for demand forecasting and route optimization.

Benefits:

• Better prices for farmers.
• Lower prices for consumers.
• Reduced supply chain inefficiencies.

## Proposed Solution
We propose AgriDirect AI, an end-to-end B2C and B2B digital agricultural marketplace that eliminates multi-tiered middlemen by directly linking Farmers and Farmer Producer Organizations (FPOs) with retail consumers and institutional bulk buyers (e.g., supermarkets, restaurants, food processors).

Direct Farm-to-Fork Marketplace: A multilingual mobile and web platform allowing farmers/FPOs to list harvest availability, set transparent base prices, and receive instant digital payments upon delivery confirmation.

Integrated First- & Last-Mile Logistics: An on-demand logistics aggregation layer that pools produce from nearby farms at local micro-collection hubs and dispatches shared transport vehicles to urban fulfillment centers or bulk buyers.

## Technical Approach

Farmer & Logistics Partner App: React Native / Flutter (cross-platform Android/iOS with offline caching and local language voice-to-text via Bhashini API).

Consumer & Bulk Buyer Web Portal: Next.js (React) with Tailwind CSS for responsive B2C shopping and B2B bulk procurement dashboards.

Backend & Microservices:

Core API & Marketplace Engine: Node.js (Express/NestJS) and Python (FastAPI) for serving AI microservices.

Database & Caching: PostgreSQL with PostGIS (geospatial queries for farm-to-hub mapping), Redis (real-time inventory locking and session caching).

AI & Machine Learning Stack:

Demand Forecasting: Python, Prophet / XGBoost / LSTM trained on historical mandi arrivals, seasonal weather forecasts, and regional consumption data.

Dynamic Route Optimization: Google OR-Tools (Capacitated Vehicle Routing Problem with Time Windows — CVRPTW) combined with Google Maps Distance Matrix / OSRM APIs.
<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/c5aacd5e-bccb-4870-b8c1-0f753d9230eb" />


## Feasibility and Viability

Analysis of the Feasibility of the Idea
* Technical Feasibility:** Built on proven, scalable open-source frameworks (Node.js, PostgreSQL/PostGIS, Prophet/XGBoost, and Google OR-Tools) integrated with India's Digital Public Infrastructure, including **UPI** for instant escrow payouts and **Bhashini** for regional language voice support.
* **Operational Feasibility:** By partnering directly with existing **Farmer Producer Organizations (FPOs)** and village-level micro-collection hubs, the platform avoids heavy capital expenditure on building physical warehouses from scratch.
  
 2. Potential Challenges and Risks
* **Digital Literacy & Rural Connectivity Gaps:** Smallholder farmers may face difficulties navigating complex app interfaces or experience intermittent mobile internet in remote regions.
* **Cold-Chain & Perishability Losses:** High-value perishable crops (tomatoes, leafy greens, fruits) risk quality degradation during multi-stop "milk-run" pickups if transit delays occur.
* **Trust & Payment Disputes:** Buyers may contest produce quality upon delivery, while farmers fear delayed settlements compared to immediate cash payouts from local *mandi* middlemen.
* **Cold-Start Liquidity Problem:** Balancing simultaneous supply (farmers) and demand (bulk buyers/consumers) when launching in a new district.

### 3. Strategies for Overcoming These Challenges
* **Voice-First UI & Offline-First Sync:** Integrate regional speech-to-text, icon-driven workflows, and SMS/WhatsApp order confirmations so farmers can list harvests with minimal typing or bandwidth.
* **Perishability-Weighted Routing & FPO Hubs:** Configure the OR-Tools routing engine with strict shelf-life time windows and route highly perishable produce through FPO-managed solar cold-storage collection points.

## Impact and Benefits
Potential Impact on the Target Audience
Farmers & Farmer Producer Organizations (FPOs):** Direct market access eliminates multi-tiered middlemen, increasing net farmer realizations by **20%–35%**, providing predictable demand visibility via AI forecasting, and ensuring instant UPI payouts upon delivery.
  

### 2. Benefits of the Solution
*Economic Benefits:**
Boosts rural household income and strengthens FPO financial sustainability with a **0% farmer listing fee**.
   Stabilizes market prices by matching harvest supply with real-time regional demand, preventing distress sales during peak harvest seasons.
Social Benefits:**
  * Empowers smallholder and marginal farmers through voice-first regional language interfaces (via Bhashini) and transparent digital transactions, reducing vulnerability to exploitative credit-and-commission cycles.
  * Improves urban food affordability and nutrition security by lowering retail prices for fresh produce.
* **Environmental Benefits:**

  ## Research and References

Research and References

1. Smart India Hackathon – Original Problem Statement
   https://sih2026.vuce.in/ps/SIH26033

2. e-NAM – National Agriculture Market
   https://www.enam.gov.in/web/

3. e-NAM – Farmer Registration Guidelines
   https://enam.gov.in/resources/registration-guideline

4. Government of India – Formation and Promotion of FPOs
   https://www.pib.gov.in/PressReleasePage.aspx?PRID=2154174&lang=1&reg=3

5. Government of India – Integration of FPOs with National Agricultural Value Chains
   https://www.pib.gov.in/PressReleasePage.aspx?PRID=2199567&lang=1&reg=1

6. Government of India – Digital Agriculture and Farmers' Income
   https://www.pib.gov.in/PressReleasePage.aspx?PRID=2222801&lang=2&reg=48

7. World Bank – Agricultural Market Access and Digital Development
   https://www.worldbank.org/ext/en/agriconnect/faq

Research Focus

- Digital Agricultural Marketplace
- Direct Farmer-to-Consumer Connection
- Farmer Producer Organizations (FPOs)
- AI-Based Demand Forecasting
- Smart Logistics and Route Optimization
- Agricultural Supply Chain Management
- Transparent Agricultural Pricing
