# CocktailDB2: Dataset Construction and NER Modelling for Cocktail Recipes

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97-Transformers-FFD21E)
![spaCy](https://img.shields.io/badge/spaCy-NLP-09A3D5)
![Flair](https://img.shields.io/badge/Flair-NER-5C2D91)
![NLP](https://img.shields.io/badge/Domain-Computational%20Gastronomy-green)

## Overview

**CocktailDB2** is an enriched cocktail recipe dataset and a Named Entity Recognition (NER) research pipeline built for computational gastronomy and cocktail-domain NLP.

The project has two major parts:

1. **Dataset construction:** Web-scraped cocktail recipes from Difford's Guide, cleaned and normalised to build **CocktailDB2** — a combined dataset of **23,634 cocktail recipes** with richer metadata than the original CocktailDB.
2. **Phrase-level BIO annotation and NER modelling:** Extracted ingredient and instruction phrases were clustered and proportionally sampled to create **10,000 unique phrases for each task**, manually annotated with a BIO tagging scheme, converted into train/validation/test splits, and used to train and evaluate multiple NER architectures including BERT, RoBERTa, DeBERTa, DistilRoBERTa, and Flair.

This capstone project was carried out as part of the **M.Tech. (CSE) Capstone Project (MCP698)** at **Indraprastha Institute of Information Technology, Delhi (IIIT Delhi)** under the supervision of **Prof. Dr. Ganesh Bagler**.

---

## Dataset: CocktailDB2

CocktailDB2 was created by merging the original CocktailDB with recipes scraped from **Difford's Guide**. The scraped data was cleaned and standardised before integration:

- Unit standardisation of ingredient quantities to fluid ounces for newly scraped data
- Correction of HTML entities, special characters, and inconsistent capitalisation
- Normalisation of ingredient and instruction phrases using a `|` delimiter
- Extraction of additional cocktail metadata

### Dataset statistics

| Dataset | Recipes |
|---|---:|
| CocktailDB (Original) | 16,895 |
| Difford's Guide (Scraped) | 6,739 |
| **CocktailDB2 (Final)** | **23,634** |

CocktailDB2 adds **12 new metadata columns** over the original dataset, including `Image_Link`, `Preprocessing`, `How to make`, `Source_Rating`, `Alcohol_Content_Standard_Drink`, `Alcohol_Content_Per_Volume`, `Strength`, `Taste`, `Allergens`, `Hazardous Ingredients`, `Review`, and `History`.

The master dataset is available in both CSV and Excel formats:

- `Data/CocktailDB2_MasterSheet.csv`
- `Data/CocktailDB2_MasterSheet.xlsx`

---

## Phrase Annotation and BIO Labelling

The ingredient and instruction columns of CocktailDB2 were split into atomic phrases. Phrases were grouped into **six clusters** and sampled proportionally to each cluster's share of the data, yielding **10,000 unique ingredient phrases** and **10,000 unique instruction phrases** for manual annotation.

### BIO label schema

| Task | Entity labels |
|---|---|
| **Ingredients** | `QUANTITY`, `UNIT`, `INGREDIENT`, `STATE`, `SIZE`, `DRY/FRESH`, `TEMPERATURE`, `OTHER` |
| **Instructions** | `ACTION`, `QUANTITY`, `UNIT`, `INGREDIENT`, `TOOL`, `TEMPERATURE`, `STATE`, `SIZE`, `GARNISH` |

Each annotated dataset is split into **80% training / 10% validation / 10% test** (8,000 / 1,000 / 1,000 phrases) with a fixed random seed for reproducibility.

---

## Models and Results

NER models were trained on the annotated CocktailDB2 phrase datasets. The table below reports the **best validation token-level F1 score** recorded in each model's `training_history.csv`.

### Ingredient NER

| Model | Best Validation F1 |
|---|---:|
| RoBERTa (`roberta-base`) | **98.65%** |
| DeBERTa | 98.49% |
| DistilRoBERTa (`distilroberta-base`) | 98.43% |
| BERT (`bert-base-uncased`) | 98.38% |
| Flair + DeBERTa | 98.37% |
| spaCy Transformer | 98.10% |
| Stanford CRF NER | 97.77% |

### Instruction NER

| Model | Best Validation F1 |
|---|---:|
| Flair + DistilRoBERTa | **95.53%** |
| DeBERTa | 95.47% |
| DistilRoBERTa (`distilroberta-base`) | 95.34% |
| RoBERTa (`roberta-base`) | 95.18% |
| BERT (`bert-base-uncased`) | 95.14% |

Every model directory includes the training notebook, training history, prediction outputs, and a validation F1 curve.

### Benchmark reproduction context

In parallel with dataset construction, baseline NER approaches were reproduced on the original CocktailDB manually annotated split:

| Model | Reported F1 (Goel et al., 2024) | Reproduced F1 |
|---|---:|---:|
| CRF (Stanford NER) | 95.52% | 95.51% |
| BERT | 94.00% | 93.11% |

---

## End-to-End Workflow

```text
Difford's Guide (diffordsguide.com)
              ↓
     Web Scraping Pipeline
              ↓
      Data Cleaning & Normalisation
              ↓
       Merge with CocktailDB
              ↓
     CocktailDB2 (23,634 recipes)
              ↓
  Phrase Splitting, Clustering & Sampling
              ↓
 Manual BIO Annotation (Ingredients & Instructions)
              ↓
       Train / Validation / Test Splits
              ↓
       NER Model Training & Evaluation
              ↓
   Prediction Parsing & Entity Extraction
```

---

## Repository Structure

```text
CocktailDB2/
├── Data/
│   ├── CocktailDB2_MasterSheet.csv
│   └── CocktailDB2_MasterSheet.xlsx
├── Ingredients/
│   ├── sampled_10k_ingredient_without_duplicates_annotation.xlsx
│   └── NER/
│       ├── anno.xlsx
│       ├── Data/
│       │   ├── annotation_labelled.{csv,xlsx}
│       │   ├── BIO_annotated_data.{csv,xlsx}
│       │   └── Split Data/
│       │       ├── train_split.csv
│       │       ├── validation_split.csv
│       │       └── test_split.csv
│       ├── Notebooks/
│       │   ├── preprocessing_and_labelling.ipynb
│       │   ├── BIO_convertor.ipynb
│       │   ├── split_dataset.ipynb
│       │   └── ingredient_bio_parser.ipynb
│       └── NER_Models/
│           ├── BERT/
│           ├── DeBERTa/
│           ├── DistilRoberta/
│           ├── Flair/
│           ├── Roberta/
│           ├── spacy_transformer/
│           └── Stanford_NER/
└── Instructions/
    ├── sampled_10k_instruction_without_duplicates.xlsx
    └── NER/
        ├── anno.xlsx
        ├── Data/
        │   ├── annotation_labelled_instruction.{csv,xlsx}
        │   ├── BIO_annotated_instruction_data.csv
        │   └── Split Data/
        │       ├── train_split.csv
        │       ├── validation_split.csv
        │       └── test_split.csv
        ├── Notebooks/
        │   ├── preprocessing_and_labelling_instruction.ipynb
        │   ├── BIO_convertor_instruction.ipynb
        │   ├── split_dataset_instruction.ipynb
        │   └── instruction_bio_parser.ipynb
        └── NER_Models/
            ├── BERT/
            ├── DeBERTa/
            ├── DistilRoberta/
            ├── Flair/
            └── Roberta/
```

### Key notebooks

- **Preprocessing & labelling:** Prepare annotated phrases and align labels with tokens.
- **BIO convertor:** Convert phrase-level annotations into token-level BIO sequences.
- **Dataset splitter:** Create reproducible 80/10/10 train, validation, and test splits.
- **Model notebooks:** Fine-tune and evaluate NER models, saving predictions and F1 curves.
- **BIO parser:** Convert predicted BIO labels back into structured ingredient or instruction columns.

---

## Tech Stack

- **Languages & Environment:** Python, Jupyter Notebook / Google Colab
- **Data Processing:** pandas, NumPy, openpyxl
- **Transformers & NER:** Hugging Face Transformers, PyTorch, spaCy Transformer, Flair, Stanford NER (CRF)
- **Evaluation:** Token-level precision, recall, F1, and entity-wise metrics

---

## Running the Notebooks

1. Clone the repository.
2. Open the desired notebook in Jupyter or Google Colab.
3. Run the installation and import cells to set up the required libraries.
4. Update dataset paths if necessary (the notebooks may be configured for Colab or local paths).
5. Run the notebook to reproduce training, evaluation, and prediction artifacts.

---

## Author

**Piyush Kandwal**  
M.Tech. (CSE) — Roll No. **MT25076**  
Indraprastha Institute of Information Technology, Delhi (IIIT Delhi)

---

## References

1. Goel, V., Bagler, G., et al. (2024). *Deep Learning Based Named Entity Recognition Models for Recipes.* Proceedings of LREC-COLING 2024.
2. Devlin, J., Chang, M. W., Lee, K., & Toutanova, K. (2019). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* NAACL-HLT 2019.
3. Liu, Y., Ott, M., Goyal, N., et al. (2019). *RoBERTa: A Robustly Optimized BERT Pretraining Approach.* arXiv:1907.11692.
4. He, P., Liu, X., Gao, J., & Chen, W. (2021). *DeBERTa: Decoding-enhanced BERT with Disentangled Attention.* ICLR 2021.
5. Lafferty, J., McCallum, A., & Pereira, F. C. N. (2001). *Conditional Random Fields: Probabilistic Models for Segmenting and Labeling Sequence Data.* ICML 2001.
6. Wolf, T., Debut, L., Sanh, V., et al. (2020). *Transformers: State-of-the-Art Natural Language Processing.* EMNLP 2020.
7. Difford's Guide — https://www.diffordsguide.com/
8. CocktailDB — https://cosylab.iiitd.edu.in/cocktaildb/
