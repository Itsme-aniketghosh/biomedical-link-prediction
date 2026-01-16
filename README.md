# Biomedical Knowledge Graph Link Prediction with Multi-Hop Reasoning

A comparative study of link prediction methods on the BioRED biomedical knowledge graph, combining classical machine learning with explainable multi-hop reasoning to discover hidden relationships in biomedical literature.

**Authors:** Aniket Ghosh & Jeena Shrestha (Northeastern University)

---

## Course Information

This project was completed as part of **CS 5100: Foundations of Artificial Intelligence** during my first semester at Northeastern University.

**Instructor:** [Professor Amir Tahmasebi](https://www.linkedin.com/in/amirtahmasebi/)

> ⚠️ **Note:** This is an academic course project and has not been published in any conference or journal. Please treat it as educational work.

---

## Why This Project Matters

### The Problem

Biomedical knowledge is scattered across millions of research publications. Manually discovering relationships between drugs, diseases, genes, and other biological entities is slow, expensive, and often incomplete. Even the most well-curated biomedical knowledge graphs capture only a fraction of the true relationships that exist in biology.

Consider this: a researcher trying to find whether a particular gene variant might be linked to a disease would need to read through thousands of papers, each potentially containing a small piece of the puzzle. What if we could automate this discovery?

### Why Knowledge Graphs?

Knowledge graphs represent biomedical entities (genes, diseases, drugs, proteins) as nodes and their relationships as edges. This structure enables us to ask powerful questions like "What genes are associated with this disease?" or "Which drugs interact with this protein?" But here's the catch: these graphs are inherently incomplete.

### The Interpretability Challenge

Most existing methods for predicting missing links in knowledge graphs rely on "black-box" deep learning models. They might predict that Drug X could treat Disease Y, but they can't explain *why*. In biomedicine, this lack of transparency is a serious problem. Researchers need to understand the reasoning behind predictions to design experiments, validate hypotheses, and build trust in AI-assisted discovery.

### Our Approach

This project tackles both challenges by:

1. **Comparing methods systematically** — We evaluate whether sophisticated deep learning embeddings actually outperform simpler, interpretable approaches on real biomedical data.

2. **Prioritizing explainability** — We implement multi-hop reasoning that traces paths through the knowledge graph, showing *how* predicted entities are connected through intermediate biological concepts.

---

## What We Found

### The Surprising Result

**Simple beats complex.** Classical machine learning models using hand-crafted graph features dramatically outperformed state-of-the-art knowledge graph embedding models:

| Model | ROC-AUC | Average Precision | Type |
|-------|---------|-------------------|------|
| Random Forest | **0.94** | **0.95** | Classical ML |
| Gradient Boosting | 0.93 | 0.94 | Classical ML |
| MLP | 0.93 | 0.93 | Classical ML |
| Logistic Regression | 0.93 | 0.93 | Classical ML |
| ComplEx | 0.71 | 0.76 | KG Embedding |
| RotatE | 0.70 | 0.74 | KG Embedding |
| TransE | 0.61 | 0.63 | KG Embedding |

### Why Does This Happen?

The BioRED graph is relatively sparse (density of 0.0004), which makes it difficult for embedding models to learn meaningful representations. In contrast, structural features like preferential attachment ("popular nodes tend to connect to other popular nodes") and PageRank ("important nodes tend to link together") capture fundamental patterns that work even with limited data.

### What Drives Predictions?

Feature importance analysis revealed the key predictors:

- **Preferential Attachment (32.5%)** — High-degree nodes are more likely to form new connections
- **PageRank Features (41.2% combined)** — Centrality in the graph strongly predicts new links
- **Neighborhood Overlap (26.3%)** — Nodes with shared neighbors tend to connect

### Explainable Predictions

For every high-confidence prediction, our system generates human-readable explanations. For example, when predicting a link between the gene FGFR4 and the variant rs1695, it identifies paths through intermediate entities:

```
FGFR4 ←[Bind]← FGF basic →[Association]→ cancer →[Association]→ thymidylate synthase 
                                                  →[Association]→ rectal cancers ←[Association]← rs1695
```

This reveals that both entities are connected through cancer-related pathways, providing biological context for the prediction.

---

## Dataset: BioRED

We use the BioRED corpus, a publicly available benchmark consisting of 600 PubMed abstracts with expert annotations.

| Statistic | Value |
|-----------|-------|
| Unique Entities | 3,783 |
| Relation Types | 8 |
| Unique Triples | 6,243 |
| Training Triples | 5,931 |
| Hidden Test Triples | 312 (5%) |

**Entity Types:**
- GeneOrGeneProduct
- DiseaseOrPhenotypicFeature  
- ChemicalEntity
- SequenceVariant
- CellLine
- OrganismTaxon

**Relation Types:**
- Association
- Positive_Correlation
- Negative_Correlation
- Bind
- Drug_Interaction
- Cotreatment
- Comparison
- Conversion

---

## Installation

### Requirements

- Python 3.9–3.13 (earlier versions not tested)
- CPU-only environment (no GPU required)

### Install Dependencies

```bash
pip install numpy pandas matplotlib scikit-learn torch tqdm joblib \
            datasets==2.21.0 jupyter bioc ipykernel networkx==3.2.1
```

---

## Project Structure

```
├── ComparativeAnalysis.ipynb    # Main training and evaluation notebook
├── demo.ipynb                   # Link prediction and explanation demo
├── biored_graph_artifacts.pkl   # Saved graph objects and metadata
├── best_random_forest_biored.pkl # Trained Random Forest model
├── Final_Report_team_107.pdf    # Full research report
└── README.md                    # This file
```

---

## How to Run

### Step 1: Build the Knowledge Graph and Train Models

Run `ComparativeAnalysis.ipynb` first. This notebook:

1. Loads the BioRED dataset from HuggingFace
2. Constructs a directed knowledge graph with typed nodes and edges
3. Computes structural features (degree, centrality, PageRank, etc.)
4. Trains and evaluates classical ML models (Random Forest, Gradient Boosting, MLP, Logistic Regression)
5. Trains and evaluates KG embedding models (TransE, RotatE, ComplEx)
6. Saves artifacts for downstream use

```bash
jupyter notebook ComparativeAnalysis.ipynb
```

### Step 2: Predict New Links and Generate Explanations

Run `demo.ipynb` after training. This notebook:

1. Loads saved graph artifacts and the trained Random Forest model
2. Scores candidate non-edges to predict new links
3. Generates multi-hop explanations (up to 5 hops)
4. Identifies key intermediate entities across explanation paths
5. Summarizes predictions by entity-type pairs

```bash
jupyter notebook demo.ipynb
```

---

## Notebook Walkthrough

### ComparativeAnalysis.ipynb

| Section | Cells | Description |
|---------|-------|-------------|
| Data Loading | 1–2 | Import libraries, load BioRED via HuggingFace |
| Graph Construction | 3–7 | Build knowledge graph with normalized entities |
| Train/Test Split | 8–10 | Hide 5% of triples, compute graph statistics |
| Feature Engineering | 11–12 | Node-level and edge-level structural features |
| Classical Models | 13 | Train and evaluate ML classifiers |
| KG Embeddings | 14–18 | Train TransE, RotatE, ComplEx |
| Analysis | 19–22 | Compare results, analyze feature importance |
| Save Artifacts | 23 | Export model and graph for demo |

### demo.ipynb

| Section | Cells | Description |
|---------|-------|-------------|
| Setup | 1–3 | Load artifacts, define feature computation |
| Link Prediction | 4 | Score candidate pairs, select top predictions |
| Multi-Hop Reasoning | 5–6 | Generate path-based explanations |
| Analysis | 7–10 | Visualize predictions by entity type |

---

## Methods Overview

### Classical ML Pipeline

1. **Feature Engineering:** For each candidate edge (u, v), compute:
   - Common neighbors
   - Jaccard coefficient
   - Adamic-Adar index
   - Preferential attachment
   - PageRank sum and product

2. **Training:** Positive examples = existing edges; Negative examples = sampled non-edges

3. **Evaluation:** 80/20 train/test split with ROC-AUC and Average Precision

### Knowledge Graph Embeddings

1. **Entity/Relation Mapping:** Convert to integer IDs

2. **Models Implemented:**
   - **TransE:** Relations as translations in embedding space
   - **RotatE:** Relations as rotations in complex space
   - **ComplEx:** Complex-valued embeddings with Hermitian dot product

3. **Training:** Adam optimizer, batch size 256, 10 epochs, negative sampling

### Multi-Hop Reasoning

For each predicted link (source → target):

1. Search for paths up to 5 hops in the graph
2. Extract all intermediate entities along discovered paths
3. Rank intermediates by frequency across paths
4. Present paths and key connectors as explanations

---

## Key Insights

### When Simple Models Win

On sparse, heterogeneous biomedical graphs:

- **Structural features capture fundamental connectivity patterns** that persist even with limited training data
- **KG embeddings struggle** to learn expressive representations without dense neighborhoods
- **Interpretability comes "for free"** with feature-based models—you can inspect which features drove each prediction

### Practical Implications

For biomedical knowledge discovery:

- Start with simple, interpretable baselines before reaching for deep learning
- Feature importance analysis reveals which structural patterns matter most
- Multi-hop reasoning provides biologically meaningful explanations that domain experts can validate

### Limitations

- Results are specific to BioRED; may not generalize to larger, denser graphs
- Negative sampling is random; more sophisticated strategies might improve embedding performance
- Predictions require expert validation for biological relevance

---

## Reproducibility Note

We include pre-trained model artifacts (`.pkl` files) from a specific training run. Loading these directly reproduces the reported results.

However, re-running the notebooks from scratch involves random sampling (train/test splits, negative examples, candidate pairs), so exact numbers will vary between runs.

---

## Future Directions

1. **Scale to larger graphs** — Test on Hetionet, SPOKE, or other comprehensive biomedical KGs
2. **Incorporate text** — Use embeddings from the underlying PubMed abstracts
3. **Graph neural networks** — Blend structural features with learned representations
4. **Expert validation** — Assess biological plausibility of top predictions with domain scientists

---

## Acknowledgments

This project was completed under the guidance of [Professor Amir Tahmasebi](https://www.linkedin.com/in/amirtahmasebi/) as part of the Foundations of AI course at Northeastern University. We thank him for his instruction and feedback throughout the semester.

---

## License

This is an unpublished academic course project for educational purposes only. The BioRED dataset is publicly available through HuggingFace.
