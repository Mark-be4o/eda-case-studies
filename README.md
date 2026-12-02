# EDA Case Studies

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-EDA-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-visualisation-3F4F75?logo=plotly&logoColor=white)

Four end-to-end exploratory data analysis projects on public Kaggle datasets: cleaning messy data, engineering features, computing KPIs and turning the findings into clear conclusions.

## Case studies

| Notebook | Dataset | Size | What it covers |
|---|---|---|---|
| `cafe_sales_analysis.ipynb` | [Cafe Sales (dirty data)](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training) | 10,000 transactions | Cleaning placeholder values and missing data, revenue and popularity KPIs, payment mix |
| `spotify_track_analysis.ipynb` | [Spotify Tracks](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset) | 114,000 listings, 114 genres | Merging duplicate listings across genres, audio-feature correlations, popularity analysis |
| `hotel_booking_demand_analysis.ipynb` | [Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) | 119,390 bookings | Cancellations, seasonality, guest origin, booking channels, pricing |
| `student_burnout_prediction.ipynb` | [AI Impact on Students](https://www.kaggle.com/datasets/laveshjadon/ai-impact-on-students) | 50,000 students | EDA plus an SVM pipeline predicting burnout risk |

## Key findings

**Cafe sales**
- Salad earns the most revenue (15,600), ahead of Sandwich (12,296) and Smoothie (12,132). Item popularity is almost flat: the top five items differ by only a few dozen purchases.
- Payment method is unknown for 31.8% of transactions.

**Spotify tracks**
- Audio features barely explain popularity: no feature correlates above 0.13 in absolute value.
- Energy, loudness and acousticness are tightly linked (energy and loudness 0.76, energy and acousticness -0.73).
- 24,259 of the 114,000 rows are repeat listings of a track under multiple genres.

**Hotel bookings**
- 37.0% of bookings are canceled, and the City Hotel (41.7%) cancels far more than the Resort Hotel (27.8%).
- July and August are the busiest months, Portugal supplies 40.7% of bookings, and online travel agents are the largest channel (47.3%).
- 26.8% of rows are exact duplicates and were kept, since the data has no booking ID.

**Student burnout**
- An RBF-kernel SVM reaches 0.527 accuracy on 10,000 test students versus a 0.42 majority-class baseline, so the features carry only modest signal.
- Weekly GenAI hours and perceived AI dependency are strongly correlated (0.67).

## Tech stack

pandas, NumPy, Matplotlib, seaborn, Plotly, scikit-learn, kagglehub

## Project structure

```
eda-case-studies/
├── cafe_sales_analysis.ipynb
├── spotify_track_analysis.ipynb
├── hotel_booking_demand_analysis.ipynb
├── student_burnout_prediction.ipynb
├── requirements.txt
└── README.md
```

## Getting started

```bash
git clone https://github.com/Mark-be4o/eda-case-studies.git
cd eda-case-studies
pip install -r requirements.txt
jupyter notebook
```

The notebooks download their data with `kagglehub`, which needs a free Kaggle account and API credentials. The datasets themselves are not included in this repo.

## Author

Mark Ayman · [GitHub](https://github.com/Mark-be4o)
