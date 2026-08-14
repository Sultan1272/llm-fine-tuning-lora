# Week 4-5 — First Hands-On Fine-Tuning

## Project Overview

This project demonstrates a complete small-scale Large Language Model (LLM) fine-tuning workflow using a small dataset.

The main goal was to understand the complete process:

- Preparing a dataset
- Loading a pretrained model
- Configuring LoRA
- Training the model
- Saving the LoRA adapter
- Comparing the base model with the fine-tuned model
- Manually evaluating the results
- Writing a comparison report

This project is for learning the fine-tuning workflow rather than building a production-ready model.

---

## Model Used

**Base Model:** `google/flan-t5-small`

The model was fine-tuned using **LoRA (Low-Rank Adaptation)** with the Hugging Face `PEFT` library.

LoRA was used because it requires less memory and computation than full model fine-tuning and is suitable for a small learning project.

---

## Fine-Tuning Method

The project used:

- Hugging Face Transformers
- Hugging Face Datasets
- PEFT / LoRA
- Accelerate
- Google Colab GPU

The training process used a small number of epochs and a small batch size because the dataset was relatively small.

### Training Configuration

- Model: `google/flan-t5-small`
- Method: LoRA
- Epochs: 3
- Batch size: Small batch size
- Learning rate: Small learning rate
- Training platform: Google Colab
- GPU: Tesla T4

---

## Dataset

The dataset was prepared in JSONL format and divided into training and evaluation sets.

### Dataset Files

- `train_v3.jsonl` — training data
- `eval_v3.jsonl` — evaluation data

The dataset was created for an **IT Support Question-Answer Assistant**.

The training examples use an instruction/output format so that the model can learn to generate appropriate answers to IT-related questions.

---

## Project Workflow

### Day 1 — Fine-Tuning Concepts

Learned the difference between:

- Full fine-tuning
- Parameter-efficient fine-tuning
- LoRA
- Base models
- Fine-tuned models

### Day 2 — Environment Setup

Set up Google Colab and loaded the FLAN-T5-small model and tokenizer.

### Day 3 — Dataset Preparation

Loaded the JSONL dataset, converted the examples into the required training format, and tokenized the data.

### Day 4 — LoRA Setup

Configured LoRA and prepared the training process using Hugging Face PEFT.

### Day 5 — Training

Ran the fine-tuning process on the training dataset and saved the training information and model adapter.

### Day 6 — Model Comparison

Loaded both the base model and fine-tuned model and compared their answers on the same questions.

### Day 7 — Evaluation

Prepared evaluation results using unseen evaluation questions.

### Day 8 — Manual Scoring

Scored the base and fine-tuned answers using:

- Strong
- Acceptable
- Weak

The evaluation considered accuracy, clarity, completeness, tone, and whether the model invented information.

### Day 9 — Comparison Report

Created `comparison_report.md` to summarize the comparison between the base and fine-tuned models.

---

## Results

The available comparison results showed that the fine-tuned model did not improve the three questions that were manually reviewed.

### Results from the reviewed examples

- Improved: **0**
- Stayed the same: **3**
- Got worse: **0**

The results are intentionally reported honestly. The fine-tuned model did not show a clear improvement on these reviewed examples.

For the detailed discussion, see:

`comparison_report.md`

---

## Project Files

```text
week4_5_finetuning/
│
├── README.md
├── finetuning_notes.md
├── training_format_notes.md
├── hyperparameters.md
├── first_impressions.md
├── comparison_report.md
├── scoring_sheet.md
├── training_log.txt
├── eval_results.jsonl
│
├── 01_setup.ipynb
├── 02_data_prep.ipynb
├── 03_lora_setup.ipynb
├── 04_train_run.ipynb
├── 05_compare_base_vs_finetuned.ipynb
│
└── saved model/adapter files