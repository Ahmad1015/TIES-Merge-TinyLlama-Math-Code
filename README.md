# TinyLlama-1.1B Expert Merge: Math & Coding Optimization

This repository contains the implementation and evaluation of a model merging project inspired by the **MIT 6.S191 (2025)** curriculum. I utilized **LoRA (Low-Rank Adaptation)** and the **TIES** merging method to enhance a base TinyLlama model with specialized mathematical and programming expertise.

##  Overview
The goal of this project was to move beyond standard fine-tuning and explore **Model Merging**. By combining specialized LoRA "experts" into a single base model, I achieved a significant performance boost across reasoning and math benchmarks without losing the base model's conversational capabilities.

##  Tech Stack & Methods
- **Base Model:** [TinyLlama/TinyLlama-1.1B-Chat-v1.0](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0)
- **Specialized Adapters:**
  - **Math Expert:** [sumedh/tinyllama-lora-math-adapter-v3](https://huggingface.co/sumedh/tinyllama-lora-math-adapter-v3)
  - **Code Expert:** [Ramikan-BR/tinyllama-coder-py-LORA-v23](https://huggingface.co/Ramikan-BR/tinyllama-coder-py-LORA-v23)
- **Merging Method:** **TIES (Trimming, Electing, and Merging)**
- **Frameworks:** HuggingFace `transformers`, `peft`, `torch`, `lm-evaluation-harness`.

##  Benchmarking Results
Using the `lm-evaluation-harness`, the merged model was compared against the base TinyLlama model. **The merge resulted in a +3.72% average improvement across all tasks.**

| Benchmark | Base Score | Merged Score | Improvement |
| :--- | :--- | :--- | :--- |
| **Math (GSM8k)** | 1.74% | 2.20% | **+26.09% ** |
| **Reasoning Easy (ARC)** | 47.22% | 54.71% | **+15.86%** |
| **Reasoning Hard (ARC)** | 28.75% | 32.68% | **+13.65%** |
| **Common Sense (Hellaswag)** | 54.38% | 60.43% | **+11.12%** |
| **Winogrande** | 59.27% | 59.98% | **+1.20%** |

##  Future Directions
In the next phase of this project, I intend to focus on **Raw Model Optimization**. This includes:
- Implementing manual weight manipulation (SLERP).
- Investigating internal layer activations for more precise density scaling.
- Exploring quantization-aware merging to keep models lightweight for edge deployment.
