# Sydney Public Transport: Recovery Since COVID

A Power BI report that answers one question: **has Sydney's public transport recovered since COVID?**

Built with public Opal trip data from Transport for NSW (July 2016 to June 2024).

![Overview page](01_Overview.png)

## Key findings

- **Overall recovery is 85%.** In January to June 2024, Opal trips were at 85.2% of the same months in 2019.
- **The fair comparison is 78%.** For services that ran for all of 2019 (Bus, Train and Ferry), recovery is 77.9%. The overall figure is lifted by Metro and the CBD Light rail, which opened in 2019.
- **Ferry has fully recovered; Bus and Train have not.** In 2024, Ferry was at 117% of 2019, while Bus (78%) and Train (77%) were still below.
- **The lowest point was August 2021, not 2020.** During the Delta lockdown, trips fell to about 9.1 million, only 14% of August 2019.
- **Adults did not stop travelling; they changed how they pay.** Adult Opal card share fell from 68% (2019) to 38% (2024), while contactless payment (bank card or phone) rose from 3% to 37%.

## Report pages

| Page | Question it answers |
| --- | --- |
| Overview | How far has travel recovered, by year and by mode? |
| Mode Detail | How did each mode recover month by month, and how did the mode mix change? |
| Card Types | Who is travelling, and how do they pay? |
| About the Data | Source, period, key decisions and limits |

A mobile layout is included for the Overview page.

## How it was built

**Data preparation (Power Query)**
- Promoted headers, set data types and renamed columns to business names
- Fixed trip values stored as text (decimals and thousands separators)
- Kept July 2016 to June 2024, because Train, Metro and Light rail data stops in June 2024
- Built dimension tables for mode and card type; grouped 25 card types into 7 card groups

**Data model**
- Star schema: one fact table (Fact Trips) and three dimensions (Dim Date, Dim Mode, Dim Card Type)
- One-to-many relationships with single-direction filtering
- A DAX date table, marked as a date table, with financial year columns

**DAX measures**
- `Total Trips`
- `Trips 2019 Baseline`: compares each period with the **same months** of 2019, so part-years are fair
- `Recovery vs 2019 %` and `Recovery Like-for-Like %`
- `Mode Share %` and `Card Type Share %` (CALCULATE with REMOVEFILTERS)
- `Latest Month Label` and `Period Note` (SELECTEDVALUE and SWITCH) for data freshness and part-year warnings

**Validation**
Every measure was checked against totals calculated directly from the raw file. Total trips (4,579,815,361) match exactly.

**Design and accessibility**
Consistent page layout, highlight colours for key stories, tooltips, alt text on every visual, and a mobile layout.

## Repository contents

| File | Description |
| --- | --- |
| `P1_Opal_Recovery.pbix` | The Power BI report (open with Power BI Desktop) |
| `P1_Opal_Recovery.pdf` | PDF export of all report pages |
| `1_Overview.png to 05_Mobile_Overview.png` | Images of each page and the mobile layout |

## Data source

Transport for NSW Open Data: Opal Trip Counts by month, mode and card type.
The raw data is not included here; it can be downloaded from the Transport for NSW Open Data Hub.

## Note

This is a self-initiated portfolio project using public data. It is not affiliated with or endorsed by Transport for NSW.

## Tools

Power BI Desktop · Power Query · DAX
