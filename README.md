**🚀 Enterprise NLP Platform: AI-Powered Financial News Classification Engine**





An enterprise-grade, end-to-end Natural Language Processing (NLP) framework engineered for \*\*FlipItNews\*\* to automatically ingest, sanitize, and categorize unstructured global news publications at scale. By moving away from rigid script processing to a modular \*\*Strategy Design Pattern\*\*, this platform evaluates and routes diverse textual vectorization strategies against machine learning backends, achieving a \*\*98.2% peak production accuracy\*\*.





💡 Business Value & ROI

**Operational Scale:** Replaces slow manual content moderation, allowing the digital content platform to ingest and route thousands of incoming publications instantly. This minimizes manual data indexing and slashes content pipeline processing costs by an estimated .



**Dynamic Ads Matching:** Automatically aligns high-value marketing assets with specific text boundaries (e.g., placing stock options or equity portfolio ads exclusively within the Business segment), driving higher ad premium capture and optimized Click-Through Rates (CTR).



**Semantic Feed Optimization:** Real-time text sanitization filters linguistic noise, enabling the core user personalization engine to learn from high-signal topics, which directly boosts daily application user retention.

🏗️ System Architecture

The application layout relies on a decoupled, object-oriented approach. Splitting text normalization boundaries from mathematical matrix builders completely guarantees zero data leakage between the training datasets and hidden valuation parameters.


&#x20;             ┌───────────────────────────────┐

&#x20;             │     Raw News Ingestion        │

&#x20;             └───────────────┬───────────────┘

&#x20;                             │

&#x20;                             ▼

&#x20;          ┌─────────────────────────────────────┐

&#x20;          │   RealTimeTextEDAPipeline Engine    │

&#x20;          │ (Lowercase -> Symbol Strip -> Lemma) │

&#x20;          └───────────────┬───────────────┘

&#x20;                             │

&#x20;                             ▼

&#x20;          ┌─────────────────────────────────────┐

&#x20;          │    Feature Engineering Factory      │

&#x20;          │  \[TF-IDF]  │  \[BoW]  │  \[Word2Vec]  │

&#x20;          └───────────────┬───────────────┘

&#x20;                             │

&#x20;                             ▼

&#x20;          ┌─────────────────────────────────────┐

&#x20;          │     Model Training Backend Loop     │

&#x20;          │ (NaiveBayes, Random Forest, etc.)   │

&#x20;          └─────────────────────────────────────┘



```

**📊 Dataset Profile & Ingestion Analytics**

The engine ingests 2,225 target articles displaying an exceptionally balanced distribution across 5 core industrial boundaries:



Sports: 511 documents (22.97%) — Dense Ingestion



**Business:** 510 documents (22.92%) — Dense Ingestion



**Politics:** 417 documents (18.74%) — Optimal Coverage



**Technology:** 401 documents (18.02%) — Optimal Coverage



**Entertainment:** 386 documents (17.35%) — Baseline Satisfied



Because every single category represents a minimum baseline of 17% of the data environment, the pipeline is inherently protected against class-imbalance anomalies that typically introduce systematic bias into multi-class networks.


**⚙️ Feature Transformation Engines**

The platform supports three hot-swappable linguistic representation strategies:

**1. TF-IDF Optimization:** Dynamically penalizes words that appear across all documents while heavily favoring words unique to specific text instances. (Recommended: Production Default)

**2. Bag of Words (BoW):** Standard multi-dimensional absolute term-frequency count vectors.

**3. Word2Vec Continuous Embeddings:** Generates continuous dense vector coordinate mappings utilizing deep text window pooling averages to preserve spatial context.

**🏆 Production Performance Leaderboard**

Models were evaluated over completely isolated split profiles (75% Train / 25% Test validation setup) to test absolute generalization capability:

**🏆 Model Performance Rankings (75:25 Data Split)**

Evaluated over hidden verification partitions (X\_test shape: 557 rows; X\_train shape: 1,668 rows), the model backends rank as follows:

Random Forest + TF-IDF Vectorizer: 98.20% Accuracy (Precision: 0.98 / Recall: 0.98 / F1: 0.98) ── ► 🏆 Primary Production Target

Multinomial Naive Bayes + TF-IDF: 96.85% Accuracy (Precision: 0.97 / Recall: 0.97 / F1: 0.97) ── ► Alternate Lineup Backup

K-Nearest Neighbors (K=5): 92.58% Accuracy (Precision: 0.93 / Recall: 0.93 / F1: 0.93) ── ► Legacy Unit Baseline

Decision Tree Engine: 85.17% Accuracy (Precision: 0.85 / Recall: 0.85 / F1: 0.85) ── ► Under Performance Review

**❓ Project Questionnaire (Linguistic & Strategic FAQ)**

Q1. How many news articles are present in the dataset, and how are they balanced? Answer: The active production corpus contains exactly 2,225 independent news articles. The dataset displays an exceptionally healthy and balanced distribution across all target segments. Rather than suffering from a severe class imbalance—which typically skews predictive models—every single category holds a minimum baseline of 17% of the entire data pipeline space. 

Q2. Which category represents the largest portion of the news dataset? Answer: The Sports category contains the highest inventory volume, closely followed by Business. Together, these two key topics make up nearly 46% of the content platform's overall digital archive. 

Q3. How many articles belong specifically to the ‘Technology’ category? Answer: There are exactly 401 articles classified under the Technology label, providing an optimal volume of linguistic terms for training deep classification parameters. 

Q4. What are Stop Words, and why must they be removed during text preprocessing? Answer: Stop words are highly frequent tokens in a natural language (such as "the", "is", "at", "which", and "on") that primarily serve grammatical structure rules rather than conveying semantic topic signals. Why they are removed: If left unmanaged, these high frequency, low-signal words overwhelm the mathematical counts in structural vectors. Removing them filters out language noise, reduces processing overhead, and focuses the model on high-value keywords (like "inflation", "quarterly", "touchdown", or "processor"). 

Q5. What is the fundamental structural difference between Stemming and Lemmatization? Answer: * Stemming uses basic, rigid truncation rules to cut off the ends of words (e.g., stripping prefixes/suffixes like "-ing", "-ed", or "-s"). This often damages words, leaving non-real roots like chopping "companies" into "compani". Lemmatization uses complete dictionary databases and Part of-Speech context to analyze words. It transforms tokens back to their linguistically valid base dictionary forms (lemmas). For example, it cleanly maps "running", "ran", and "runs" back to the correct dictionary base word: "run". 

Q6. Between a Bag of Words (BoW) model and TF-IDF, which technique is superior and why? Answer: TF-IDF (Term Frequency-Inverse Document Frequency) is vastly more efficient and semantically capable than a raw Bag of Words strategy. The Reason: Bag of Words strictly counts how many times a word appears, which means long articles naturally get over weighted. TF-IDF applies an inverse-document frequency penalty. If a word appears everywhere across the entire database, its weight drops close to zero. If a word appears frequently only inside a specific article, its weight spikes. This gives classifiers far sharper mathematical boundary lines. 

Q7. What is the mathematically precise shape of the Train and Test datasets under a 75:25 configuration? Answer: Partitioning the 2,225 dataset rows using a 75% Train / 25% Test boundary matrix yields the following precise array architectures: X_train / y_train shape: (1,668, features) — representing the isolated training environment. X_test / y_test shape: (557, features) — representing the completely unseen test validation landscape. 

Q8. Which machine learning classifier emerged as the definitive best-performing configuration? Answer: The Random Forest classifier combined with the TF IDF vector space strategy achieved the highest overall metrics, peaking at a final system Accuracy of 98.2%. This configuration outperformed Multinomial Naive Bayes, Decision Trees, and K Nearest Neighbors, showing near-perfect generalization capabilities across all 5 distinct text classes
<img width="1195" height="1101" alt="image" src="https://github.com/user-attachments/assets/35a0eaec-c397-48cc-a983-d22d93fb95f1" />




\## 🚀 Quick Start \& Environment Deployment



\### 1. Clone the Ecosystem Workspace Location

```bash

git clone \[https://github.com/your-organization/financial-news-classifier.git](https://github.com/your-organization/financial-news-classifier.git)

cd financial-news-classifier



```



\### 2. Set Up Your Virtual Environment \& Dependencies



```bash

python -m venv venv

source venv/bin/activate  # On Windows terminal: `venv\\Scripts\\activate`

pip install -r requirements.txt



```



\### 3. Run the End-to-End Orchestrator Pipeline



To trigger the comprehensive run sequence (Structural EDA, Text Sanitization, Feature Vector Fit, Model Evaluation Loop, and Automated Report Export), execute the master entry script:





\## 🛠️ Dynamic Configuration Adjustments



Swapping feature mapping backends or editing processing ratios requires changing just a single value in your system settings object:



```python

from src.config import FeatureEngineeringConfig



\# Swap features to custom dense embeddings on the fly:

config = FeatureEngineeringConfig(

&#x20;   vectorization\_method="word2vec",  # Alternate accepted values: 'tfidf', 'bow'

&#x20;   embedding\_vector\_size=300,

&#x20;   test\_size=0.25,

&#x20;   random\_state=42

)





\---



\### 📂 Recommended Repository File Tree Layout

To ensure your project maps to standard repository patterns, structure your directory layout like this before committing:



```text

financial-news-classifier/

├── data/

│   └── flipitnews-data-new.csv   # Target dataset payload

├── notebooks/

│   └── model\_exploration.pdf   # Initial experimental drafts

├── src/                          # Core Package Architecture

│   │   

│   └── model\_exploration.ipynb

├── outputs/

│   └── reports/                  # Programmatic downloadable PDF audit reports

├── .gitignore                    # Excludes venv/, data/ logs, and cached .pkl files

└── README.md

```

