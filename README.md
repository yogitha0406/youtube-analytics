# YouTube Analytics using Python

Exploratory analysis of nearly 1,000 of the most subscribed YouTube channels: which channels, categories and countries are biggest, when they were created, and what relates to subscribers, views and earnings.

**Author:** Yogitha M

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Project Structure
| Path | Contents |
|---|---|
| `Youtube_analytics.ipynb` | Data cleaning, charts and findings |
| `data/Global_YouTube_Statistics.csv` | Raw data (995 rows, 28 columns) |
| `data/cleaned_youtube.csv` | Cleaned data produced by the notebook (986 rows) |
| `data/youtube_cleaned.csv` | Another cleaned version, not used by the notebook |
| `reports/` | Project report (Word) and presentation (PowerPoint) |

## Dataset
Global YouTube Statistics, from Kaggle. Earnings are estimates, not real income.

## Project Workflow
1. Load the data
2. Clean the data
3. Explore it with charts
4. Analyse channels, categories and countries
5. Summarise insights and recommendations

## Key Findings
- T-Series has the most subscribers (245 million) and the most video views (228 billion).
- Entertainment and Music make up about 45% of channels.
- The United States (31.4%) and India (17.0%) account for almost half of channels.
- 2014 is the most common creation year (98 channels).
- Subscribers and video views are strongly correlated (0.83), but uploads and subscribers are not (0.09).

## How to Run
```bash
git clone https://github.com/YOUR-USERNAME/youtube-analytics.git
cd youtube-analytics
pip install -r requirements.txt
jupyter notebook Youtube_analytics.ipynb
```

## Limitations
The data covers only popular channels, so it does not represent all of YouTube.
