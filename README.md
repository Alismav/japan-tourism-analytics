# Japan Tourism Analytics

## Project Overview

An interactive Power BI dashboard developed for a university Artificial Intelligence course. The project analyzes international tourism in Japan, visitor spending, market distribution, and news sentiment.

## Dashboard Pages

1. **Tourism Overview** — international visitor trends, annual growth, visitor spending, and anomaly detection.
2. **Market Analysis** — visitor distribution by country, market shares, rankings, and AI Decomposition Tree.
3. **News Sentiment** — monthly sentiment trends, sentiment distribution, and interactive news monitoring.

## Data Sources

- Japan National Tourism Organization (JNTO)
- Japan Tourism Agency (JTA)
- Google News RSS

## Technologies

- Microsoft Power BI
- Power Query and M Language
- DAX
- Python
- Pandas
- VADER Sentiment Analysis
- Google Colab
- Git and GitHub

## Key Findings

- Japan received approximately 42.68 million international visitors in 2025.
- Annual visitor growth reached 15.8% in 2025.
- Average spending per visitor reached approximately 209,623 JPY.
- South Korea, China, and Taiwan were the three largest visitor markets.
- 1,155 news headlines were collected, with 744 retained after keyword-based filtering.
- Positive news accounted for 33.74%, neutral news for 44.62%, and negative news for 21.64%.

## AI Integration

- Power BI Anomaly Detection
- Power BI AI Decomposition Tree
- VADER sentiment classification
- AI-assisted data preparation, DAX development, debugging, and dashboard design

## Limitations

Keyword-based filtering does not guarantee complete news relevance. VADER may misinterpret contextual meaning and mixed sentiment. News sentiment from 2026 is analyzed separately from historical tourism statistics for 2019–2025.

## How to Run

1. Clone or download this repository.
2. Open `Japan Tourism Analytics.pbip` using Power BI Desktop.
3. Update the CSV source paths in Power Query to match your local project folder.
4. Refresh the data.
5. Explore the three interactive dashboard pages.

## Project Files

- Power BI Project and Semantic Model
- Tourism and news CSV datasets
- Python sentiment analysis notebook
- AI-use log
- Before and After dashboard screenshots

## Academic Purpose

This project was developed for educational and research purposes.
