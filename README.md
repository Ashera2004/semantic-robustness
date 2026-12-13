# Certified Adversarial Robustness of Image-to-Structured Data Models Using Semantic Constraint Reinforcement Learning

## Overview

This project explores improving the reliability and robustness of image-to-structured data extraction models against adversarial perturbations using semantic constraints and reinforcement learning.

Image-to-structured data models convert visual documents such as invoices, receipts, forms, and tables into machine-readable structured formats. However, these models can produce incorrect or inconsistent outputs when images contain noise, distortions, or adversarial modifications.

Our approach investigates semantic constraint validation combined with reinforcement learning to improve the consistency and reliability of extracted structured information.

## Objectives

- Develop an image-to-structured data extraction pipeline.
- Evaluate model performance under adversarial perturbations.
- Identify semantic inconsistencies in extracted data.
- Apply semantic constraints to validate structured outputs.
- Explore reinforcement learning for improving constraint satisfaction.
- Investigate certified robustness against adversarial inputs.

## Proposed Workflow

1. **Image Preprocessing** – Prepare input document images.
2. **Structured Data Extraction** – Extract relevant information from images.
3. **Adversarial Testing** – Evaluate model performance under input perturbations.
4. **Semantic Constraint Validation** – Check relationships and consistency between extracted fields.
5. **Reinforcement Learning** – Optimize the system's response to semantic violations.
6. **Robustness Evaluation** – Compare performance under normal and adversarial conditions.

## Project Structure

```text
semantic-robustness/
├── data/
├── notebooks/
├── src/
├── experiments/
├── tests/
├── docs/
├── requirements.txt
├── .gitignore
└── README.md
```

## Technologies

The implementation technologies will be documented according to the actual project environment.

Potential areas include:
- Python
- Deep Learning
- Computer Vision
- Adversarial Machine Learning
- Reinforcement Learning
- Structured Data Processing

## Evaluation

The project will investigate:
- Extraction accuracy
- Robustness under adversarial perturbations
- Semantic constraint satisfaction
- Model performance before and after optimization

## SDG Alignment

- **SDG 4 – Quality Education:** Promotes reliable information processing and trustworthy automated systems.
- **SDG 9 – Industry, Innovation and Infrastructure:** Supports robust and reliable intelligent document-processing technologies.
- **SDG 16 – Peace, Justice and Strong Institutions:** Encourages trustworthy, consistent, and accountable automated information processing.

## Project Status

Academic mini-project – 2026–2027.

## Authors

- **Siddarth A S**
- **Mithik Jain**

**Department:** Computer Science and Engineering  
**Institution:** Saveetha Engineering College, Chennai.

## Project Guide

**Sree Lakshmi**  
Associate Professor  
Department of Computer Science and Engineering  
Saveetha Engineering College, Chennai.

## License

This project is licensed under the MIT License.
