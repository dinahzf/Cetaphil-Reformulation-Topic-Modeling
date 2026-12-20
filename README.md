# Cetaphil Reformulation Review Analysis: Dynamic Topic Modeling with LDA & BERTopic

## Description
In August 2022, Cetaphil reformulated its Gentle Skin Cleanser, and customers voiced
mixed reactions on Female Daily, one of Indonesia's largest beauty review platforms.
This project follows how the themes in those reviews shifted month by month, from
November 2019 to May 2025, and compares two dynamic topic modeling approaches on how
reliably they capture that shift.

## Goal
- How did customer topics evolve before and after the reformulation?
- Did concerns about specific ingredients (e.g., SLS) change over time?
- Which model, Dynamic-LDA or Dynamic-BERTopic, tracks topic evolution more reliably?

## Dataset
- 7,097 Indonesian-language reviews of Cetaphil Gentle Skin Cleanser, scraped from Female Daily
- 67 monthly time slices (Nov 2019 – May 2025); monthly volume ranges from 2 to 347 reviews
- 86 non-Indonesian reviews removed via language detection
- Source: [Female Daily review](https://reviews.femaledaily.com/products/cleanser/facial-wash/cetaphil/gentle-skin-cleanser-5)

## Tools and Technique
- **Python (Selenium, Beautiful Soup):** scraping reviews from the Female Daily platform
- **langdetect, NLTK, Colloquial Indonesian Lexicon:** language filtering, stopword removal, slang normalization
- **Gensim (LdaSeqModel):** Dynamic-LDA, topics evolving across 67 time slices
- **BERTopic (Sentence-BERT, UMAP, HDBSCAN, c-TF-IDF):** Dynamic-BERTopic using multilingual embeddings
- **Dynamic Topic Quality (DTQ):** evaluates topic coherence, diversity, and stability over time
- **Kaggle Notebooks:** model training and scraping environments

## Key Insights
- **Dynamic-LDA found 8 stable topics** (DTQ = 0.4770); Dynamic-BERTopic found 3 less stable topics (DTQ = 0.2186).
- **SLS concern faded after reformulation:** "SLS" was among the top keywords of the ingredient topic through the August 2022 reformulation, then disappeared from it and was replaced by more general terms such as "clean", "product", and "Cetaphil". SLS mentions also became rare in the raw review text after the reformulation, for example none of the 183 reviews in November 2024 mentioned it.
- **Discussion moved toward suitability for sensitive skin** and cleanliness after the reformulation.
- **Model choice depends on the goal:** Dynamic-LDA suits long-term trend analysis; Dynamic-BERTopic reacts faster to short-term spikes but drops topics in months with few reviews.
- **Caveat:** topic modeling shows *what is discussed*, not sentiment, so this does not prove the reformulation improved the product's image.

## Project Files
- Slides
<img width="3880" height="3320" alt="Cetaphil-Review-Analysis-slides" src="https://github.com/user-attachments/assets/9b814160-7840-4cc4-8a94-1105ef933d29" />

- [Published paper (PDF)](https://ieeexplore.ieee.org/document/11689904)
- Code (Python notebooks):
  - [Web scraping](notebooks/Cetaphil-WebScraping.ipynb)
  - [Static & Dynamic LDA](notebooks/Cetaphil-StaticDynamicLDA.ipynb)
  - [Static & Dynamic BERTopic](notebooks/Cetaphil-StaticDynamicBERTopic.ipynb)
