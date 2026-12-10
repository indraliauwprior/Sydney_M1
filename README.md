# Job accessibility and the Sydney Metro M1

This project measures how much the Sydney Metro M1 line has changed access to jobs across Greater Sydney. I built a gravity accessibility model in Python and ran it on four versions of the public transport network: one without the M1, and one for each stage of the line as it was built. Comparing them gives the accessibility gain for every SA2 in Greater Sydney at each stage.

![Accessibility gain from the M1 by SA2](m1_accessibility_gain.png)

## Why accessibility?

Transport projects are usually judged on travel time savings along the line itself. That misses the bigger picture. A new line changes how many jobs people can reach across the whole network, including people who never ride it directly but connect to it by bus or train. A gravity model captures this by counting every job reachable by public transport and giving closer jobs more weight than distant ones.

## Network scenarios

I created four GTFS feeds from the Transport for NSW timetable, each with a different amount of the M1 included:

| Scenario | M1 section included | Represents |
|---|---|---|
| No M1 | None | Network before the metro |
| 2019 | Tallawong to Chatswood | Metro North West, opened May 2019 |
| 2024 | Tallawong to Sydenham | City extension, opened August 2024 |
| Full | Tallawong to Bankstown | Full line in the current timetable |

For the "No M1" feed, I removed every M1 trip from `routes.txt`, `trips.txt` and `stop_times.txt`. For the staged scenarios, I wrote a function that takes a list of station names and removes those stops from M1 trips only, then drops any trip left with fewer than two stops. This means one function builds every stage of the line, and the rest of the network stays the same across all scenarios.

`stop_times.txt` for Greater Sydney is large, so it's read and filtered in chunks of 500,000 rows.

## Method

### Origins and destinations

**Origins** are the centroids of the 2021 ABS SA2 boundaries within Greater Sydney, projected to GDA2020 / MGA zone 56 (EPSG:7856) before the centroids are calculated.

**Destinations** are Transport for NSW travel zones (TZ21), with 2021 employment taken from the TZP24 employment projections. I kept only the top 20% of travel zones by employment. These zones hold most of Sydney's jobs and cut the size of the travel time matrix a lot.

### Travel times

Travel time matrices are calculated with [r5py](https://r5py.readthedocs.io/), using an OpenStreetMap extract of Sydney for walking and the GTFS feeds for transit. Settings:

- Modes: public transport and walking
- Departure: 8:00 am on a weekday, with a one-hour departure window so results aren't sensitive to the exact minute of departure
- Maximum trip time: 90 minutes

### Gravity model

Accessibility for each SA2 *i* is the number of jobs at every destination *j*, weighted by a negative exponential decay on travel time:

$$
A_i = \sum_j E_j \, e^{-\beta t_{ij}}
$$

where $E_j$ is 2021 employment in travel zone *j* and $t_{ij}$ is the travel time in minutes. I used β = 0.035, which gives a 20 minute trip a weight of about 0.5 and a 60 minute trip a weight of about 0.12.

Employment is held at 2021 levels in every scenario. Any difference in accessibility between scenarios therefore comes from the network alone, not from job growth.

For each SA2 I calculated the absolute gain (`acc_with_m1 - acc_no_m1`) and the percentage gain relative to the no-M1 scenario. All four scenarios are combined into one panel (`acc_panel.csv`) for the next stage of the project.

## Results

<!-- Add your key numbers and maps here -->

![2019 stage](figures/gain_2019.png)

![2024 stage](figures/gain_2024.png)

## Limitations

- **The counterfactual uses today's network.** Each scenario is the current timetable with parts of the M1 removed, not the network as it actually ran in that year. Before the metro, the Epping to Chatswood section and the Sydenham to Bankstown line were Sydney Trains lines, and removing the M1 here leaves no rail service on those corridors. The gains in those areas are likely to be overstated. Bus routes have also changed since 2019.
- **SA2 centroids** are geometric rather than population-weighted, so large SA2s on the urban fringe may have centroids a long way from where people actually live.
- **Destinations** are limited to the top 20% of travel zones by employment, so jobs in smaller centres are left out.
- **β is not calibrated** against observed travel behaviour. The next step is to test how sensitive the results are to different values.
- SA2s that can't reach any destination within 90 minutes have an accessibility of zero.

## Files

```
├── OSMcompiler.ipynb       # Reads the Sydney OSM extract with pyrosm, saves a driving network (GraphML)
├── NetworkAnalysis.ipynb   # SA2 and travel zone prep, GTFS scenarios, r5py travel times, gravity model
├── acc_panel.csv           # Accessibility for each SA2 under all four scenarios
└── sydney_m1_accessibility.gpkg  # SA2 accessibility gains for mapping in QGIS
```

## Data

- ABS Statistical Area Level 2 boundaries, 2021 (GDA2020)
- Transport for NSW, TZP24 employment by travel zone
- Transport for NSW, Travel Zone 2021 boundaries
- Transport for NSW, Greater Sydney GTFS static timetable
- OpenStreetMap extract of Sydney (.osm.pbf)

## Tools

Python, pandas, GeoPandas, r5py, pyrosm, OSMnx, matplotlib, QGIS

## Next steps

The next part of this project uses the accessibility panel to look at [house prices](m1_house_prices.md), testing whether SA2s that gained more access to jobs saw different price growth between 2014 and 2025.
