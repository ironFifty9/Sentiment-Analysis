# Cardtonic Twitter Sentiment Analysis

## Overview
This project analyzes customer sentiment towards Cardtonic, a Nigeria-based virtual dollar card and payment solution provider, using tweets collected from January 2020 to March 2025. By leveraging sentiment analysis techniques, the project uncovers customer perspectives and provides actionable insights for service improvements.

# Table of Contents

- Situation
- Task
- Action
- Result
- Technologies Used
- Future Work

# Situation
Cardtonic, a financial service provider in Nigeria, sought to understand customer feedback to refine its virtual dollar card and payment solutions. With Twitter (now X) serving as a key platform for customer opinions, analyzing tweets mentioning "cardtonic" offered a way to gauge public sentiment and identify areas for enhancement.

# Task
The goal was to perform sentiment analysis on tweets about Cardtonic to:

- Classify sentiments as positive, negative, or neutral.
- Identify recurring themes in customer feedback.
- Deliver recommendations to improve customer satisfaction and trust.

# Action/ Methodology

- **Data Collection**: Scraped tweets mentioning "cardtonic" from January 2020 to March 2025 using Apify.

- **Data Cleaning and Preprocessing**: Utilized pandas and NLTK to remove duplicates, irrelevant tweets (e.g., football predictions), and tweets from the official Cardtonic handle.

- **Sentiment Analysis**: Applied the pre-trained cardiffnlp/twitter-roberta-base-sentiment model from Hugging Face to classify tweet sentiments.

- **Exploratory Data Analysis**: Generated visualizations (e.g., word clouds, graphs) using matplotlib and seaborn to reveal sentiment trends and key themes.

- **Insight Extraction**: Analyzed results to derive actionable insights into customer perceptions.

# Result

- **Data Overview**: Analyzed 10,963 tweets from 5,042 unique users.
![Tweet Card](./visuals/tweet_card_visual.png)
- **Sentiment Distribution**: 53.9% neutral, 30.4% positive, 15.8% negative.
![Sentiment Distribution](./visuals/polarity_distribution.png)
- **Key Trends**: A tweet spike in August 2024 suggested a significant event or controversy.
![Monthly Tweets](./visuals/monthly_tweet_counts.png)
- **Negative Themes**: Included delayed transactions, scams, poor customer service, and app glitches.
- **Positive Themes**: Highlighted competitive rates, fast transactions, and reliability.
- **Recommendations**: Enhance transaction speed, improve customer support, address fraud claims, stabilize rates, and fix technical issues.

These findings offer Cardtonic a roadmap to address customer concerns and reinforce strengths.

# Technologies Used

**Data Scraping**: Apify
**Data Processing**: Pandas, NLTK
**Sentiment Analysis**: Hugging Face Transformers
**Visualization**: Matplotlib, Seaborn, WordCloud
**Programming**: Python

## How to Run
1. Clone the repo: `git clone https://github.com/ironFifty9/Sentiment-Analysis.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Run `notebooks/sentimentAnalysis.ipynb` in Jupyter Notebook.

## Future Work

- Implement real-time sentiment monitoring.
- Explore deeper thematic analysis using topic modeling.
- Correlate sentiment trends with specific events.
- Benchmark against competitors’ sentiment profiles.

## Contact
Built by Deji Felix. Connect with me on [LinkedIn](https://www.linkedin.com/in/deji-felix-0ab880258) or email iamerys11@gmail.com for questions or collabs!