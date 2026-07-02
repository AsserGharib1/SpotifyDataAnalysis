# Music Streaming Analytics — Web-Scraped Spotify & Cross-Platform Data

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AsserGharib1/SpotifyDataAnalysis/blob/main/spotify_artists_analysis.ipynb)
[![View on nbviewer](https://img.shields.io/badge/view%20full%20notebook-nbviewer-F37626?logo=jupyter&logoColor=white)](https://nbviewer.org/github/AsserGharib1/SpotifyDataAnalysis/blob/main/spotify_artists_analysis.ipynb)

Exploratory analysis of top-streamed artists and tracks built on **live data scraped from the web** (kworb.net Spotify tables) with `requests` + `BeautifulSoup`, merged with a cross-platform track dataset, and interrogated through a set of concrete questions.

## Questions answered (selection)

- **Which quarter drives streams?** Highest quarterly contribution of the last 14 years: **Q1 2012** (quarterly-averages chart in the notebook).
- **Which platform has the most total engagement?** **TikTok views lead** across release years, ahead of Spotify streams and YouTube views; Apple/Pandora/Shazam trail far behind.
- **When was the cross-platform peak?** Every platform peaked on tracks released in **2018**.
- Explicit vs non-explicit performance in the top-20; album vs single distribution (Spotify vs YouTube); artist release patterns (Drake, Kendrick Lamar, Billie Eilish); top track per year (2000 vs 2020) and more.

## Sample visualizations

![2018 vs 2024](figures/platform_2018_vs_2024.png)

![Engagement by year](figures/total_engagement_by_year.png)

![Explicit share](figures/explicit_share_top20.png)

## Method

Scraping (multiple kworb pages) → cleaning/type coercion → merge on artist → aggregation and statistical comparison → visualization (histograms, line plots, pie charts, scatter plots).

```bash
pip install -r requirements.txt
jupyter notebook spotify_artists_analysis.ipynb
```
Note: re-running re-scrapes live pages, so current numbers will differ from the preserved outputs.
