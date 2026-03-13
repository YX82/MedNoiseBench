# MedNoiseBench

**MedNoiseBench** is a lightweight benchmark designed to evaluate the **robustness of medical multimodal large language models (MLLMs)** under **realistic clinical imaging degradations**.  
It aims to simulate real-world hospital imaging conditions and measure how model performance changes when image quality deteriorates.

---

## Features

- **Clinically aligned image degradations**  
  Simulates common medical imaging issues such as noise, blur, and compression artifacts.

- **Safety-oriented metrics**  
  Focuses on robustness and reliability to reduce potential diagnostic risks.

- **Reproducible evaluation pipeline**  
  Provides a clear and consistent workflow for evaluating different multimodal models.

---

## Dataset

**ChestX-ray14 Subset**

- Source: ChestX-ray14
- Size: **500 images**
- Domain: **Chest radiography**
- Task: Visual understanding and diagnostic reasoning under degraded imaging conditions

---

## Metrics

| Metric | Description |
|------|-------------|
| **RRR** | Robust Response Rate |
| **FHR** | False Hallucination Rate |

---

## Models Evaluated

- **GPT-4V**
- **DeepSeek-VL**
- **Qwen-VL**

---

## Overview

MedNoiseBench provides a **standardized benchmark** to systematically evaluate how medical multimodal models respond to degraded medical images.  
The goal is to support research on **robust, safe, and clinically reliable multimodal AI systems**.

---

