
<div align="center">

<img src="assets/hero-banner.png" width="100%" alt="Indian News Sentiment Atlas">

# INDIAN NEWS SENTIMENT ATLAS

### Mapping Sentiment Across India's News Landscape

**A Longitudinal Study of Regional Sentiment Patterns**

An NLP-based exploration of geographical, temporal and thematic patterns in Indian news headlines.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Sentiment_Analysis-168AAD?style=flat-square)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-Logistic_Regression-F7931E?style=flat-square)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?style=flat-square&logo=jupyter)

</div>

---

## Project Overview

Indian News Sentiment Atlas is a Natural Language Processing project designed to investigate sentiment patterns in Indian news headlines.

The project combines text preprocessing, lexicon-based sentiment analysis, machine learning, thematic classification and geographical entity detection.

It examines how positive, negative and neutral sentiment labels vary across:

- Publication years.
- News categories.
- Negative news themes.
- Indian state mentions.
- Geographical and temporal combinations.

The primary objective is to explore the relationship between news headline language, sentiment classification and geographical references.

## Research Objectives

- Examine the distribution of positive, negative and neutral sentiment.
- Investigate changes in news sentiment over different years.
- Identify recurring themes in negative news headlines.
- Compare sentiment across news categories.
- Detect Indian state mentions through geographical aliases.
- Identify states associated with relatively higher positive or negative headline sentiment.
- Examine state-wise sentiment patterns across years.
- Develop visual representations of geographical and temporal sentiment distributions.

## Dataset Information

The project uses the `india-news-headlines.csv` dataset.

### Dataset attributes

| Column | Data type | Description |
|---|---|---|
| `publish_date` | Date/integer | Publication date of the news headline |
| `headline_category` | Text | Category associated with the headline |
| `headline_text` | Text | Actual news headline |

### Data preprocessing

The notebook performs the following operations:

1. Loads the dataset using Pandas.
2. Inspects the dataset structure and columns.
3. Examines missing values.
4. Removes records without headline text.
5. Removes duplicate headline text.
6. Samples 50,000 records using `random_state=42`.
7. Processes the headline text for NLP analysis.

**Sampling note:** The 50,000-record sample is an analytical subset. Findings from this sample should not automatically be treated as exact statistics for the complete dataset.

## Technologies and Libraries

| Library | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Dataset loading, cleaning and manipulation |
| NumPy | Numerical operations |
| NLTK | Natural Language Processing |
| VADER | Lexicon-based sentiment analysis |
| Scikit-learn | TF-IDF feature extraction and machine learning |
| Matplotlib | Plotting and visualisation |
| Seaborn | Statistical visualisation |
| Jupyter Notebook | Interactive development and analysis |

### Important NLP components

**NLTK**

Used for text processing operations such as tokenisation, stopword removal and lemmatisation.

**VADER**

A lexicon and rule-based sentiment analyser that calculates sentiment polarity from text.

**TF-IDF**

Term Frequency–Inverse Document Frequency transforms textual data into numerical feature vectors.

**Logistic Regression**

A supervised machine learning algorithm used to predict sentiment labels from the TF-IDF representation.

---

## Analytical Workflow

```mermaid
flowchart TD
    A["Indian News Headlines Dataset"]
    B["Data Inspection and Cleaning"]
    C["Sampling"]
    D["Text Preprocessing"]
    E["VADER Sentiment Analysis"]
    F["TF-IDF Feature Extraction"]
    G["Logistic Regression"]
    H["Negative Theme Classification"]
    I["Temporal Analysis"]
    J["Category Analysis"]
    K["State Alias Detection"]
    L["State-Wise Sentiment Analysis"]
    M["Yearly Geographical Analysis"]
    N["Visualisation and Interpretation"]

    A --> B --> C --> D --> E
    E --> F --> G
    E --> H
    E --> I
    E --> J
    E --> K --> L --> M
    G --> N
    H --> N
    I --> N
    J --> N
    M --> N

    classDef source fill:#102b45,stroke:#55c2d0,color:#fff
    classDef process fill:#173b54,stroke:#398da5,color:#fff
    classDef analysis fill:#153c3b,stroke:#55b9a5,color:#fff
    classDef output fill:#263c56,stroke:#d5b66d,color:#fff

    class A source
    class B,C,D process
    class E,F,G,H,I,J,K,L,M analysis
    class N output
```

## Text Preprocessing

The headline text undergoes several preprocessing operations.

| Operation | Explanation |
|---|---|
| Lowercasing | Converts all characters to lowercase |
| Punctuation removal | Removes punctuation marks |
| Tokenisation | Splits sentences into individual words |
| Stopword removal | Removes frequently occurring words with limited analytical value |
| Lemmatization | Converts words into their base dictionary forms |

The processed text is stored in the `nlp_ready` column.

### Why preprocessing is important

News headlines contain different word forms, punctuation and commonly occurring words.

Preprocessing helps standardise the text before converting it into numerical features for machine learning.

However, removing words without considering context can also remove useful information, particularly negation terms.

---

## Sentiment Analysis Using VADER

VADER stands for **Valence Aware Dictionary and sEntiment Reasoner**.

It is a rule-based sentiment analysis tool designed to estimate the emotional polarity of text.

The notebook uses VADER to assign three sentiment labels:

| Label | Meaning |
|---|---|
| Positive | Headline receives a positive sentiment classification |
| Negative | Headline receives a negative sentiment classification |
| Neutral | Headline receives a neutral sentiment classification |

VADER considers lexical sentiment and certain linguistic features when calculating polarity.

### Limitations of VADER

- It may misinterpret context-specific news terminology.
- It can struggle with complex sentence structures.
- Sarcasm and irony are difficult to identify reliably.
- Negation can be interpreted incorrectly in complex expressions.
- A headline describing a serious event may not always contain strongly negative vocabulary.
- It does not establish whether an event is objectively positive or negative.

VADER output should therefore be treated as an automatically generated sentiment label, not verified ground truth.

---

## Machine Learning Classification

The project uses TF-IDF and Logistic Regression.

### TF-IDF feature extraction

TF-IDF converts textual data into numerical representations.

It considers:

- Term Frequency: how frequently a term occurs in a document.
- Inverse Document Frequency: how informative a term is across the collection of documents.

A simplified expression is:

\[
TFIDF(t,d)=TF(t,d)\times IDF(t)
\]

This allows the machine learning algorithm to work with numerical text features.

### Logistic Regression

Logistic Regression is used as a supervised classification algorithm.

The workflow is:

```text
Processed Headlines
       |
       v
TF-IDF Vectorisation
       |
       v
Numerical Feature Matrix
       |
       v
Logistic Regression
       |
       v
Predicted Sentiment Labels
```

### Model drawbacks

**Dependence on VADER labels**

The model learns to predict labels generated by VADER. It does not independently learn human-verified sentiment.

**Limited contextual understanding**

TF-IDF represents words statistically and does not fully understand their contextual meaning.

**Vocabulary dependency**

Words that are absent or uncommon in the training vocabulary may not be represented effectively.

**Class imbalance**

If one sentiment class dominates the training data, the classifier may favour that class.

**Overfitting**

The model may learn patterns specific to the sampled dataset rather than general linguistic patterns.

**Generalisation**

Performance on one dataset does not guarantee performance on headlines from other publishers, periods or domains.

**Evaluation limitation**

High accuracy or F1-score against VADER labels does not establish high accuracy against actual human interpretation.

### Recommended model evaluation

For a more complete evaluation, consider reporting:

- Accuracy.
- Precision.
- Recall.
- F1-score.
- Confusion matrix.
- Per-class performance.
- Class distribution.

A manually annotated test set is needed to assess independent sentiment quality.

---

## Negative News Classification

The notebook performs additional rule-based classification of negative headlines.

It identifies negative causes and assigns more detailed subcategories using keyword-based rules.

This provides an additional thematic dimension to the sentiment analysis.

### Limitations

- A keyword may have different meanings in different contexts.
- Multiple themes may occur in the same headline.
- Headlines may not contain the exact keywords defined in the rules.
- A rule-based system may assign a theme incorrectly.
- Theme frequencies depend on the completeness of the keyword lists.

These classifications should be treated as exploratory thematic labels.

---

## Geographical Analysis and State Aliases

A major part of this project is the identification of Indian states mentioned in news headlines.

State detection is performed by searching headline text for state names and their alternative representations.

These alternative representations are called **aliases**.

### What are state aliases?

A state can appear in news headlines in multiple forms:

- Full official name.
- Short abbreviation.
- Alternative spelling.
- Commonly used short name.
- City names associated with the state, where explicitly configured.

For example:

| Canonical state | Possible aliases |
|---|---|
| Uttar Pradesh | Uttar Pradesh, UP, U.P., Uttarpradesh |
| Maharashtra | Maharashtra, MH |
| Madhya Pradesh | Madhya Pradesh, MP, M.P. |
| Andhra Pradesh | Andhra Pradesh, AP, A.P. |
| West Bengal | West Bengal, WB |
| Tamil Nadu | Tamil Nadu, TN |

**Important:** This table illustrates possible aliases. The actual aliases recognised by the analysis are determined by the `state_aliases` dictionary in the notebook.

### Why aliases are necessary

Consider these example headlines:

```text
Government announces new policy in UP

Heavy rainfall affects several districts
of Uttar Pradesh

Development projects announced in Lucknow
```

A state detector that searches only for the full name `Uttar Pradesh` may miss the first and third headlines.

Aliases help detect additional references.

### City-to-state mapping

Cities may also be mapped to their corresponding states when the notebook explicitly includes them as aliases.

For example:

| City alias | Canonical state |
|---|---|
| Lucknow | Uttar Pradesh |
| Kanpur | Uttar Pradesh |
| Varanasi | Uttar Pradesh |
| Prayagraj | Uttar Pradesh |
| Agra | Uttar Pradesh |
| Noida | Uttar Pradesh |
| Ghaziabad | Uttar Pradesh |
| Meerut | Uttar Pradesh |
| Gorakhpur | Uttar Pradesh |
| Bareilly | Uttar Pradesh |
| Ayodhya | Uttar Pradesh |
| Mathura | Uttar Pradesh |

These mappings are useful for detecting geographical references that do not contain the state's full name.

However, city-based detection has an important limitation: a headline mentioning a city does not necessarily describe an event occurring within that city.

### Alias detection workflow

```text
News Headline
      |
      v
Text Normalisation
      |
      v
Search for State Aliases
      |
      v
Match State Name / Abbreviation / City
      |
      v
Map Match to Canonical State
      |
      v
Store Detected State
      |
      v
Associate with Sentiment Label
```

### Alias detection limitations

**Abbreviation ambiguity**

Short forms such as `UP`, `MP` and `AP` may have meanings unrelated to Indian states.

**City ambiguity**

A city name may occur in contexts that do not refer to a geographical event in that city.

**False positives**

Simple substring matching may detect a state name inside an unrelated word.

**Missed references**

A headline may refer to a location using an alias that is not present in the dictionary.

**Multiple state mentions**

A single headline can mention multiple states. It should not automatically be treated as a headline originating from every detected state.

**Boundary matching**

Word-boundary matching is important for abbreviations and short aliases to reduce accidental matches.

### Recommended improvement

Use a normalised alias dictionary, word-boundary matching and geographical entity recognition.

Each detected alias should be converted into a canonical state name before aggregation.

Repeated matches for the same state within one headline should be deduplicated.

---

## State-Wise Sentiment Analysis

After detecting state mentions, the notebook associates the detected states with the corresponding headline sentiment.

The analysis examines:

- Positive headline counts.
- Negative headline counts.
- Neutral headline counts.
- State-wise sentiment percentages.
- Frequently occurring negative themes.
- Frequently occurring positive themes, where available.

### State-wise interpretation

A state with a higher negative headline percentage has a greater proportion of negative labels among the analysed headlines mentioning that state.

It does not establish that the state has worse social conditions or that its population has a negative opinion.

The number of headlines associated with each state should always be considered alongside the percentage.

---

## Temporal and Geographical Analysis

The project extends state-wise sentiment analysis across publication years.

The year is extracted from the publication date, and the data is grouped by state, year and sentiment.

The sentiment percentage is calculated within each state-year group.

This makes it possible to compare changes in sentiment proportions across years.

### Negative sentiment heatmap

![State-Wise Negative Sentiment](assets/figures/state-negative-heatmap.png)

### Positive sentiment heatmap

![State-Wise Positive Sentiment](assets/figures/state-positive-heatmap.png)

### Important interpretation

A state-year group containing only a few headlines may produce an extreme percentage.

Therefore, percentages should be interpreted together with their underlying headline counts.

Missing state-year observations should not automatically be interpreted as zero sentiment.

---

## Visualisations

The notebook includes several analytical visualisations.

### Overall sentiment distribution

![Overall Sentiment Distribution](assets/figures/overall-sentiment.png)

### Yearly sentiment trends

![Yearly Sentiment Trends](assets/figures/yearly-sentiment-trends.png)

### Negative news themes

![Negative News Themes](assets/figures/negative-themes.png)

### Category-wise sentiment

![Category Sentiment Dashboard](assets/figures/category-sentiment.png)

### State-wise sentiment comparison

![State-Wise Sentiment Comparison](assets/figures/state-sentiment-comparison.png)

Export the corresponding original notebook figures into `assets/figures/` using the filenames above. These image paths are documentation placeholders until the files are added.

---

## Installation and Execution

### Prerequisites

Install the following before running the notebook:

- Python 3.9 or later.
- Jupyter Notebook or JupyterLab.
- pip package manager.
- The original `india-news-headlines.csv` dataset.

### Install dependencies

Open a terminal and execute:

```bash
pip install pandas numpy matplotlib seaborn nltk scikit-learn jupyter
```

### Download NLTK resources

Open a Python interpreter or execute the following in a notebook cell:

```python
import nltk

nltk.download("punkt")
nltk.download("punkt_tab")
nltk.download("stopwords")
nltk.download("wordnet")
nltk.download("omw-1.4")
nltk.download("vader_lexicon")
```

The exact tokenisation resources required can depend on the installed NLTK version and the functions used by the notebook.

### Dataset setup

Download the dataset and make sure the CSV is available at the path used by the notebook.

If the notebook uses:

```python
df = pd.read_csv("india-news-headlines.csv")
```

then place the CSV in the notebook's working directory.

Alternatively, update the path:

```python
df = pd.read_csv(
    "path/to/india-news-headlines.csv"
)
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook:

```text
a-longitudinal-study-of-regional-sentiment-pattern.ipynb
```

Execute the cells sequentially, starting from the dataset loading and preprocessing sections.

### Execution order

| Stage | Operation |
|---|---|
| 1 | Import libraries |
| 2 | Load the dataset |
| 3 | Inspect and clean the data |
| 4 | Create the sample |
| 5 | Preprocess headline text |
| 6 | Generate VADER sentiment labels |
| 7 | Perform TF-IDF and Logistic Regression |
| 8 | Analyse negative themes |
| 9 | Perform temporal analysis |
| 10 | Perform category analysis |
| 11 | Detect state aliases |
| 12 | Perform state-wise sentiment analysis |
| 13 | Generate yearly heatmaps |
| 14 | Interpret the results |

Run all cells in order because later analysis depends on variables created in earlier cells.

---

## Troubleshooting

| Error | Possible solution |
|---|---|
| `ModuleNotFoundError` | Install the missing package using pip |
| `FileNotFoundError` | Check the CSV path and notebook working directory |
| NLTK resource not found | Download the required NLTK resource |
| Empty state results | Check the alias dictionary and headline text |
| Uttar Pradesh not detected | Verify the Uttar Pradesh aliases and city mappings |
| Incorrect state matches | Improve alias boundaries and ambiguity handling |
| Empty heatmap | Check date conversion and state-year grouping |
| Unexpected percentages | Inspect group sizes and aggregation logic |
| Memory issues | Reduce sample size or process data in batches |

---

## Limitations of the Overall Study

The project has several limitations that affect the interpretation of its results.

| Area | Drawback |
|---|---|
| Dataset coverage | The available headlines may not represent every Indian news source. |
| Sampling | Results may vary from the full dataset. |
| Sentiment | VADER does not fully understand news context. |
| Classification | The model reproduces automatically generated labels. |
| Text representation | TF-IDF does not capture deep semantic relationships. |
| Negative themes | Keyword-based rules may produce classification errors. |
| Geographical detection | State mentions do not prove event location. |
| Alias matching | Ambiguous abbreviations and city names can cause false positives. |
| Temporal analysis | Publication trends do not establish causal relationships. |
| Small groups | Percentages can be unstable with limited observations. |

## Future Improvements

- Human-annotated sentiment validation.
- Transformer-based contextual sentiment classification.
- Improved geographical entity recognition.
- More comprehensive state and city alias dictionaries.
- Alias disambiguation using context.
- Multi-label negative-theme classification.
- Better handling of multiple state mentions.
- Minimum sample thresholds for state-year comparisons.
- Statistical significance testing.
- Interactive geographical and temporal dashboards.

---

<div align="center">

## INDIAN NEWS SENTIMENT ATLAS

*Understanding the language of news. Exploring the geography of sentiment.*

</div>

