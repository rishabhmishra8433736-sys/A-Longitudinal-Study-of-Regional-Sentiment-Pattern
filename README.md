
<div align="center">

<img src="assets/hero-banner.png" alt="Indian News Sentiment Atlas — mapping sentiment across India's news landscape" width="100%">

</div>

<div align="center">

**A longitudinal exploration of geographical, temporal and thematic patterns in Indian news headlines using Natural Language Processing.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Sentiment%20Analysis-168AAD?style=flat-square)
![Scikit--learn](https://img.shields.io/badge/ML-Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

</div>

---

## Project Overview

Indian News Sentiment Atlas explores sentiment patterns in Indian news headlines. It combines text preprocessing, lexicon-based sentiment labelling, machine-learning classification, thematic grouping and state-mention analysis to examine how headline sentiment varies across categories, years and geographical references.

The project is exploratory: it studies sentiment expressed in headline text, not public opinion or the real-world condition of a state.

## Research Questions

- How are positive, negative and neutral labels distributed across the analysed headlines?
- How does the sentiment distribution change over publication years?
- What recurring themes appear among headlines labelled negative?
- How does sentiment vary across headline categories?
- Which Indian states are mentioned, and what sentiment labels are associated with those mentions?
- How do state-mention sentiment proportions vary across years?

## Dataset

The notebook uses `india-news-headlines.csv` with these fields:

| Field | Description |
|---|---|
| `publish_date` | Publication date of the headline |
| `headline_category` | News category |
| `headline_text` | Headline text |

The notebook removes rows with missing headline text and duplicate headline text, then samples 50,000 records using `random_state=42`.

The dataset itself is not included here. Obtain it from its original source and place it where the notebook expects it.

## Analytical Pipeline

```mermaid
flowchart TD
    A[Indian News Headlines] --> B[Data Inspection]
    B --> C[Missing Values and Duplicate Handling]
    C --> D[50,000-Row Sample]
    D --> E[Text Preprocessing]

    E --> E1[Lowercase and Punctuation Removal]
    E1 --> E2[Tokenisation and Stopword Removal]
    E2 --> E3[Lemmatization]

    E3 --> F[VADER Sentiment Labels]

    F --> G[TF-IDF Features]
    G --> H[Logistic Regression]

    F --> I[Negative Theme Classification]
    F --> J[Temporal Analysis]
    F --> K[Category Analysis]
    F --> L[State Mention Detection]

    L --> M[State and Year Sentiment Analysis]

    H --> N[Visual Analysis]
    I --> N
    J --> N
    K --> N
    M --> N

    classDef input fill:#102b45,stroke:#55c2d0,color:#ffffff
    classDef process fill:#173b54,stroke:#398da5,color:#ffffff
    classDef analysis fill:#153c3b,stroke:#55b9a5,color:#ffffff
    classDef output fill:#263c56,stroke:#d5b66d,color:#ffffff

    class A input
    class B,C,D,E,E1,E2,E3 process
    class F,G,H,I,J,K,L,M analysis
    class N output
```

## Text Processing and Sentiment

The notebook lowercases headlines, removes punctuation, tokenises the text, removes English stopwords and applies WordNet lemmatisation.

The processed text is stored in `nlp_ready`.

VADER assigns positive, negative or neutral labels. TF-IDF converts the processed text into numerical features, and Logistic Regression is trained to predict the VADER-generated labels.

> **Important evaluation note:** Because VADER supplies the target labels, the classifier is learning to reproduce VADER. Its scores measure agreement with those generated labels; they do not establish independent accuracy against human-annotated sentiment.

## Analysis and Visualisations

The notebook includes overall sentiment distribution, yearly sentiment trends, negative-theme analysis, category-level analysis and state-mention analysis.

### Overall Sentiment Distribution

<!-- Add the original notebook plot here -->

![Overall Sentiment Distribution](assets/figures/overall-sentiment.png)

### Yearly Sentiment Trends

<!-- Add the original notebook plot here -->

![Yearly Sentiment Trends](assets/figures/yearly-sentiment-trends.png)

### Negative News Themes

<!-- Add the original notebook plot here -->

![Negative News Themes](assets/figures/negative-themes.png)

### Category-Level Sentiment

<!-- Add the original notebook dashboard here -->

![Category Sentiment Dashboard](assets/figures/category-sentiment.png)

### State-Wise Analysis

<!-- Add the original state mention and sentiment plots here -->

![State-Wise Sentiment Analysis](assets/figures/state-sentiment-comparison.png)

### State-Wise Sentiment Across Years

<!-- Add the original positive and negative heatmaps here -->

![State-Wise Negative Sentiment](assets/figures/state-negative-heatmap.png)

![State-Wise Positive Sentiment](assets/figures/state-positive-heatmap.png)

These figures should be exported from the original notebook. Do not replace them with illustrative charts containing invented values.

## Methodological Limitations

| Component | Limitation to Consider |
|---|---|
| VADER | A lexicon-based method can miss context, sarcasm, domain-specific usage and complex negation. |
| TF-IDF | Represents weighted terms but does not fully capture contextual meaning. |
| Logistic Regression | Learns VADER-generated labels rather than independently verified sentiment. |
| Negative-theme rules | Keyword rules can misclassify headlines or miss themes expressed in different wording. |
| State detection | A state name in a headline is a mention, not proof that the event occurred there or that the news originated there. |
| City aliases | City names can be ambiguous and may create false state matches. |
| Duplicate removal | Identical headline text published in different contexts may be removed. |
| Sampling | A 50,000-row sample may not preserve every pattern in the full dataset. |
| Small state-year groups | Percentages based on few headlines can be unstable; counts should be shown alongside proportions. |

### Interpretation and Responsible Use

Interpret the outputs as patterns in the analysed headline text.

They should not be treated as direct measures of public opinion, state performance or social conditions.

## Run the Notebook

Install the main dependencies:

```bash
pip install pandas numpy matplotlib seaborn nltk scikit-learn jupyter
```

Download the dataset from its original source, place it at the path used by the notebook, then start Jupyter:

```bash
jupyter notebook
```

Run the notebook cells in order.

NLTK resources may need to be downloaded when first running the preprocessing steps, depending on the local environment.

## Future Improvements

- Validate sentiment against a human-annotated sample.
- Compare VADER with contextual transformer-based models.
- Improve geographical entity recognition and state/city disambiguation.
- Evaluate negative-theme labels with manually reviewed examples.
- Apply minimum-count thresholds to state-year comparisons.
- Report counts and uncertainty alongside percentages.
- Build an interactive dashboard for temporal and geographical exploration.

---

<div align="center">

**INDIAN NEWS SENTIMENT ATLAS**

*Understanding the language of news. Exploring the geography of sentiment.*

</div>

