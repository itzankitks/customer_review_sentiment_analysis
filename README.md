# Customer Reviews Sentiment Analysis

This project analyzes customer reviews using Natural Language Processing (NLP) techniques to determine sentiment (positive, negative, neutral). It implements two models for sentiment analysis:

- **VADER**: A rule-based sentiment analysis tool optimized for social media texts.
- **RoBERTa**: A transformer-based model for more advanced sentiment classification.

## Features

- Preprocessing of raw review text
- Sentiment prediction using VADER and RoBERTa
- Comparison of model performance
- Visualization of sentiment distribution

## Installation

- I currently have Python 3.13.4

```bash
git clone https://github.com/itzankitks/review_analysis.git
cd review_analysis
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

1. Download the dataset foler from - `https://drive.google.com/drive/folders/1y_WU0-dSXE_nXk72ywt1K-A3QVCrAWLB?usp=sharing`
2. Place customer reviews .csv file in `Reviews/Reviews.csv`.
3. Open the .ipynb notebook and choose a kernel from top right.
4. Execute each cell one by one.

## Requirements

- Python 3.13.4
- pandas
- numpy
- nltk
- transformers
- matplotlib
- torch
- tqdm

## Model Details

- **VADER**: Fast, suitable for short texts.
- **RoBERTa**: Deep learning model, better for nuanced sentiment.
