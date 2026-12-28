# Social Media Analytics Dashboard (Power BI)

An interactive Power BI dashboard that compares engagement, ad spend and ROI across Instagram, Facebook, TikTok, LinkedIn and Twitter, built on a Kaggle dataset of 9,000 records.

- **Course:** CIS 342, Minnesota State University, Mankato
- **Team (2 students):** Ruth Mechegia, Sawaira Niaz
- **My role:** Built the dashboard together with my teammate, wrote up the analysis and co-presented the findings.

![ROI vs. ad spend](images/roi-vs-ad-spend.png)

## Questions answered
1. Which platform has the highest engagement rate?
2. Which platform delivers the best ROI on ad spend?
3. Which platform drives the most conversions?
4. Where does ad spend stop paying off?

## Key findings
- **Facebook had the best ROI** (0.45), TikTok the lowest (0.35).
- **ROI drops sharply above about $400 in ad spend,** so low-to-mid budgets are more efficient.
- **Twitter had the largest share of conversions** (20.4%), but all five platforms were within one percentage point.
- **Instagram had the best engagement-to-reach ratio** (3.9), which makes it the strongest for organic content.

## How I built it
- **Cleaning in Power Query:** imputed missing ad spend, engagement and conversion values with mean or median, removed rows with too many gaps, standardized platform names and formats.
- **DAX measures:** Engagement per Dollar, Engagement-to-Reach Ratio, Cost per Conversion, Total Ad Spend, estimated Revenue and ROI.
- **Interactive dashboard:** platform slicers, trend lines, and an insights panel on each page.

## Repository contents
| Path | What it is |
|---|---|
| `dashboard/social-media-analytics.pbix` | The Power BI file. Open it in Power BI Desktop |
| `docs/presentation.pdf` | Class presentation |

## Tools
Power BI · Power Query · DAX · Excel
