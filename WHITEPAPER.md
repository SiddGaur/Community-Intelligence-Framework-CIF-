# The Community Intelligence Framework (CIF)

## A Framework for Community-Powered Health, Learning, and Sustainability

**Status:** Draft for discussion and adoption feedback
**Version:** 0.1
**Public campaign identity:** *Let's Get Our Mojo Back*

---

## Abstract

Population-level physical activity is declining across every age group, and the consequences are visible in earlier onset of chronic disease, rising rates of anxiety and depression, and a measurable thinning of community and social connection. Existing responses to this trend fall into two disconnected categories: energy-harvesting hardware that converts human motion into electricity, and public health or wellness programs that track activity without touching the built environment. Neither, on its own, addresses the underlying problem.

This document proposes the Community Intelligence Framework (CIF), an open, technology-agnostic framework rather than a product, service, or piece of hardware. It defines five pillars of adoption (Move, Connect, Learn, Sustain, and Grow), a reference data architecture built around a nested hierarchy of "digital twins" from the individual to the planet, and an economic mechanism, the Mojo Score, that connects verified improvement in movement and community participation to preventive healthcare investment and insurance pricing.

The framework is designed to be adopted, not purchased: a school, a corporate campus, a residential community, a municipality, or a national government can each implement the same five pillars using entirely different vendors, equipment, and programs, while remaining comparable through a shared data and scoring model. Electricity generated through kinetic hardware is treated throughout as one measurable, but subordinate, outcome. The primary outcomes are healthier individuals, more connected communities, and a demonstrably lower long-term cost of healthcare.

This whitepaper sets out the problem, the framework's structure, its reference architecture, its economic mechanism, illustrative adoption scenarios across sectors, its relationship to prior art, and the governance safeguards required to keep its incentives pointed at investment rather than exclusion.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [The Problem: Declining Movement, Declining Community, Rising Cost](#2-the-problem-declining-movement-declining-community-rising-cost)
3. [Purpose and Scope of This Framework](#3-purpose-and-scope-of-this-framework)
4. [Framework Principles](#4-framework-principles)
5. [The Five Pillars](#5-the-five-pillars)
6. [Reference Architecture](#6-reference-architecture)
7. [The Value-Based Care Mechanism: The Mojo Score](#7-the-value-based-care-mechanism-the-mojo-score)
8. [Illustrative Adoption Scenarios](#8-illustrative-adoption-scenarios)
9. [Relationship to Existing Frameworks and Technologies](#9-relationship-to-existing-frameworks-and-technologies)
10. [Governance, Ethics, and Risk](#10-governance-ethics-and-risk)
11. [Adoption Pathway](#11-adoption-pathway)
12. [Open Research Questions](#12-open-research-questions)
13. [Conclusion](#13-conclusion)
14. [Appendix A: Glossary](#14-appendix-a-glossary)
15. [Appendix B: Prior Art Comparison](#15-appendix-b-prior-art-comparison)

---

## 1. Introduction

Public discourse on declining physical activity, rising chronic disease, and social isolation typically treats these as three separate problems: a public health issue, a mental health issue, and a social cohesion issue. They are frequently addressed by three separate categories of intervention: clinical care, wellness apps, and urban planning. Each of those interventions operates on a different population, at a different time horizon, funded by a different budget line, with no shared measurement system connecting them.

Separately, a smaller and more technical field has explored converting human motion (walking, cycling, playground use) into usable electricity. This field has produced real, working technology (see [Section 9](#9-relationship-to-existing-frameworks-and-technologies)), but it has treated movement primarily as an energy source, with health and community benefits framed as secondary or incidental.

This whitepaper proposes that these are not, in fact, separate problems requiring separate interventions. They share a single upstream cause: **movement and in-person community connection have stopped being the default mode of daily life.** A framework that restores movement and connection as defaults, and measures the result with the same rigor a health system or a utility would apply, can address the public health problem, the mental health problem, the social cohesion problem, and the sustainability problem simultaneously, using the same underlying data model.

The Community Intelligence Framework (CIF) is offered as that shared measurement and coordination layer. It is deliberately structured as a framework, in the sense that Agile is a framework for software delivery or ESG is a framework for corporate reporting, rather than as a product. A framework defines shared pillars, a shared data model, and a shared scoring mechanism; it does not mandate a single vendor, a single piece of hardware, or a single implementing organization.

---

## 2. The Problem: Declining Movement, Declining Community, Rising Cost

Four converging trends motivate this framework:

**Declining functional fitness across age groups.** Basic movement capacity (climbing, running, carrying, balancing) is eroding in both children and adults as unstructured outdoor activity is displaced by sedentary screen time. This is distinct from, and precedes, the onset of diagnosable disease.

**Earlier onset of chronic, lifestyle-driven disease.** Conditions historically associated with middle age, including obesity, type 2 diabetes, iron deficiency, and metabolic syndrome, are increasingly diagnosed in younger cohorts. Chronic, lifestyle-driven disease is the dominant driver of long-term healthcare cost growth in most health systems.

**Rising rates of anxiety, depression, and loneliness.** These trends track closely with increased screen time and decreased in-person social contact, particularly among adolescents and young adults.

**The measurable thinning of community infrastructure.** Parks, courts, and informal community spaces that once produced incidental social contact are used less, while shared local identity and neighbor-to-neighbor familiarity, both established predictors of civic resilience and mental health outcomes, are declining in parallel.

Each of these trends is individually documented in public health and sociological literature. What is less commonly stated is that they are downstream of a single behavioral shift, away from movement and in-person connection as the default way people spend unstructured time, and toward individualized, sedentary, screen-mediated activity. Addressing the shared cause, rather than each downstream symptom separately, is the premise of this framework.

**Illustrative example.** Consider a mid-size town where the average resident's weekly unstructured outdoor activity has declined over a decade. Under current measurement practice, that decline would not appear directly in any public dashboard: it might eventually surface, years later, in rising local rates of pediatric obesity (a health department metric), lower reported life satisfaction (a survey-based metric, if collected at all), and declining usage of municipal parks (a parks department metric, rarely cross-referenced with health data). Three departments, three metrics, no shared signal, and no early warning. A shared movement and connection metric, tracked from the outset, would have surfaced the underlying trend years before its downstream consequences appeared in any of those three separate systems.

---

## 3. Purpose and Scope of This Framework

The purpose of this framework is to give any organization, regardless of sector or scale, a shared, adoptable structure for:

1. Increasing physical movement and functional fitness among the people it serves.
2. Increasing in-person community participation and social connection.
3. Delivering education (particularly STEM and sustainability literacy) through direct experience rather than instruction alone.
4. Measurably reducing environmental impact, including but not limited to energy generation.
5. Converting all of the above into a defensible economic case for continued investment, particularly in preventive healthcare.

The framework is explicitly out of scope for:

- Specifying or mandating any particular hardware vendor, equipment manufacturer, or software product.
- Real estate valuation or property markets (a plausible secondary effect, deliberately excluded from this version of the framework to keep its initial scope to health and community outcomes).
- Prescribing a single global threshold for what constitutes a "healthy" score; thresholds are set locally, as described in [Section 7](#7-the-value-based-care-mechanism-the-mojo-score).

---

## 4. Framework Principles

Three principles govern every design decision described in this document.

**Principle 1: Outcome ordering is fixed, even though implementation is not.** Every adopter is free to choose its own hardware, software, and programming. No adopter is free to reverse the outcome hierarchy: health and community outcomes are always the primary objective, and any energy, carbon, or cost outcome is always reported as a downstream, supporting metric. This is enforced structurally, not just rhetorically, through the reference architecture in [Section 6](#6-reference-architecture) and the metrics guidance in [Section 12](#12-open-research-questions).

**Principle 2: Score calculation is standardized against a published national or global baseline; scoring targets are locally governed.** These are two different things, and the framework depends on keeping them separate. The score itself, its formula, its input signals, and its normalization against a published national or global reference distribution, is calculated identically for every adopter, so that a given score means the same thing in any school, campus, or city, and can be benchmarked against a common average. Without this, insurers and governments would have no consistent way to identify which communities are genuinely falling behind and which are not, and the mechanism in [Section 7](#7-the-value-based-care-mechanism-the-mojo-score) would have nothing reliable to act on. What is locally governed is the *target*: what a given school, campus, or city treats as "good enough" for its own purposes, what improvement rate it celebrates, and what its own internal investment or incentive thresholds are, set by that community's own governing body (a school board, a municipal health department, a resident panel). A community below the published baseline is not penalized for its starting point (see Principle 3); it is simply identified, consistently, as a candidate for investment.

**Principle 3: The mechanism only ever routes toward investment, never penalty.** Wherever this framework creates a financial or policy lever (see [Section 7](#7-the-value-based-care-mechanism-the-mojo-score)), that lever must direct additional support, funding, or investment toward lower-scoring individuals and communities. It must never be used to increase a cost, deny a service, or withdraw investment based on a low score. A framework whose incentives point the opposite way would reproduce exactly the disparities it is designed to close.

---

## 5. The Five Pillars

Every adopter, regardless of scale or sector, implements the same five pillars. A school, a corporate campus, a municipality, and a national government can each speak the same framework language while choosing entirely different technology and programming to get there.

### 5.1 Move
Increasing physical activity and functional fitness. This is the foundational pillar; every other pillar depends on the movement data it generates.

*Example: a primary school replaces a portion of its standard playground equipment with kinetic equivalents (merry-go-rounds, seesaws) and adds a short daily "movement block" to the school schedule. Movement frequency and duration, not just calories, become a tracked metric alongside conventional attendance.*

### 5.2 Connect
Increasing community participation and social belonging, typically through shared, visible activity rather than individual tracking alone. The mechanism is deliberately physical: a scheduled, shared activity draws people to the same park or common space at the same time, and it is that repeated, in-person co-presence, not the activity itself, that does the work of rebuilding community. People who show up week after week to do the same thing alongside the same neighbors gradually move from being strangers who happen to live nearby to people who recognize each other, then talk, then look out for one another; the shared activity is the reason to be there, but the connection is the actual outcome.

*Example: a residential community organizes a weekly, multi-generational outdoor challenge (a water-relay event feeding a demonstration water wheel) rather than relying on individual fitness tracking. The event's scheduled, recurring nature is what consistently brings residents to the community park at the same time each week; over successive weeks, the same participants begin recognizing and greeting one another, forming informal groups, and coordinating outside the scheduled event itself. The shared, in-person nature of the event is the intervention; participation and repeat attendance (not just steps) are the tracked outcomes, and growing neighbor-to-neighbor familiarity, visible in the Neighborhood Twin as rising repeat co-attendance, is the signal that the pillar is working.*

### 5.3 Learn
Delivering education, particularly in STEM and sustainability, through direct, embodied experience rather than instruction alone.

*Example: a corporate campus installs a small kinetic energy display connected to its fitness center equipment, so employees see, in real time, how their workout output compares to the campus's actual electricity draw; a sustainability team uses the same display in onboarding to teach energy literacy experientially rather than through a slide deck.*

### 5.4 Sustain
Measurable reduction in environmental impact: energy and carbon. This pillar produces the electricity and carbon-avoidance metrics that are visible and easy to report, but it is deliberately the fourth pillar, not the first.

*Example: a municipal park network aggregates kinetic-equipment energy generation across all its sites into a single, published carbon-avoidance figure, reported alongside (not instead of) participation and fitness metrics, in the town's annual sustainability report.*

### 5.5 Grow
Health outcomes, economic impact, innovation, and quality of life, the pillar where the other four convert into an economic case for continued investment (detailed in [Section 7](#7-the-value-based-care-mechanism-the-mojo-score)).

*Example: a regional health insurer partners with three municipalities that have adopted the framework for two years, and compares claims trends in participating neighborhoods against a matched control group, to evaluate whether the Move, Connect, and Learn data correlates with reduced downstream utilization.*

---

## 6. Reference Architecture

The architecture below is one reference way to implement the Five Pillars technically. It is not mandatory in its specific technology choices; any adopter may substitute different hardware, sensors, or software, provided the underlying data model in [Section 6.2](#62-the-population-twin-hierarchy) remains interoperable across adopters.

### 6.1 Data Capture Layer
Physical equipment (kinetic playground and gym equipment, energy-harvesting walkways, gamified community challenges) paired with motion, load, and biometric-adjacent sensors, plus optional wearables. This layer captures frequency, intensity, duration, and participation, not only kilowatt-hours.

### 6.2 The Population Twin Hierarchy
Data flows upward through a nested hierarchy, each level an aggregation of the one below it. Not every adopter needs every level; a single school may stop at the School Twin, while a national program extends the full chain.

```
Individual (Person) Twin
        │
        ▼
Family Twin
        │
        ▼
School / Corporate Campus Twin
        │
        ▼
Neighborhood Twin
        │
        ▼
Community Twin
        │
        ▼
City Twin
        │
        ▼
State / Regional Twin
        │
        ▼
Nation Twin
        │
        ▼
Planet Twin
```

Each level aggregates the same underlying signal categories: physical activity, participation, learning engagement, energy generated, environmental metrics, social interaction, and (with consent, at the individual level only) health indicators.

*Example: a City Twin for a mid-size municipality might show that neighborhood-level participation has risen 12 percent over a school year in three districts that adopted kinetic playground equipment, while remaining flat in two districts that have not yet adopted the framework, a comparison the City Twin makes possible precisely because both sets of neighborhoods report into the same data model.*

### 6.3 The Intelligence Layer
An analytical layer over the twin hierarchy that:

- Flags individuals or cohorts trending toward preventable chronic conditions.
- Recommends personalized and community-level movement interventions.
- Supports predictive population risk models for insurers and health systems.
- Surfaces which equipment mixes, challenge formats, or scheduling changes most increase participation at a given site.

This layer is intentionally described as invisible infrastructure. It is the mechanism by which movement data becomes actionable, not a feature to be marketed on its own.

### 6.4 The Community Layer
Public dashboards, leaderboards, and shared recognition, converting individual participation into a visible, shared community event.

*Illustrative dashboard output:*

```
COMMUNITY MOJO SCORE

Community Mojo Score:        78 / 100
Children active today:       186
Adults exercised today:       94
Energy generated:          18.7 kWh
CO2 avoided:                12.3 kg
Calories burned:            48,200
Weekly community rank:           #3
```

This is presented, deliberately, as a community health dashboard that happens to include an energy line item, not an energy dashboard.

---

## 7. The Value-Based Care Mechanism: The Mojo Score

### 7.1 Individual and Community Scoring

The Mojo Score is a composite index, computed by the intelligence layer from Individual and Community Twin data, weighted toward *improvement over time* rather than a static snapshot of current health or activity. It is expressed at two levels:

- **Individual Mojo Score:** one person's trend line.
- **Community Mojo Score:** the aggregated score for a neighborhood, school, campus, or city.

Both are calculated using the same standardized methodology everywhere, and both are reported against a published **national or global baseline** (an average or percentile distribution maintained across all participating communities), so that a score of 41 means the same thing, and is comparable, wherever it is measured. This is what allows an insurer or a government to identify, consistently, which communities are falling behind and which are not, the question this section exists to answer.

As established in [Principle 2](#4-framework-principles), what is set locally by each adopting community is not this calculation or baseline, but the *target*: the improvement rate a community treats as success, and the internal thresholds it uses to design its own incentives.

### 7.2 Insurance Realignment: A Worked Example

Conventional health insurance pricing is largely static: age, pre-existing conditions, and a point-in-time health assessment set the premium. A person with a poor health history continues paying an elevated premium even after their health measurably improves, because the pricing model rewards the starting point, not the trend.

*Worked example (illustrative, not based on a specific insurer's actual pricing).* An individual enrolled in a wellness-linked plan begins with a below-average Individual Mojo Score, reflecting low baseline movement and a prior diagnosis of a lifestyle-related condition. Over 12 months of participation, their score rises steadily, corroborated by two follow-up clinical tests showing improved biomarkers. Under a conventional model, their premium would be set once, at enrollment, based on the original diagnosis, and would not move regardless of the improvement. Under the mechanism proposed here, the verified rise in score, confirmed by the clinical tests rather than self-reported data alone, becomes actuarially defensible grounds for a **mid-policy premium reduction**, not merely a discount available at the next renewal.

### 7.3 Redirecting Preventive Investment: A Worked Example

Applied at the Community Mojo Score level, the same logic reverses the usual pattern of wellness investment. Conventional employer and insurer wellness programs tend to concentrate resources where engagement is already high, because that is where existing programs see adoption.

*Worked example (illustrative).* Two neighborhoods within the same city adopt the framework. Against a published national baseline average of 60, Neighborhood A already has high participation and a Community Mojo Score of 82. Neighborhood B has low participation and a Community Mojo Score of 41. Because both scores are calculated the same way and benchmarked against the same national baseline, the city's health department can say with confidence that Neighborhood B, not Neighborhood A, is falling behind. Under the safeguard in [Principle 3](#4-framework-principles), Neighborhood B becomes the priority target for subsidized equipment, free preventive screenings, and community health worker outreach. The lower score, read against a common baseline rather than a locally chosen one, is what makes it possible to say which neighborhood needs attention at all; it is treated as a signal for where investment is most needed, never as a justification for higher costs or reduced attention.

### 7.4 Governance Safeguards

Because a poorly governed version of this mechanism could reproduce the same disparities it is designed to close (a form of health-based redlining, charging more or investing less where the score is low), the framework treats the following as non-negotiable:

- Premium adjustments respond only to **verified improvement**, never to a low starting point or an existing condition.
- A low Community Mojo Score, measured against the published national or global baseline, triggers **investment**, never a service reduction, a coverage denial, or a higher price.
- The score's calculation and its baseline are standardized and published; only the local *target*, what a community treats as sufficient improvement for its own incentive design, is set by that community's own governing body, not imposed externally.

---

## 8. Illustrative Adoption Scenarios

The following scenarios are illustrative composites, intended to show how the same framework produces different implementations at different scales. They are not descriptions of an existing deployment.

### 8.1 A Primary School
A single public primary school adopts the **Move** and **Learn** pillars first. It installs two kinetic playground units and pairs them with a STEM unit on energy conversion, taught using the school's own generation data. A basic School Twin tracks movement frequency and participation. No insurance or municipal integration exists yet; the goal at this stage is engagement and curriculum integration alone.

### 8.2 A Corporate Campus
A corporate campus with an existing ESG reporting obligation adopts **Move**, **Sustain**, and **Grow**. Its fitness center is retrofitted with energy-generating equipment, feeding a live dashboard used both for employee engagement and for the campus's annual sustainability disclosure. Its wellness insurance plan is renegotiated to incorporate the Individual Mojo Score mechanism described in [Section 7.2](#72-insurance-realignment-a-worked-example), giving employees a direct incentive tied to the same participation data already being collected for ESG purposes.

### 8.3 A Municipality
A mid-size city adopts all five pillars across its park network and public schools. A City Twin aggregates data from every participating site. The city's public health department uses neighborhood-level Community Mojo Scores, alongside its existing crime, air-quality, and traffic dashboards, to prioritize where new parks and preventive health outreach are funded, per the mechanism in [Section 7.3](#73-redirecting-preventive-investment-a-worked-example).

### 8.4 A National Health Ministry
A national Ministry of Health, having observed positive utilization trends in several municipalities that adopted the framework independently, establishes a State and Nation Twin to aggregate data across all participating cities. This gives the ministry a comparable, city-by-city view of population movement and preventive health trends, informing national budget allocation for parks, schools, and preventive care infrastructure, without requiring any single national vendor contract.

---

## 9. Relationship to Existing Frameworks and Technologies

The individual technical components this framework draws on are, in most cases, already mature. What does not yet exist is the integration layer connecting them.

| Component | Maturity | Example |
|---|---|---|
| Electricity-generating playground equipment | Prototype / limited deployment | Empower Playgrounds (Ghana): merry-go-rounds powering LED lanterns and rural school electrification |
| Energy-generating outdoor gym equipment | Commercially available | Bikes, ellipticals, and rowers wired to local demand or demonstration loads |
| Energy-harvesting floors and walkways | Commercial niche | Pavegen: kinetic floor tiles deployed in airports, retail spaces, and smart-city pilots, paired with footfall analytics |
| Human-powered charging stations | Common | Bicycle-to-charge kiosks, crank chargers |
| Crowd-scale kinetic harvesting | Academic concept | MIT "Crowd Farm": public-space crowd movement proposed as a power source |
| Integrated health, education, energy, and community intelligence framework | **Not found** | This is the gap this framework addresses |

This framework's relationship to methodologies such as Agile (software delivery), Lean (manufacturing), Six Sigma (quality control), ESG (corporate reporting), and Digital Twin (industrial systems) is structural rather than topical: like each of those, it defines a shared set of pillars and a shared measurement model, while remaining agnostic to the specific tools, vendors, or technologies an adopter chooses to implement them.

---

## 10. Governance, Ethics, and Risk

**Data privacy and consent.** Individual-level Twin data, particularly for children, must be consent-first, minimally invasive, and compliant with applicable child-data and health-data regulation in the adopting jurisdiction (for example, COPPA and GDPR-equivalent regimes) from the point of first deployment, not retrofitted later.

**Equity of access.** A framework that only reaches communities that can already afford it reproduces the disparities it is meant to close. Subsidized or low-cost deployment models for under-resourced schools and neighborhoods should be part of the initial design, not a later addition.

**Resistance to shallow gamification.** Dashboards and leaderboards must be designed to reinforce durable behavior change and community bonding, not short-lived novelty engagement that fades once the initial appeal of a leaderboard wears off.

**Physical safety.** Kinetic equipment intended for children must meet applicable playground safety standards independent of, and without compromise for, its energy-generation function.

**Messaging discipline.** The energy and carbon outcomes of this framework are the most legible to communicate, but they are not its differentiated value. Public communication about any adoption should lead with health and community outcomes, with energy reported as a supporting metric.

**The non-negotiable safeguard on the Mojo Score.** As stated in [Section 7.4](#74-governance-safeguards), the scoring mechanism must only ever route toward investment. Any implementation that uses a low score to justify a higher price, a denial of coverage, or reduced public investment has inverted the framework's core safeguard and should not be considered a valid implementation of it.

---

## 11. Adoption Pathway

An illustrative, non-mandatory sequence by which an adopter might progress:

1. **First adopter site.** A single school, park, or campus implements the Move pillar with basic kinetic equipment and a simple participation dashboard.
2. **Twin data foundations.** Individual and local Twin data models are introduced; longitudinal tracking of participation and fitness trend begins.
3. **Multi-site network.** Additional sites within the same city, district, or company adopt the same data model, enabling cross-site comparison at the City or Campus Twin level.
4. **Healthcare partnership.** An insurer or health system formally partners with adopting sites to evaluate the correlation between participation data and utilization or cost outcomes, opening the mechanism described in [Section 7](#7-the-value-based-care-mechanism-the-mojo-score).
5. **Open adoption at scale.** The data model and scoring specification are published openly, allowing any municipality, school district, corporate campus, or government to adopt them directly, independent of any single hardware or software vendor.

---

## 12. Open Research Questions

1. **Public health:** Can measurable improvements in community activity and functional fitness be attributed to framework adoption specifically, as distinct from general activity trends in a given region?
2. **Behavioral science:** Does visible community feedback and inter-site competition produce durable increases in participation, or does the effect fade once novelty wears off?
3. **Systems design:** What is the minimum viable data schema that keeps the Population Twin hierarchy interoperable across adopters using different hardware and software vendors?
4. **Health economics:** What is the actual, measured relationship between a rising Community Mojo Score and downstream healthcare utilization, and over what time horizon does that relationship become statistically defensible for insurance pricing purposes?
5. **Funding models:** What contract or grant structures (value-based, outcomes-based) would allow municipalities, ESG programs, and health payers to fund adoption based on demonstrated health and social outcomes, rather than on the more easily quantified energy and carbon metrics alone?
6. **Baseline governance:** Which body calculates and publishes the national or global baseline described in [Section 7.1](#71-individual-and-community-scoring), how frequently is it recalculated, and what prevents it from being manipulated by an adopter reporting favorable data? A national statistics agency, health ministry, or global institution (WHO or a similar body) maintaining a consumer-price-index-style published rate is one plausible model, but the governance of the baseline itself needs to be resolved before insurers or governments can rely on it.

---

## 13. Conclusion

The response to declining movement, declining community connection, and rising chronic disease need not be three separate interventions funded from three separate budgets and measured by three separate departments. This whitepaper has proposed a single framework, built around five shared pillars, a common data architecture, and an economic mechanism that converts verified community improvement into a defensible case for preventive healthcare investment.

Its central design choice is ordering: electricity, carbon avoidance, and other environmental metrics are real and worth reporting, but they are consistently treated as the fourth pillar and the least important output, never the first. Health, community connection, and education are the objective function. This ordering, and the framework's explicit refusal to be tied to any single vendor or technology, are what allow it to be adopted by a school, a corporate campus, a municipality, or a national government alike, each implementing it differently, all measured by the same underlying model.

---

## 14. Appendix A: Glossary

**Adopter.** Any school, corporate campus, residential community, municipality, or government implementing this framework.

**Community Mojo Score.** The aggregated Mojo Score for a defined community (neighborhood, school, campus, or city), weighted toward improvement over time.

**Individual Mojo Score.** One person's Mojo Score, weighted toward improvement over time rather than a static health snapshot.

**National/Global Baseline.** The published reference average or percentile distribution against which every Individual and Community Mojo Score is benchmarked. Calculated using the same standardized methodology across all adopters, it is what makes scores comparable across communities, and is distinct from the locally-governed *target* a given community sets for its own incentive design (see [Principle 2](#4-framework-principles)).

**Population Twin Hierarchy.** The nested data structure connecting Individual, Family, School/Campus, Neighborhood, Community, City, State/Nation, and Planet level aggregations.

**The Five Pillars.** Move, Connect, Learn, Sustain, and Grow: the five categories of implementation every adopter works within.

**Value-based care mechanism.** The economic logic connecting verified Mojo Score improvement to insurance pricing and preventive healthcare investment decisions, described in [Section 7](#7-the-value-based-care-mechanism-the-mojo-score).

---

## 15. Appendix B: Prior Art Comparison

See [Section 9](#9-relationship-to-existing-frameworks-and-technologies) for the full comparison table of existing kinetic-energy technologies and their maturity. None of the listed technologies include a community wellness data model, a population twin architecture, or a value-based care mechanism; each is a hardware or engineering solution, not a framework.
