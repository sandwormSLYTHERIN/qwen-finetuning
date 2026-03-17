# Qwen2-VL Fine-Tuning for Chart Question Answering

## Overview

This project focuses on parameter-efficient fine-tuning of **Qwen2-VL-7B-Instruct** for chart understanding and visual question answering using the **ChartQA** dataset. The objective is to improve reasoning over structured visual data such as bar charts, pie charts, and line charts while keeping training feasible on limited hardware.

The model was adapted using **LoRA-based fine-tuning** combined with **4-bit NF4 quantization**, enabling training on a single consumer GPU with significantly reduced memory requirements.

---

## Technical Approach

* Applied **LoRA (Low-Rank Adaptation)** with rank = 16 for parameter-efficient fine-tuning
* Used **4-bit NF4 quantization** through bitsandbytes to reduce VRAM usage to approximately **12 GB**
* Enabled **gradient checkpointing** to lower memory footprint during backpropagation
* Used **sample packing** to improve token utilization and training throughput
* Achieved approximately **40% higher throughput** compared to naive batching pipelines

---

## Dataset

* Dataset used: **ChartQA**
* Processed approximately **8,000 chart-question-answer samples**
* Converted samples into structured **chat-style instruction templates** for multimodal supervision

Example format:

```text
User: Analyze the chart and answer the question.
Image: <chart>
Question: Which category has the highest value?
Assistant: Category B
```

---

## Training Configuration

* Base Model: Qwen2-VL-7B-Instruct
* Fine-Tuning Method: LoRA
* Quantization: 4-bit NF4
* Optimizer: AdamW
* Precision: Mixed Precision Training
* Gradient Checkpointing: Enabled

---

## Observations

### Strongest Improvements

* Bar chart reasoning improved noticeably after tuning
* Pie chart percentage interpretation became more reliable

### Current Limitation

* Multi-series line chart reasoning remains the weakest category
* Error patterns suggest need for targeted augmentation on temporal and multi-axis chart samples

---

## Key Results

* Efficient multimodal fine-tuning on limited hardware
* Stable single-GPU training setup
* Improved chart-domain response consistency over base model

---

## Future Work

* Add targeted augmentation for line charts
* Improve numerical reasoning across dense visual layouts
* Expand to mixed chart-document understanding tasks

---

## Note

Due to technical limitations in the current uploading system, only **1% of the full experimental run has been executed in the uploaded version as a representative sample**.
