---
layout: default
title: "Did the Sydney Metro raise house prices? Evidence from the M1 North West line"
---

# Did the Sydney Metro raise house prices?

### Evidence from sales around the M1 North West line, 2014-2025

**Indra Liauw-Prior** · Spatial Economist · MSc Local Economic Development, LSE

[CV](Indra_Liauw-Prior_CV_2page.pdf) · [LinkedIn](https://www.linkedin.com/in/indra-liauw-prior-1a2b3c) · [Portfolio home](https://indraliauwprior.github.io/) · [GitHub](https://github.com/indraliauwprior) · [Email](mailto:indraliauwprior@gmail.com)

*Part two of my Sydney Metro M1 project. Part one measures how the line changed [access to jobs](LINK).*

---

## Summary

I used every residential sale recorded by the NSW Valuer General from 2014 to 2025 to test whether house prices near M1 stations rose after the line opened. The answer depends on which stations you look at.

- Pooling all stations, there's no measurable effect. Prices near stations didn't change relative to prices 5-10 km away after opening.
- Splitting the North West line into stations that brought rail to an area for the first time (Tallawong to Cherrybrook) and stations that were already on the rail network (Epping to Chatswood) changes the picture. Houses within 2 km of the newly connected stations rose about **7%** more than houses 5-10 km away after the line opened in May 2019.
- Around the already-connected stations there is no reliable effect. The apparent fall in prices there turns out to be a decline that started before the metro opened.

This matches what the accessibility model predicts: the largest gains in access went to the outer north-west, and that's also where prices responded.

![Event study, houses near outer and inner North West stations](figures/m1_event_study_outer_inner.png)

---

## Data

**Property sales.** The NSW Valuer General publishes bulk sales data as weekly zip files of .DAT records. I wrote a compiler that reads every weekly file from 2014 to 2025, keeps the sale records, and removes duplicates (the same sale often appears in more than one weekly file). I kept residential sales between $100,000 and $15 million and geocoded each one from its street address and postcode.

Each sale is flagged as a house or a unit, using the unit number and strata lot fields in the raw records. About 58% of sales within 10 km of the line are units. This matters because units sell for far less than houses (about 53% less in the same SA2 and quarter), and the share of units near stations grew as apartments went up. Without the flag, more apartment sales near stations would look like falling prices.

**Stations.** M1 station locations come from the Transport for NSW GTFS feed, collapsed to one point per station. Each sale is matched to its nearest station, which also gives it an opening date: 26 May 2019 for Tallawong to Chatswood and 19 August 2024 for Chatswood to Sydenham. Sales whose nearest station is on the Sydenham to Bankstown section are dropped, since that section wasn't operating during the study period.

**Sample.** All sales within 10 km of a station: 543,388 sales in total, 223,987 of them houses.

---

## Method

Sales are grouped by distance to the nearest station:

| Band | Role |
|---|---|
| 0-800 m | Walking distance |
| 0.8-2 km | Short bus or cycle |
| 2-5 km | Feeder bus or park and ride |
| 5-10 km | Comparison group |

The 5-10 km ring is the comparison because it shares the same housing market, schools and regional trends as the areas near stations, but is mostly too far away to benefit directly.

All models are run on log sale price, with SA2 and quarter fixed effects and standard errors clustered by SA2. The SA2 effects compare sales within the same small area, and the quarter effects absorb Sydney-wide price movements such as interest rate changes and the COVID boom.

I built the analysis up in stages:

1. **Baseline gradient.** Are prices higher closer to stations, regardless of timing?
2. **Before and after by band.** Did prices in each band change after opening, relative to 5-10 km?
3. **Event study.** How did the near-station price gap move year by year around opening? This also checks whether near and far areas were already diverging beforehand.
4. **Outer vs inner stations.** A triple difference comparing newly connected stations with already-connected ones.

---

## Results

### No effect when all stations are pooled

Across the full sample there's no price gradient: within the same SA2 and quarter, being closer to a station isn't associated with higher prices. The before/after band estimates are all small and insignificant, both for all sales and for houses only. For houses within 800 m, the estimate is +4.8%, but the confidence interval runs from about -3% to +13%.

An event study on houses within 2 km of the North West stations shows the same thing: the gap to the 5-10 km ring sits within about 5% of zero in every year, before and after opening.

### Newly connected stations vs already-connected stations

Pooling hides an important difference. The eight outer stations (Tallawong, Rouse Hill, Kellyville, Bella Vista, Norwest, Hills Showground, Castle Hill and Cherrybrook) had no rail service before 2019. The five inner stations (Epping, Macquarie University, Macquarie Park, North Ryde and Chatswood) were already on the Sydney Trains network, so for them the metro was mostly a service upgrade.

Run separately, the two groups behave very differently. Around outer stations, the near-station price gap is flat in the five years before opening, then rises: about +14% in the first full year after opening and +6-8% in the years after that, before narrowing towards the end of the period. Around inner stations, near-station houses were already losing ground before the metro opened, and that decline simply continues afterwards.

| | (1) | (2) | (3) |
|---|---|---|---|
| Near × post × outer | 0.132*** | 0.069* | 0.080 |
| | (0.039) | (0.032) | (0.048) |
| Near × post × inner | | -0.063** | 0.034 |
| | | (0.024) | (0.031) |
| Near × trend | | | -0.015* |
| | | | (0.006) |
| Near × outer × trend | | | 0.014** |
| | | | (0.004) |
| Observations | 96,259 | 96,259 | 96,259 |

*Houses near North West stations. "Near" is within 2 km; the comparison is 5-10 km. Log sale price with SA2 and quarter fixed effects, standard errors clustered by SA2. Column 1 reports the gap between outer and inner stations. Column 2 is the same model with the effect for each group reported separately. Column 3 adds a separate linear trend for near-station areas in each group. \* p < 0.05, \*\* p < 0.01, \*\*\* p < 0.001.*

Column 2 gives the main result: houses near outer stations rose about 7% after opening (e^0.069 - 1), and houses near inner stations fell about 6%.

Column 3 checks whether those numbers are driven by trends that were already under way. The trend terms show that near-station areas around inner stations were losing about 1.5% a year relative to their comparison ring, while near-station areas around outer stations were essentially flat. Once those trends are allowed for, the inner effect disappears (0.034, not significant). The outer effect stays about the same size at +8%, but becomes less precise (p ≈ 0.10), which is expected when trend terms are added.

---

## What I take from this

The M1 raised house prices by roughly 7-8% within 2 km of stations that brought rail to an area for the first time. Where rail already existed, there's no effect I can reliably detect.

This fits with the first part of the project. The accessibility model shows the largest gains in access to jobs in the outer north-west, because those areas went from having no rail to being on a direct line to Macquarie Park and Chatswood. That's where prices moved. At Epping or Chatswood, the metro mainly replaced an existing train service, and buyers there had little new to pay for.

---

## Limitations

- **COVID.** The biggest premium, in the first full year after opening, falls in mid-2020 to mid-2021, at the peak of the pandemic boom in outer-suburban houses. The comparison group is also outer-suburban, which helps, but buyers may have favoured station areas for reasons unrelated to the line during that period.
- **Anticipation.** The North West line was committed and under construction well before 2014, so some of the uplift may already be in prices at the start of the data. If so, these estimates understate the full effect of the line.
- **Precision once trends are allowed for.** The outer effect is significant in the main model but only marginal once group-specific trends are added. Those trends are estimated over the whole period, so if the effect builds gradually they may absorb part of it.
- **Few dwelling characteristics.** The sales data separate houses from units but don't record bedrooms, floor area or condition. Repeat sales of the same property would control for this and are a natural next step.
- **The City section is too recent.** Chatswood to Sydenham opened in August 2024, leaving barely a year of post-opening sales, so the results here come from the North West stations.
- **Inner-station decline.** Near-station houses around Macquarie Park, Chatswood and Epping lost ground relative to suburbs further out across the whole period. One possible reason is the scale of apartment development around those centres, but I haven't tested this.

---

## Tools

Python (pandas, GeoPandas, pyfixest, matplotlib) · NSW Valuer General bulk sales data · Transport for NSW GTFS · ABS SA2 boundaries (2021)

## Code

- [Sales compiler: weekly .DAT files to one cleaned CSV](LINK)
- [Geocoding and station distance bands](LINK)
- [Regressions and figures](LINK)
