# China and Hong Kong USD Credit: Relative-Value Review

**Independent fixed-income research project | Logan DL Bui**  
**Bond market-data snapshot:** 3 December 2026  
**Tools:** Microsoft Excel and PowerPoint

## Overview

This project evaluates whether the additional yield offered by five Asian investment-grade USD bonds maturing in 2030 adequately compensates investors for issuer-specific credit risk and interest-rate exposure.

The analysis combines Treasury-curve benchmarking, issuer credit fundamentals, a transparent analyst-built risk scorecard, spread-versus-risk comparisons, and duration-based stress testing. It culminates in a **relative-value screening view**, not a recommendation to execute trades.

## Bond universe and findings

| Bond / issuer | Approx. spread over U.S. Treasury | Analyst risk score (1 = lowest) | Screening view |
| --- | ---: | ---: | --- |
| Tencent | 39.3 bp | 1.9 | **Small overweight** |
| Alibaba | 49.3 bp | 2.4 | Neutral |
| AIA | 27.5 bp | 1.4 | Neutral |
| CK Hutchison | 43.8 bp | 2.3 | Neutral |
| Amipeace | 27.7 bp | 3.2 | **Underweight** |

**Central conclusion:** Four bonds broadly exhibit higher spreads alongside higher assessed risk. **Amipeace is the exception**, offering almost the same spread as AIA despite a much higher analyst-assigned risk score. Tencent has a modest relative-value advantage, but the edge is small.

The sample's average spread is approximately **37.5 bp**, and the average risk score is **2.2**. The reported spread-versus-risk R-squared is approximately **0.1% for all five bonds** and **97% excluding Amipeace**. These are descriptive results from a very small sample, **not statistically robust evidence** of a market relationship.

## Methodology

### 1. Define a comparable universe

Select five USD-denominated, investment-grade bonds with similar 2030 maturities. Record contractual terms, market yields, ratings, seniority, and issuer or guarantor structures.

### 2. Estimate Treasury-relative spreads

Use U.S. Treasury par-curve yields and interpolate to each bond's **remaining maturity** (not its duration). Compute an approximate benchmark spread:

`Approximate government spread (bp) = [Bond YTM - interpolated Treasury yield] x 10,000`

This is a simplified maturity-matched spread measure, not a full cash-flow Z-spread or option-adjusted spread.

### 3. Assess issuer credit quality

Review ratings and sector-appropriate fundamentals:

- **Tencent, Alibaba and CK Hutchison:** net debt / EBITDA, interest coverage, free cash flow and business risk.
- **AIA:** insurance capital strength and solvency measures.
- **Amipeace:** financing-vehicle structure and Bank of China-related capital/support indicators, treated as proxies rather than direct issuer financial metrics.

### 4. Build a weighted risk scorecard

Assign scores from **1 (lowest relative risk) to 5 (highest relative risk)** across seven factors:

| Pillar | Weight | Components |
| --- | ---: | --- |
| Business profile | 30% | Competitive position (20%); country/sovereign (10%) |
| Financial profile | 40% | Leverage (20%); coverage (10%); cash flow (10%) |
| Modifiers | 30% | Liquidity/policy (15%); support/structure (15%) |

For insurance and bank-related credits, a capital/asset-quality assessment substitutes for conventional corporate leverage, coverage and cash-flow factors. Scores incorporate documented analyst judgment and are **not default probabilities**. Compare the results against rating-implied scores and test alternative weighting assumptions.

### 5. Compare spread versus risk

Plot each bond's spread against its analyst risk score, compare both measures with peer averages, and identify securities that appear relatively attractive or expensive. The screening rules in the pitch use **3 bp spread** and **0.3 risk-score point** tolerance bands.

### 6. Stress-test interest-rate exposure

Approximate price sensitivity using duration:

`Approximate price change (%) = -Modified/effective duration x change in yield`

A parallel **+100 bp** yield shock produces an estimated **3.0%-3.6% price decline** across the five bonds, before convexity and other effects. This illustrates why common rates exposure may dominate the relatively narrow differences in credit spread.

## Investment interpretation

- **Tencent - small overweight:** modestly above-average spread with below-average assessed risk. Watch AI capital expenditure and free-cash-flow recovery.
- **Alibaba - neutral:** widest spread, but also greater cash-flow concerns; compensation appears broadly reasonable.
- **AIA - neutral:** strongest assessed credit, appropriately tight spread, limited spread cushion.
- **CK Hutchison - neutral:** spread appears broadly fair; debt reduction and reinvestment decisions could change the view.
- **Amipeace - underweight:** weak spread compensation relative to the assigned risk score. The precise legal credit-support and guarantee arrangements require verification; confirming stronger support could materially change the conclusion.

## Deliverables

- **Excel model:** bond analysis, Treasury interpolation, issuer credit comparisons, risk scorecard, judgment log, spread-versus-risk screening and rate scenarios.
- **Investment pitch:** `Investment Pitch.pdf` (executive thesis, macro context, issuer credit, relative value, recommendations and methodology appendix).

> The workbook is the source of detailed assumptions and calculations. Include it in this repository only if the underlying data providers' licensing terms permit redistribution.

## Data and limitations

- Bond pricing and analytics were gathered from sources discussed in the project, including FINRA TRACE and Atlantis Data Solutions; contractual terms, ratings, and credit fundamentals were cross-checked where available against issuer disclosures and rating-agency materials.
- The core bond/curve comparison is dated **3 December 2026**. Some macro commentary in the pitch references later developments, including **9 December 2026**, and should not be interpreted as information known on the bond valuation date.
- Sources may have different pricing timestamps, valuation conventions, and coverage. Verify observations on a common date before treating spreads as directly comparable.
- The **Amipeace 2020 bond guarantee/support arrangement remains unverified** in the pitch; Bank of China-related metrics are proxies, not a substitute for reviewing the offering memorandum.
- Credit scores and screening labels reflect subjective, sample-relative assessments. Five observations cannot support reliable statistical inference.
- Duration scenarios are first-order approximations; they exclude convexity, spread changes, transaction costs, liquidity and potential call effects.

## Purpose

The project was undertaken to develop practical fixed-income investment skills: **bond valuation, Treasury-curve interpolation, credit analysis, duration-based risk assessment, relative-value screening and investment communication**.

**Disclaimer:** Educational independent research only. Not investment advice or a solicitation to buy or sell securities.
