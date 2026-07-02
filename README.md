# Music Streaming Analytics — Web-Scraped Spotify Artist & Track Data

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AsserGharib1/SpotifyDataAnalysis/blob/main/spotify_artists_analysis.ipynb)
[![View on nbviewer](https://img.shields.io/badge/view%20full%20notebook-nbviewer-F37626?logo=jupyter&logoColor=white)](https://nbviewer.org/github/AsserGharib1/SpotifyDataAnalysis/blob/main/spotify_artists_analysis.ipynb)


Exploratory data analysis of top-streamed artists and tracks, built on live data **scraped and merged from multiple web sources** (kworb.net Spotify listener/stream tables) with `requests` + `BeautifulSoup`.

## Analyses

- Average Spotify streams per quarter across 14 years
- Total engagement per platform over time (Spotify vs YouTube and others)
- Explicit-content share among top-20 streamed tracks
- 2018 vs 2024 cross-platform engagement comparison
- Album vs single performance: Spotify streams vs YouTube views
- Artist deep-dives (Billie Eilish, Drake, Kendrick Lamar) and top-track lookups by year

## Sample visualizations

2018 vs 2024 cross-platform engagement:

![2018 vs 2024](figures/platform_2018_vs_2024.png)

Total engagement per platform over time:

![Engagement by year](figures/total_engagement_by_year.png)

Explicit share of top-20 tracks:

![Explicit share](figures/explicit_share_top20.png)

## Repository contents

- `spotify_artists_analysis.ipynb` — scraping, cleaning, merging, and all visualizations (outputs preserved).

## Running

```bash
pip install -r requirements.txt
jupyter notebook spotify_artists_analysis.ipynb
```

Note: analyses re-scrape live pages, so numbers will differ from the preserved outputs.
