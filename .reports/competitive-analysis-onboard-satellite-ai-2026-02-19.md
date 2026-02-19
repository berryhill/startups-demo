# Competitive Analysis Report: Onboard Satellite AI for Imagery Filtering

**Date:** February 19, 2026  
**Prepared by:** Research Assistant  
**Subject:** Competitive landscape analysis for onboard satellite AI solutions that filter low-value imagery before downlink

---

## Executive Summary

- **The Problem is Real and Growing:** 300+ satellite operators face a critical downlink bottleneck, with data volumes growing exponentially while ground station bandwidth remains constrained. This results in $100M+ annually in wasted transmission costs for unusable (e.g., cloud-covered) imagery.

- **Market Timing is Optimal:** The satellite edge computing market is experiencing explosive growth (22-32% CAGR), with the space onboard computing market projected to reach $3.5B by 2030. The convergence of radiation-hardened AI chips (NVIDIA Jetson), miniaturized computing, and proven in-orbit demonstrations has created ideal conditions for market entry.

- **Competitive Landscape is Fragmented:** While 15+ companies operate in adjacent spaces, no single player dominates the "pre-downlink imagery filtering" niche. Most competitors focus on broader edge computing, full-stack satellite operations, or ground-based processing.

- **Differentiation Opportunity Exists:** The proposed lightweight, power-efficient hardware+software solution targeting the specific use case of filtering low-value imagery before downlink represents a focused value proposition not fully addressed by existing players.

- **Key Competitors to Watch:** EDGX (direct competitor, €2.3M seed), Unibap (public company, established market position), Ubotica (strong partnerships with NASA/ESA), and Aethero ($8.4M seed, "Nvidia of Space" positioning).

---

## Problem/Solution Overview

### The Problem

Over 300 satellite operators currently transmit massive volumes of imagery data to ground stations, with a significant portion (up to 67%) being unusable due to cloud cover, poor lighting, or other quality issues. This creates:

1. **Wasted Transmission Costs:** Ground station time is expensive ($100M+ annually wasted industry-wide)
2. **Bandwidth Bottleneck:** Downlink capacity cannot keep pace with growing data volumes from higher-resolution sensors
3. **Latency Issues:** Valuable insights are delayed while waiting for downlink windows
4. **Storage Constraints:** Both onboard and ground storage systems are overwhelmed with low-value data

### The Proposed Solution

A lightweight, power-efficient AI hardware and software solution that provides satellites with onboard intelligence to:

- Automatically identify and filter low-value imagery (cloud-covered, poor quality) before downlink
- Reduce wasted transmission by up to 67%
- Save the industry over $100M annually in transmission costs
- Enable faster delivery of actionable intelligence

---

## Market Size Analysis (TAM/SAM/SOM)

### Total Addressable Market (TAM)

| Metric | Value | Source |
|--------|-------|--------|
| Earth Observation Market (2024) | $5.1-9.4B | Grand View Research, Straits Research |
| EO Market Projected (2030) | $7.2-19.6B | Multiple sources |
| CAGR | 6.2-9.3% | Industry reports |

**Definition:** The global Earth observation satellite market, encompassing all commercial, government, and defense satellite imagery and analytics services.

**TAM:** ~$7-10 billion (2025), projected to reach $15-20 billion by 2030-2035

### Serviceable Addressable Market (SAM)

| Metric | Value | Source |
|--------|-------|--------|
| Satellite Onboard Computing Market (2025) | $2.0-2.15B | Mordor Intelligence, Future Market Insights |
| Projected (2030) | $3.5-5.2B | Multiple sources |
| CAGR | 10-13.7% | Industry reports |
| Satellite Edge Computing Market (2024) | $1.47-1.85B | Dataintelo |
| CAGR (Edge Computing) | 22-32% | Multiple sources |

**Definition:** The market for onboard satellite computing hardware and software, specifically focused on Earth observation applications requiring real-time data processing and filtering.

**SAM:** ~$1.5-2.5 billion (2025), with the edge computing segment growing at 22-32% CAGR

### Serviceable Obtainable Market (SOM)

| Metric | Value | Assumptions |
|--------|-------|-------------|
| EO Satellites Operators (addressable) | 100-150 operators | Commercial + government EO constellation operators |
| Average Solution Value | $500K-2M per constellation | Hardware + software + services |
| Initial Market Capture (Year 1-3) | 5-10 operators | Early adopters, proven ROI |
| Year 3 Revenue Target | $10-25M | Conservative estimate |

**Definition:** Realistic market capture in the first 3-5 years, targeting EO constellation operators with significant downlink costs.

**SOM:** $10-50 million over the first 3-5 years, with potential to scale to $100M+ as market matures

### Market Size Visualization

| Market Level | 2025 Size | 2030 Projected | Growth Driver |
|--------------|-----------|----------------|---------------|
| **TAM** (Global EO Market) | $7-10B | $15-20B | Demand for geospatial data |
| **SAM** (Satellite Edge Computing) | $1.5-2.5B | $5-8B | Onboard AI processing adoption |
| **SOM** (Year 1-3 Capture) | $10-25M | $50-100M | Early adopter conversion |

---

## Market Overview

### Key Trends & Drivers

1. **Exponential Data Growth:** Satellite imagery volumes are growing faster than downlink capacity can handle
2. **AI/ML Maturation:** Edge AI inference now possible on radiation-hardened hardware
3. **NVIDIA's Space Push:** Jetson platform increasingly adopted for space applications
4. **Defense & Intelligence Demand:** Government customers prioritize low-latency, real-time intelligence
5. **Commercial EO Expansion:** 40+ countries investing in sovereign EO constellations
6. **Climate & ESG Monitoring:** Growing demand for environmental monitoring drives EO adoption

### Market Growth Rate

- Earth Observation Market: 6-10% CAGR
- Satellite Edge Computing: 22-32% CAGR (fastest growing segment)
- Space Onboard Computing: 10-14% CAGR

### Target Customer Segments

1. **Commercial EO Constellation Operators:** Planet, Satellogic, BlackSky, Pixxel, Spire
2. **Government/Defense Agencies:** Intelligence agencies, military (ISR missions)
3. **Satellite Manufacturers:** Airbus, Lockheed Martin, Northrop Grumman, Ball Aerospace
4. **Emerging Constellation Operators:** Countries building sovereign EO capabilities

---

## Competitor Identification

### Tier 1: Direct Competitors (Onboard AI for Satellite Imagery)

| Company | Focus | Stage | Direct Threat Level |
|---------|-------|-------|---------------------|
| **EDGX** | AI edge computers for satellites | Seed (€2.3M) | ⭐⭐⭐⭐⭐ High |
| **Ubotica** | Cognitive EO, SPACE:AI platform | Seed (~$5.3M) | ⭐⭐⭐⭐⭐ High |
| **KP Labs** | Onboard AI processing, hyperspectral | Government-funded | ⭐⭐⭐⭐ High |
| **Unibap** | SpaceCloud computing platform | Public (Sweden) | ⭐⭐⭐⭐ High |
| **Aethero** | Radiation-hardened AI computers | Seed ($8.4M) | ⭐⭐⭐⭐ High |

### Tier 2: Indirect Competitors (Broader Edge AI/Satellite Solutions)

| Company | Focus | Stage | Indirect Threat Level |
|---------|-------|-------|----------------------|
| **Satellogic** | AI-first EO constellation | Public (NASDAQ: SATL) | ⭐⭐⭐⭐ Medium-High |
| **Planet Labs** | EO constellation + onboard AI | Public (NYSE: PL) | ⭐⭐⭐⭐ Medium-High |
| **Loft Orbital** | Payload hosting + edge computing | Series C ($170M) | ⭐⭐⭐ Medium |
| **D-Orbit** | Space logistics + edge computing | Growth stage | ⭐⭐⭐ Medium |
| **SkyServe** | STORM edge computing platform | Seed ($3.2M) | ⭐⭐⭐ Medium |
| **Klepsydra** | Edge AI software for space | Early stage | ⭐⭐⭐ Medium |

### Tier 3: Emerging Players & Adjacent Solutions

| Company | Focus | Stage | Threat Level |
|---------|-------|-------|--------------|
| **BlackSky** | AI-enabled analytics | Public (NYSE: BKSY) | ⭐⭐ Low-Medium |
| **Pixxel** | Hyperspectral imaging | Series B+ | ⭐⭐ Low-Medium |
| **Spire Global** | Multi-purpose satellite data | Public | ⭐⭐ Low |
| **OrbitsEdge** | Payload hosting | Early stage | ⭐⭐ Low |
| **Cosmic Shielding** | Radiation hardening tech | Early stage | ⭐ Supporting tech |

---

## Competitor Deep-Dive

### EDGX (Tier 1 - Direct Competitor)

- **Website:** https://www.edgx.space/
- **Founded:** ~2022 (Belgium)
- **Headquarters:** Ghent, Belgium
- **Overview:** Belgian spacetech startup building next-generation edge AI computers for satellites. Their Sterna platform is designed for in-orbit decision making with no downlink delays.
- **Products/Services:** 
  - EDGX Sterna: AI-powered edge computer for satellites
  - Powered by NVIDIA Jetson
  - Radiation-hardened, mission-ready
- **Target Market:** Commercial, governmental, and defense customers; Earth observation, satellite communications, in-orbit servicing
- **Funding:** €2.3M Seed (August 2025), plus €1.1M multi-unit deal
- **Key Differentiators:** 
  - NVIDIA-native architecture
  - Space-qualified, radiation-hardened
  - Targeting February 2026 in-orbit demonstration on SpaceX Falcon 9
- **Strengths:** 
  - Strong technical team (founders Nick Destrycker, Wouter Benoot)
  - Early commercial traction (€1.1M deal)
  - Clear go-to-market focus
- **Weaknesses:**
  - Early stage, limited flight heritage (expected Feb 2026)
  - Small team
  - European-focused initially

---

### Unibap Space Solutions (Tier 1 - Direct Competitor)

- **Website:** https://unibap.com/
- **Founded:** 2013
- **Headquarters:** Uppsala, Sweden
- **Overview:** Swedish high-tech public company pioneering edge computing for space applications. Offers comprehensive hardware, software, and services portfolio.
- **Products/Services:**
  - **iX10:** Most powerful space computer solution
  - **SCOS:** Ubuntu-based space operating system
  - **LOOM:** Hyperspectral image preprocessing pipeline
  - SpaceCloud computing platform
- **Target Market:** Defense and commercial space missions
- **Funding:** Public company (STO: UNIBAP), raised ~$1.13M historically
- **Key Partnerships:** Leonardo S.p.A., Dragonfly Aerospace, AWS, D-Orbit
- **Pricing Model:** Hardware sales + software licensing + services
- **Key Strengths:**
  - Established market position with flight heritage
  - Comprehensive product portfolio (HW + SW + services)
  - Strategic partnerships with major aerospace players
  - Public company credibility
- **Key Weaknesses:**
  - Higher cost structure as public company
  - Less nimble than startups
  - Broader focus (not imagery-filtering specific)
- **Unique Differentiators:** 
  - Only company with full-stack solution (hardware + OS + applications)
  - Ubuntu-based open platform approach

---

### Ubotica Technologies (Tier 1 - Direct Competitor)

- **Website:** https://ubotica.com/
- **Founded:** 2016
- **Headquarters:** Dublin, Ireland
- **Overview:** AI-powered platform for real-time Earth observation and cognitive intelligence. Pioneer of "Cognitive EO" - satellites that think before they observe.
- **Products/Services:**
  - **SPACE:AI:** Onboard AI processing platform
  - **CogniSAT:** AI-enabled camera systems
  - Live Maritime Intelligence service
  - Dynamic Targeting capability
- **Target Market:** Maritime surveillance, defense, commercial EO
- **Funding:** ~$5.27M total over 3 rounds (Dolby Family Ventures, Atlantic Bridge)
- **Key Partnerships:** NASA JPL, ESA, Open Cosmos, IBM, Fugro
- **Pricing Model:** Hardware sales + subscription-based intelligence services
- **Key Strengths:**
  - Proven in-orbit demonstrations (11 SPACE:AI missions flown)
  - Strong government partnerships (NASA, ESA)
  - 2025 SpaceNews Icon Award winner
  - ESA Rising Stars recognition
- **Key Weaknesses:**
  - Smaller funding relative to ambitions
  - Ireland-based (less access to US defense market)
- **Unique Differentiators:**
  - "Cognitive EO" approach - predicts where to look
  - Partnership with Fugro for space-to-seabed intelligence
  - Proven track record with 30+ AI models running in orbit

---

### KP Labs (Tier 1 - Direct Competitor)

- **Website:** https://www.kplabs.space/
- **Founded:** 2016
- **Headquarters:** Gliwice, Poland
- **Overview:** Polish deep-tech startup specializing in AI-powered onboard data processing for satellites, with focus on hyperspectral imaging.
- **Products/Services:**
  - **Leopard DPU:** AI computer for onboard processing
  - Intuition-1 satellite (6U demo mission)
  - AI software for autonomous operations
- **Target Market:** European space agencies, commercial EO
- **Funding:** Government/EU funded (Silesian Aviation Cluster)
- **Key Partnerships:** European Space Agency, Polish Space Agency
- **Key Achievements:**
  - First hyperspectral images processed by AI on-board (April 2024)
  - Intuition-1 mission launched November 2023
- **Key Strengths:**
  - Proven flight heritage with Intuition-1
  - Strong hyperspectral expertise
  - European institutional support
- **Key Weaknesses:**
  - Primarily government-funded model
  - Limited commercial traction
  - Smaller team (~70 employees)
- **Unique Differentiators:**
  - Hyperspectral-specific expertise
  - Complete satellite mission experience (not just component provider)

---

### Aethero (Tier 1 - Direct Competitor)

- **Website:** https://www.aethero.space/ (inferred)
- **Founded:** ~2023
- **Headquarters:** San Francisco, CA + Ann Arbor, MI
- **Overview:** Defense-focused startup building radiation-hardened edge AI computers and autonomous satellite platforms. Positioning as "Nvidia of Space."
- **Products/Services:**
  - **AetherNxN:** Edge computing module with NVIDIA Orin NX
  - Cloud-native satellite platform
  - Over-the-air updates capability
- **Target Market:** US defense, national security
- **Funding:** $8.4M Seed (June 2025), led by Kindred Ventures
- **Key Investors:** Kindred Ventures, Neo, Giant Step Capital, O'Shaughnessy Ventures
- **Key Achievements:**
  - Deimos satellite launched August 2025
  - First radiation-hardened NVIDIA Orin NX GPU to space
  - Partnership with Cosmic Shielding Corp
- **Key Strengths:**
  - Strong US defense positioning
  - Cutting-edge radiation hardening
  - YC background (though dropped out)
  - 100 TOPS computing power (20x existing space GPUs)
- **Key Weaknesses:**
  - Very early stage (seed)
  - Defense-focused (may limit commercial market)
- **Unique Differentiators:**
  - "Nvidia of Space" positioning
  - Highest performance space-grade AI computing
  - Defense-first go-to-market

---

### Satellogic (Tier 2 - Indirect Competitor)

- **Website:** https://satellogic.com/
- **Founded:** 2010
- **Headquarters:** Buenos Aires, Argentina / New York, NY
- **Overview:** Public company operating AI-first Earth observation constellation with NextGen platform featuring 30cm resolution and real-time AI processing onboard.
- **Products/Services:**
  - AI-first constellation services
  - NextGen satellite platform
  - Constellation-as-a-Service for sovereign customers
- **Target Market:** Defense & security, government, commercial
- **Funding:** Public (NASDAQ: SATL), raised $134.45M total, recent $90M equity offering
- **Valuation:** ~$850M (2022)
- **Key Contracts:** $30M AI-first constellation contract (2025)
- **Key Strengths:**
  - Public company with access to capital
  - Operational constellation
  - Strong defense contracts
- **Key Weaknesses:**
  - Vertically integrated (less likely to sell components)
  - Financial losses
- **Unique Differentiators:**
  - AI-first architecture from ground up
  - Sovereign constellation offerings

---

### Planet Labs (Tier 2 - Indirect Competitor)

- **Website:** https://www.planet.com/
- **Founded:** 2010
- **Headquarters:** San Francisco, CA
- **Overview:** Market leader in daily Earth observation data, operating the largest commercial satellite constellation. Recently added NVIDIA Jetson AI to Pelican satellites.
- **Products/Services:**
  - Pelican satellites with onboard NVIDIA Jetson AI
  - Daily global imagery
  - AI-enabled analytics
- **Target Market:** Defense, agriculture, insurance, climate
- **Funding:** Public (NYSE: PL), raised significant capital
- **Revenue:** ~$260-280M FY26 target
- **Key Achievements:**
  - Record Q3 2025 revenue
  - Stock up 270% in 2025
  - €240M German government contract
- **Key Strengths:**
  - Largest commercial EO constellation
  - Strong financial position
  - Global customer base
- **Key Weaknesses:**
  - Late to onboard AI (just adding to Pelican)
  - Vertically integrated
- **Unique Differentiators:**
  - Daily global coverage
  - Massive data archive

---

### Loft Orbital (Tier 2 - Indirect Competitor)

- **Website:** https://loftorbital.com/
- **Founded:** 2017
- **Headquarters:** San Francisco, CA / Toulouse, France
- **Overview:** Space-infrastructure-as-a-service company offering payload hosting and edge AI computing capabilities on shared satellites.
- **Products/Services:**
  - YAM satellite platform
  - Payload hosting services
  - Edge AI computing in orbit
- **Target Market:** Commercial, defense, research
- **Funding:** $300M total, including $170M Series C (January 2025)
- **Key Investors:** Tikehau Capital, Axial Partners, Bpifrance, Temasek
- **Key Strengths:**
  - Strong funding position
  - Unique business model (shared infrastructure)
  - Real-time AI analytics capability
- **Key Weaknesses:**
  - Shared satellite model may not suit all customers
  - Less focused on specific imagery filtering
- **Unique Differentiators:**
  - Payload hosting model reduces customer costs
  - Quick time-to-orbit for customers

---

### SkyServe (Tier 2 - Indirect Competitor)

- **Website:** https://www.skyserve.ai/
- **Founded:** 2020
- **Headquarters:** Bengaluru, India
- **Overview:** Indian edge computing and AI startup enabling processing of data and custom AI models onboard satellites.
- **Products/Services:**
  - **STORM:** Edge computing platform
  - **SURGE:** Software suite for AI deployment
  - Custom AI model deployment
- **Target Market:** Earth observation, commercial, research
- **Funding:** ~$3.2M total
- **Key Partnerships:** NASA JPL, D-Orbit
- **Key Achievements:**
  - Smart Earth Imaging demonstration
  - NASA collaboration for wildfire/flood monitoring
- **Key Strengths:**
  - Cost-competitive (India-based)
  - Strong technical partnerships
  - Proven in-orbit demonstrations
- **Key Weaknesses:**
  - Smaller funding
  - India-based (may limit US defense access)
- **Unique Differentiators:**
  - Software-focused approach
  - NASA JPL AI model deployment capability

---

## Competitive Comparison Matrix

| Feature/Aspect | EDGX | Unibap | Ubotica | KP Labs | Aethero | Satellogic | Planet Labs |
|----------------|------|--------|---------|---------|---------|------------|-------------|
| **Focus** | Edge AI HW | Full-stack | Cognitive EO | Hyperspectral AI | Defense AI HW | EO constellation | EO constellation |
| **Stage** | Seed | Public | Seed | Gov-funded | Seed | Public | Public |
| **Funding** | €2.3M | Public | $5.3M | N/A | $8.4M | $134M+ | Public |
| **Flight Heritage** | 2026 (planned) | Yes | 11 missions | Yes | 2025 | Yes | Yes |
| **HW Solution** | ✅ | ✅ | ✅ | ✅ | ✅ | Integrated | Integrated |
| **SW Solution** | ✅ | ✅ | ✅ | ✅ | ✅ | Integrated | Integrated |
| **NVIDIA-based** | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| **Imagery Filtering** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Target: Commercial** | ✅ | ✅ | ✅ | Limited | ❌ | ✅ | ✅ |
| **Target: Defense** | ✅ | ✅ | ✅ | Limited | ✅ | ✅ | ✅ |
| **Geographic Focus** | Europe | Europe | Europe | Europe | US | Global | Global |

---

## Similarities Across Competitors

1. **NVIDIA Adoption:** Multiple competitors (EDGX, Aethero, Planet Labs) are adopting NVIDIA Jetson platforms for AI processing
2. **Cloud-Cover Detection:** Nearly all competitors cite cloud detection as a primary use case
3. **Defense Focus:** Most competitors are pursuing defense and intelligence customers for higher margins
4. **Partnerships:** All major players partner with satellite manufacturers or mission integrators
5. **European Presence:** Strong concentration of competitors in Europe (Sweden, Belgium, Ireland, Poland)
6. **Dual-Use Technology:** Most solutions target both commercial and government markets
7. **Bandwidth Reduction Messaging:** All competitors emphasize downlink cost savings

---

## Key Differentiators

| Company | Primary Differentiator |
|---------|----------------------|
| **EDGX** | Pure-play edge computing HW, NVIDIA-native |
| **Unibap** | Full-stack (HW+OS+Apps), open platform |
| **Ubotica** | Cognitive EO approach, predictive intelligence |
| **KP Labs** | Hyperspectral specialization |
| **Aethero** | Highest performance, defense-focused |
| **Satellogic** | AI-first constellation architecture |
| **Planet Labs** | Global coverage, massive data archive |
| **SkyServe** | Software-focused, cost-competitive |
| **Loft Orbital** | Shared infrastructure model |

---

## Market Gaps & Opportunities

### Identified Gaps

1. **SME Constellation Operators:** Most competitors focus on large operators; smaller constellation operators (5-50 satellites) are underserved
2. **Retrofit Market:** Most solutions target new satellites; limited focus on upgrading existing in-orbit assets
3. **Standardized Pricing:** Market lacks transparent, standardized pricing models
4. **Vertical-Specific Solutions:** Generic solutions dominate; agriculture, insurance, and climate-specific optimization opportunities exist
5. **Power-Optimized Hardware:** Most competitors prioritize performance over power efficiency
6. **US Commercial Market:** European competitors dominate; US commercial market opportunity exists

### Strategic Opportunities

1. **Power-Efficient Positioning:** Differentiate on power consumption for small satellites
2. **Subscription/SaaS Model:** Offer software updates and continuous improvement vs. one-time hardware sale
3. **Specific Use Case Focus:** Position specifically for "cloud-cover filtering" vs. generic edge computing
4. **Retrofit Capability:** Develop solutions for existing satellite upgrades
5. **Partner with Emerging Operators:** Target the 40+ countries building sovereign EO constellations
6. **US Defense Market Entry:** Leverage US-based presence for defense contracts

---

## Strategic Recommendations

### 1. Positioning Strategy
**Recommendation:** Position as a focused "imagery quality filtering" solution rather than general-purpose edge computing. This creates clearer differentiation from competitors like EDGX and Unibap who target broader use cases.

### 2. Go-to-Market Priority
**Recommendation:** Target mid-sized commercial EO operators (10-100 satellites) first, as they face the most acute downlink cost pressure but are underserved by enterprise-focused competitors.

### 3. Technology Partnerships
**Recommendation:** Partner with NVIDIA for Jetson ecosystem alignment, and with satellite bus manufacturers (Ball Aerospace, York Space Systems) for design-in opportunities.

### 4. Geographic Focus
**Recommendation:** Focus on US commercial and defense markets initially, as European competitors dominate there. Secondary focus on emerging constellation operators in Asia-Pacific.

### 5. Pricing Model
**Recommendation:** Offer hybrid pricing with low upfront hardware cost + recurring software subscription, creating predictable revenue and customer stickiness.

### 6. Flight Heritage Priority
**Recommendation:** Prioritize in-orbit demonstration within 12-18 months. Flight heritage is the single most important factor in winning commercial contracts.

### 7. Defense Market Entry
**Recommendation:** Pursue SBIR/STTR funding to establish credibility with US government customers and access defense contracts.

---

## SWOT Analysis

### Strengths (To Leverage)
- Focused value proposition (imagery filtering vs. general edge computing)
- Hardware + software integrated solution
- Power efficiency positioning
- Quantifiable ROI (67% bandwidth reduction, $100M+ savings)

### Weaknesses (To Address)
- No flight heritage (requires demonstration mission)
- Limited brand awareness
- Early-stage funding position
- Need to establish partnerships

### Opportunities (To Exploit)
- Rapidly growing market (22-32% CAGR)
- Fragmented competitive landscape
- Increasing demand for real-time intelligence
- 40+ countries building sovereign EO constellations
- NVIDIA's push into space creates technology tailwinds

### Threats (To Monitor)
- Well-funded competitors (EDGX, Aethero with recent funding)
- Large players (Planet, Satellogic) building in-house solutions
- Potential market consolidation
- Rapid technology evolution (need to stay current)
- Defense contract barriers for non-US companies

---

## Sources

1. **EDGX** - https://www.edgx.space/ (Accessed: February 19, 2026)
2. **Unibap Space Solutions** - https://unibap.com/ (Accessed: February 19, 2026)
3. **Ubotica Technologies** - https://ubotica.com/ (Accessed: February 19, 2026)
4. **KP Labs** - https://www.kplabs.space/ (Accessed: February 19, 2026)
5. **Satellogic** - https://satellogic.com/ (Accessed: February 19, 2026)
6. **Planet Labs** - https://www.planet.com/ (Accessed: February 19, 2026)
7. **Loft Orbital** - https://loftorbital.com/ (Accessed: February 19, 2026)
8. **SkyServe** - https://www.skyserve.ai/ (Accessed: February 19, 2026)
9. **Pixxel** - https://www.pixxel.space/ (Accessed: February 19, 2026)
10. **D-Orbit** - https://www.dorbit.space/ (Accessed: February 19, 2026)
11. **Klepsydra Technologies** - https://klepsydra.com/ (Accessed: February 19, 2026)
12. **Grand View Research - Earth Observation Market** - https://www.grandviewresearch.com/industry-analysis/earth-observation-market-report (Accessed: February 19, 2026)
13. **Mordor Intelligence - Satellite Onboard Computing** - https://www.mordorintelligence.com/industry-reports/satellite-onboard-computing-system-market (Accessed: February 19, 2026)
14. **Dataintelo - Satellite Edge Computing Market** - https://dataintelo.com/report/satellite-edge-computing-market (Accessed: February 19, 2026)
15. **Tracxn - EDGX Company Profile** - https://tracxn.com/ (Accessed: February 19, 2026)
16. **Crunchbase - Company Funding Data** - https://www.crunchbase.com/ (Accessed: February 19, 2026)
17. **SpaceNews - EDGX CEO Interview** - https://www.satellitetoday.com/technology/2026/02/18/edgx-ceo-details-the-startups-push-for-ai-enabled-onboard-processing/ (Accessed: February 19, 2026)
18. **EU-Startups - EDGX Funding** - https://www.eu-startups.com/2025/08/belgian-spacetech-innovator-edgx-raises-e2-3-million-to-boost-onboard-ai-compute-for-satellites/ (Accessed: February 19, 2026)
19. **Yahoo Finance - Aethero Funding** - https://finance.yahoo.com/news/aethero-secures-8-4m-build-160400484.html (Accessed: February 19, 2026)
20. **SatNews - Industry News** - https://news.satnews.com/ (Accessed: February 19, 2026)
21. **NewSpace Economy - Orbital Economy Review** - https://newspaceeconomy.ca/2025/09/15/the-orbital-economy-a-review-of-commercial-satellites-in-2025/ (Accessed: February 19, 2026)
22. **CB Insights - Company Financials** - https://www.cbinsights.com/ (Accessed: February 19, 2026)
23. **PitchBook - Funding Data** - https://pitchbook.com/ (Accessed: February 19, 2026)
24. **Satellite Today - Industry News** - https://www.satellitetoday.com/ (Accessed: February 19, 2026)

---

## Appendix: Glossary of Terms

| Term | Definition |
|------|------------|
| **TAM (Total Addressable Market)** | The total market demand for a product or service, representing the maximum revenue opportunity if 100% market share was achieved globally |
| **SAM (Serviceable Addressable Market)** | The portion of TAM that is within the company's geographic and regulatory reach with current products/services |
| **SOM (Serviceable Obtainable Market)** | The realistic portion of SAM that a company can capture, given competition and available resources |
| **CAGR (Compound Annual Growth Rate)** | The mean annual growth rate over a specified period longer than one year |
| **EO (Earth Observation)** | The gathering of information about Earth's physical, chemical, and biological systems via remote sensing technologies, typically from satellites |
| **Downlink** | The transmission of data from a satellite to a ground station on Earth |
| **Edge Computing** | Computing performed at or near the data source (in this case, onboard the satellite) rather than in a centralized data center |
| **Onboard Processing** | Data processing performed directly on the satellite before transmission to Earth |
| **Radiation Hardening** | Design techniques that make electronic components resistant to damage or malfunction caused by ionizing radiation in space |
| **Flight Heritage** | The proven track record of a technology or component having successfully operated in space |
| **LEO (Low Earth Orbit)** | Orbital altitude typically between 160-2,000 km above Earth's surface |
| **ISR (Intelligence, Surveillance, and Reconnaissance)** | Military and defense activities involving information gathering through observation |
| **SIGINT (Signals Intelligence)** | Intelligence derived from electronic signals and systems used by foreign targets |
| **SSA (Space Situational Awareness)** | The ability to view, understand, and predict the physical location of natural and man-made objects in orbit |
| **GPU (Graphics Processing Unit)** | A specialized processor originally designed for graphics rendering, now widely used for AI/ML computations |
| **NVIDIA Jetson** | A series of embedded AI computing platforms from NVIDIA designed for edge AI applications |
| **Hyperspectral Imaging** | Imaging that captures data across a wide spectrum of light wavelengths beyond visible light |
| **Cubesat** | A type of miniaturized satellite made up of standardized 10cm cubic units |
| **6U Satellite** | A cubesat consisting of 6 standard units (approximately 10x20x30 cm) |
| **OTV (Orbital Transfer Vehicle)** | A spacecraft designed to transfer other spacecraft or payloads between orbits |
| **SBIR/STTR** | Small Business Innovation Research and Small Business Technology Transfer programs - US government funding mechanisms for R&D |
| **Cognitive EO** | An approach to Earth observation where satellites use AI to predict, decide, and optimize what imagery to capture and process |
| **TOPS (Trillion Operations Per Second)** | A measure of computing performance, particularly for AI inference tasks |
| **SpaceCloud** | Unibap's platform for satellite cloud computing applications |
| **Payload** | The equipment carried by a satellite to perform its primary mission (e.g., cameras, sensors) |
| **Constellation** | A group of satellites working together as a system to provide coordinated coverage or services |
| **Ground Station** | A facility on Earth used to communicate with and control satellites |
| **GSaaS (Ground Station as a Service)** | A managed service providing ground station capabilities on a pay-per-use basis |

---

*Report prepared by Research Assistant | February 19, 2026*
