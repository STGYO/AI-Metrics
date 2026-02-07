# AI-Metrics

A comprehensive benchmarking suite for evaluating the Phi-2 language model on automotive domain-specific datasets (Two Wheeler and Four Wheeler manuals).

## Table of Contents
- [Overview](#overview)
- [Datasets](#datasets)
- [Evaluation Metrics](#evaluation-metrics)
- [Benchmark Results](#benchmark-results)
  - [Two Wheeler Benchmarks](#two-wheeler-benchmarks)
  - [Four Wheeler Benchmarks](#four-wheeler-benchmarks)
- [Setup Instructions](#setup-instructions)
- [Repository Structure](#repository-structure)
- [License](#license)

## Overview

This repository contains comprehensive benchmarks evaluating the Phi-2 model's performance on question-answering tasks using automotive manuals. The evaluation covers two distinct domains:
- **Two Wheeler**: BSA motorcycle manuals
- **Four Wheeler**: Lexus vehicle manuals

The benchmarks assess multiple dimensions of model performance including semantic similarity, text generation quality, accuracy, latency, and memory usage.

## Datasets

### Two Wheeler Dataset
- **Source**: BSA motorcycle owner's manuals (D14/4 Bantam Supreme and similar models)
- **Content**: Technical specifications, maintenance procedures, troubleshooting guides
- **Domain**: Motorcycle repair and maintenance

### Four Wheeler Dataset
- **Source**: Lexus vehicle owner's manuals
- **Content**: Vehicle features, safety systems, operation instructions, maintenance guidelines
- **Domain**: Automotive operation and maintenance

## Evaluation Metrics

Our benchmark suite evaluates the following metrics:

1. **BLEU & ROUGE-L Scores**: Measures text generation quality by comparing generated answers with reference answers
2. **BERT Score**: Evaluates semantic similarity using contextual embeddings (Precision, Recall, F1)
3. **Accuracy Evaluation**: Direct comparison of generated answers with ground truth
4. **Inference Latency**: Time taken to generate responses
5. **Memory Footprint**: RAM and storage requirements during inference

---

## Benchmark Results

### Two Wheeler Benchmarks

#### 1. BLEU & ROUGE-L Metrics
Evaluates the quality of generated text by comparing it with reference answers using BLEU (Bilingual Evaluation Understudy) and ROUGE-L (Recall-Oriented Understudy for Gisting Evaluation - Longest Common Subsequence) metrics.

![Two Wheeler BLEU ROUGE-L Results](Benchmark/Two%20Wheeler%20Benchmark/Two%20Wheeler%20BLEU%20ROUGE-L%20Benchmark/Screenshot%202026-02-07%20201635.png)

**Key Results**:
- BLEU scores indicate overlap with reference text at different n-gram levels
- ROUGE-L measures longest common subsequence similarity
- Results show varying performance across different question types

---

#### 2. BERT Score Metrics
Measures semantic similarity using BERT embeddings to compare generated and reference answers.

**Summary Results**:
| Model | Precision (mean) | Recall (mean) | F1 (mean) |
|-------|------------------|---------------|-----------|
| phi2_two_wheeler | 0.122 | 0.133 | 0.120 |

*The BERT scores indicate the semantic similarity between generated and reference answers, with F1 being the harmonic mean of precision and recall.*

---

#### 3. Accuracy Evaluation
Direct evaluation of answer correctness through normalized text comparison.

![Two Wheeler Accuracy Evaluation 1](Benchmark/Two%20Wheeler%20Benchmark/Two%20Wheeler%20Accuracy%20Evaluation%20Benchmark/Screenshot%202026-02-07%20220159.png)

![Two Wheeler Accuracy Evaluation 2](Benchmark/Two%20Wheeler%20Benchmark/Two%20Wheeler%20Accuracy%20Evaluation%20Benchmark/Screenshot%202026-02-07%20220211.png)

---

#### 4. Inference Latency
Measures the time taken to generate responses for questions.

![Two Wheeler Inference Latency](Benchmark/Two%20Wheeler%20Benchmark/Two%20Wheeler%20Inference%20Latency%20Benchmark/Screenshot%202026-02-07%20205513.png)

*Latency metrics help understand the model's real-time performance capabilities.*

---

#### 5. Memory Footprint
Evaluates the memory consumption during model inference.

![Two Wheeler Memory Footprint 1](Benchmark/Two%20Wheeler%20Benchmark/Two%20Wheeler%20Memory%20Footprint%20Benchmark/Screenshot%202026-02-07%20212115.png)

![Two Wheeler Memory Footprint 2](Benchmark/Two%20Wheeler%20Benchmark/Two%20Wheeler%20Memory%20Footprint%20Benchmark/Screenshot%202026-02-07%20212137.png)

---

### Four Wheeler Benchmarks

#### 1. BLEU & ROUGE-L Metrics
Evaluation of text generation quality for Four Wheeler domain questions.

![Four Wheeler BLEU ROUGE-L Results](Benchmark/Four%20Wheeler%20Benchmark/Four%20Wheeler%20BLEU%20ROUGE-L%20Benchmark/Screenshot%202026-02-07%20202329.png)

**Key Results**:
- Generally higher BLEU and ROUGE-L scores compared to Two Wheeler dataset
- Better alignment with reference answers in the automotive domain

---

#### 2. BERT Score Metrics
Semantic similarity evaluation using BERT embeddings.

**Summary Results**:
| Model | Precision (mean) | Recall (mean) | F1 (mean) |
|-------|------------------|---------------|-----------|
| phi2_four_wheeler | 0.238 | 0.365 | 0.300 |

*The Four Wheeler model shows significantly better BERT scores compared to Two Wheeler, indicating improved semantic understanding in this domain.*

---

#### 3. Accuracy Evaluation
Direct evaluation of answer correctness for Four Wheeler questions.

![Four Wheeler Accuracy Evaluation 1](Benchmark/Four%20Wheeler%20Benchmark/Four%20Wheeler%20Accuracy%20Evaluation%20Benchmark/Screenshot%202026-02-07%20215516.png)

![Four Wheeler Accuracy Evaluation 2](Benchmark/Four%20Wheeler%20Benchmark/Four%20Wheeler%20Accuracy%20Evaluation%20Benchmark/Screenshot%202026-02-07%20215531.png)

---

#### 4. Inference Latency
Time performance metrics for Four Wheeler domain inference.

![Four Wheeler Inference Latency](Benchmark/Four%20Wheeler%20Benchmark/Four%20Wheeler%20Inference%20Latency%20Benchmark/Screenshot%202026-02-07%20204937.png)

---

#### 5. Memory Footprint
Memory consumption analysis for Four Wheeler model.

![Four Wheeler Memory Footprint 1](Benchmark/Four%20Wheeler%20Benchmark/Four%20Wheeler%20Memory%20Footprint%20Benchmark/Screenshot%202026-02-07%20213158.png)

![Four Wheeler Memory Footprint 2](Benchmark/Four%20Wheeler%20Benchmark/Four%20Wheeler%20Memory%20Footprint%20Benchmark/Screenshot%202026-02-07%20213209.png)

---

## Performance Comparison

### BERT Score Comparison
| Dataset | Precision | Recall | F1 Score |
|---------|-----------|--------|----------|
| Two Wheeler | 0.122 | 0.133 | 0.120 |
| Four Wheeler | 0.238 | 0.365 | 0.300 |

The Four Wheeler model demonstrates **2.5x better F1 score** compared to the Two Wheeler model, suggesting better semantic understanding and answer generation in the automotive vehicle domain.

---

## Setup Instructions

### Prerequisites
- Python 3.8+
- Jupyter Notebook
- Required packages:
  ```bash
  pip install llama-cpp-python huggingface_hub pandas transformers evaluate bert-score nltk rouge-score
  ```

### Running the Benchmarks

1. **Clone the repository**:
   ```bash
   git clone https://github.com/STGYO/AI-Metrics.git
   cd AI-Metrics
   ```

2. **Navigate to specific benchmark**:
   ```bash
   cd "Benchmark/Two Wheeler Benchmark/Two Wheeler Accuracy Evaluation Benchmark"
   ```

3. **Run the Jupyter notebooks**:
   ```bash
   jupyter notebook
   ```

4. **Open and execute** any of the `.ipynb` files to reproduce the benchmarks.

---

## Repository Structure

```
AI-Metrics/
├── Benchmark/
│   ├── Four Wheeler Benchmark/
│   │   ├── Four Wheeler Accuracy Evaluation Benchmark/
│   │   ├── Four Wheeler BERT Benchmark/
│   │   ├── Four Wheeler BLEU ROUGE-L Benchmark/
│   │   ├── Four Wheeler Inference Latency Benchmark/
│   │   └── Four Wheeler Memory Footprint Benchmark/
│   └── Two Wheeler Benchmark/
│       ├── Two Wheeler Accuracy Evaluation Benchmark/
│       ├── Two Wheeler BERT Benchmark/
│       ├── Two Wheeler BLEU ROUGE-L Benchmark/
│       ├── Two Wheeler Inference Latency Benchmark/
│       └── Two Wheeler Memory Footprint Benchmark/
├── LICENSE
└── README.md
```

Each benchmark directory contains:
- Jupyter notebooks (`.ipynb`) with evaluation code
- Result files (`.csv`) with detailed metrics
- Screenshots (`.png`) showing evaluation outputs

---

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

---

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

## Acknowledgments

- **Model**: Microsoft Phi-2
- **Evaluation Frameworks**: Hugging Face Transformers, BERT Score, NLTK, ROUGE
- **Datasets**: BSA Motorcycle Manuals, Lexus Vehicle Manuals
