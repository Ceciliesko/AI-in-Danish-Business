
# AI in Danish Business

**DSK822 – News and Market Sentiment Analytics**  
University of Southern Denmark (SDU), 2026  
Author: Cecilie Lindbom Skovbjerg

## Project Overview

This project examines the development of AI disclosures among large Danish companies from 2016 to 2026 using natural language processing (NLP) and econometric methods.

The project is conducted from the perspective of a Danish bank's credit risk team, which reviews thousands of annual reports each year and seeks to understand what textual information adds to traditional financial analysis.

The analysis distinguishes general AI mentions from disclosures of concrete AI use, examines differences across industries and investigates whether the development in disclosed AI adoption accelerates following the release of ChatGPT on 30 November 2022.

## Research Objectives

- Identify AI-related disclosures in Danish and English annual reports.
- Distinguish general AI mentions from concrete AI use.
- Examine the development of disclosed AI adoption over time and across industries.
- Investigate changes in the adoption trend following the release of ChatGPT.
- Examine whether companies with different levels of potential AI exposure exhibit different adoption patterns.
- Assess how NLP can support annual report screening within credit risk analysis.

## Data

The initial sample combines the 50 largest Danish companies measured by revenue and the 50 largest measured by total assets in 2016. After removing duplicates, the initial sample consists of 82 companies.

Following data collection and text preprocessing, the final corpus consists of:

| Description | Observations |
|---|---:|
| Initial company sample | 82 |
| Companies in the final corpus | 81 |
| Collected filings | 1,445 |
| Unique company-year observations before text extraction | 811 |
| Annual reports in the final corpus | 640 |
| Financial years | 2016–2026 |
| Extracted candidate passages | 2,590 |
| Manually labelled training passages | 300 |
| Separate manual validation passages | 100 |

Financial year 2026 is excluded from the econometric analysis due to incomplete coverage.

## Methodology

### 1. Data Collection and Preprocessing

Annual reports are collected using company registration numbers (CVR numbers) and converted into plain text through PDF and XHTML extraction.

Unicode normalisation (NFKC) and whitespace normalisation are applied to standardise the extracted text. Reports containing fewer than 100 extracted words are excluded.

### 2. Dictionary-Based Keyword Detection

A dictionary containing 22 Danish and English AI-related terms is used to identify potentially relevant passages.

Keyword matching is performed using case-insensitive regular expressions with word boundaries. For each match, 300 characters on either side are extracted to preserve the surrounding context.

After removing duplicate passages within each company-year, 2,590 passages remain for classification.

### 3. Supervised Text Classification

A pretrained multilingual DistilBERT model (`distilbert-base-multilingual-cased`) is fine-tuned using 300 manually labelled passages.

The passages are classified into three categories:

- False positive
- General AI mention
- Concrete AI use

The model is trained using the following parameters:

| Parameter | Value |
|---|---|
| Maximum sequence length | 256 tokens |
| Optimiser | AdamW |
| Learning rate | 3e-5 |
| Batch size | 16 |
| Training epochs | 5 |

Model performance is assessed using:

- Stratified 80/20 holdout validation for model selection
- Five-fold stratified grouped cross-validation
- A separate manually labelled validation sample of 100 passages
- Accuracy, precision, recall and F1-scores

The final classifier is trained on all 300 training passages. Original training annotations are retained when constructing the final classification dataset.

### 4. Descriptive Analysis

Passage-level classifications are aggregated into two binary company-year indicators:

- **AI mention:** The annual report contains at least one general AI mention or instance of concrete AI use.
- **AI adoption:** The annual report contains at least one instance of concrete AI use.

These indicators are used to examine historical developments and industry differences based on the DB25 industry classification.

### 5. Interrupted Time Series

An interrupted time series (ITS) model examines whether the release of ChatGPT is associated with a change in the level or trend of disclosed AI adoption.

The model includes company fixed effects and company-clustered standard errors.

The main estimation sample consists of 633 annual reports across 81 companies.

Two robustness checks are conducted:

- A balanced panel consisting of 28 companies and 280 annual reports.
- An alternative timing specification.

### 6. Text Embeddings and AI Exposure

Historical business descriptions are extracted from annual reports covering financial years up to and including 2021 and published before the release of ChatGPT.

A manual selection procedure identifies suitable business descriptions for 38 companies.

The multilingual sentence transformer model `paraphrase-multilingual-MiniLM-L12-v2` is used to generate embeddings of the business descriptions and an AI reference text.

Cosine similarity is used to construct a proxy for potential exposure to generative AI.

Companies are divided into three exposure groups:

| Exposure group | Companies |
|---|---:|
| Low exposure | 13 |
| Medium exposure | 12 |
| High exposure | 13 |

### 7. Event Study

An event study examines whether companies with high AI exposure experience a greater increase in disclosed AI adoption following the release of ChatGPT than companies with low exposure.

The estimation sample consists of 166 annual reports across 26 companies.

The model includes:

- Company fixed effects
- Financial year fixed effects
- Company-clustered standard errors
- Financial year 2021 as the reference period

Financial year 2022 is excluded as a transitional year.

## Main Findings

### Classification Performance

| Evaluation method | Accuracy | Macro F1-score |
|---|---:|---:|
| Grouped cross-validation | 86.3% | 0.762 |
| Separate manual validation | 82.0% | 0.746 |

The classifier performs well at identifying false positives but faces greater difficulty distinguishing general AI mentions from concrete AI use.

### Development in AI Disclosures

| Indicator | 2016 | 2025 |
|---|---:|---:|
| AI mentions | 8.2% | 55.3% |
| Disclosed AI adoption | 0.0% | 42.1% |

Across the complete corpus, 191 annual reports contain AI mentions, while 106 disclose concrete AI use.

Consulting and business services, manufacturing, and finance exhibit relatively high levels of disclosed AI adoption.

### Interrupted Time Series

The analysis identifies a statistically significant acceleration in disclosed AI adoption following the release of ChatGPT.

The estimated annual trend increases from approximately 2.2 percentage points before the release to 11.5 percentage points afterwards.

No statistically significant immediate level change is identified.

The estimated acceleration remains statistically significant across both robustness checks.

### Event Study

The event study does not provide statistically significant evidence that companies with high AI exposure experienced a greater increase in disclosed AI adoption than companies with low exposure.

Neither econometric approach establishes a causal effect of ChatGPT.

## Repository Structure

```text
AI-in-Danish-Business/
├── README.md
├── Exam.ipynb
├── requirements.txt
├── large_companies_metadata_2016.csv
├── large_annual_reports_corpus.zip
├── ai_manual_labels.csv
├── ai_validation_sample.csv
├── business_descriptions.csv
├── 52ee11f6-5601-4f0f-a0d8-fc30c72db2e5csv_en.csv
└── .gitignore
```

### File Descriptions

| File | Description |
|---|---|
| `Exam.ipynb` | Complete project analysis, including data processing, classification, validation, descriptive analysis and econometric models |
| `requirements.txt` | Python dependencies required to run the notebook |
| `large_companies_metadata_2016.csv` | Company metadata and initial company sample |
| `large_annual_reports_corpus.zip` | Compressed corpus of extracted annual report text |
| `ai_manual_labels.csv` | Manually labelled training passages |
| `ai_validation_sample.csv` | Separate manually labelled validation sample |
| `business_descriptions.csv` | Manually selected historical business descriptions |
| `52ee11f6-5601-4f0f-a0d8-fc30c72db2e5csv_en.csv` | Industry classification data |
| `.gitignore` | Files and directories excluded from version control |

## Installation and Reproduction

### Step 1: Download the Repository

The repository can be downloaded directly from GitHub by selecting **Code > Download ZIP**.

Alternatively, clone the repository using Git:

```bash
git clone https://github.com/Ceciliesko/AI-in-Danish-Business.git
cd AI-in-Danish-Business
```

### Step 2: Extract the Annual Report Corpus

Due to GitHub's browser upload size restrictions, the annual report corpus is provided as a compressed ZIP file.

Before running the notebook:

1. Locate `large_annual_reports_corpus.zip`.
2. Extract the ZIP file into the repository's root directory.
3. Ensure that the extracted file is named `large_annual_reports_corpus.json`.
4. Ensure that the JSON file is located in the same directory as `Exam.ipynb`.

The notebook reads the extracted JSON file rather than the compressed ZIP file.

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

Alternatively, on macOS or Linux:

```bash
source .venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Open the Notebook

```bash
jupyter notebook Exam.ipynb
```

Alternatively, the notebook can be opened in Visual Studio Code using the Python and Jupyter extensions.

### Step 6: Run the Analysis

Ensure that all required data files are located in the notebook's working directory.

The notebook contains the following stages:

1. Company sample construction and annual report collection.
2. Text extraction and preprocessing.
3. Dictionary-based keyword detection.
4. Manual annotation and supervised text classification.
5. Model performance evaluation.
6. Descriptive analysis.
7. Interrupted time series analysis.
8. Text embeddings and AI exposure measurement.
9. Event study analysis.

The repository includes previously collected data, manual annotations and selected business descriptions. These files should be retained to reproduce the original analysis.

The notebook contains both data collection and analysis procedures. When reproducing the analysis using the supplied files, use the relevant loading and analysis cells rather than unnecessarily repeating data collection or manual annotation.

An internet connection is required when downloading pretrained language models or retrieving data from external sources.

Model training may be computationally demanding, particularly when running on a CPU. Results may also vary slightly depending on the software environment and hardware.

## Practical Relevance for Credit Risk Analysis

Annual report text can provide information about companies' technological activities and strategic priorities that is not directly reflected in financial statements.

For a bank's credit risk team, the NLP approach can support:

- Automated screening of large volumes of annual reports.
- Identification of relevant AI-related disclosures.
- Comparisons between companies and industry peers.
- Monitoring of technological developments over time.
- Identification of companies requiring further investigation.

The extracted information should supplement rather than replace traditional credit assessments.

The analysis does not establish whether AI adoption improves financial performance, reduces default probabilities or affects creditworthiness.

## Limitations

- Annual reports measure disclosed rather than actual AI adoption.
- Dictionary-based keyword detection may overlook relevant passages.
- Classification errors may affect company-year adoption indicators.
- Text coverage varies across financial years.
- The sample is restricted to large Danish companies.
- The embedding-based exposure measure is an exploratory proxy rather than a direct measure of technological exposure.
- Manual selection of business descriptions may introduce selection bias.
- The event study is based on a relatively small sample.
- Neither econometric approach establishes a causal effect of ChatGPT.
- The analysis does not directly evaluate financial performance or credit risk.

## Data Sources and Resources

- [DSK822 Course Material](https://github.com/christianvedels/News_and_Market_Sentiment_Analytics)
- [Danish Business Authority – Annual Report Guidance](https://erhvervsstyrelsen.dk/vejledning-aarsrapporter)
- [Statistics Denmark – DB25 Industry Classification](https://www.dst.dk/da/Statistik/dokumentation/nomenklaturer/db)
- [OpenAI – Introducing ChatGPT](https://openai.com/index/chatgpt/)
- [Multilingual DistilBERT](https://huggingface.co/distilbert/distilbert-base-multilingual-cased)
- [Multilingual MiniLM](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2)
- [Scikit-learn Documentation](https://scikit-learn.org/)

A complete reference list in APA 7 format is provided in the accompanying exam report.

## Author

**Cecilie Lindbom Skovbjerg**  
MSc in Data Science  
University of Southern Denmark (SDU)

Prepared as an exam project for DSK822 – News and Market Sentiment Analytics, 2026.
