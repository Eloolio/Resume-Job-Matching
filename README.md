# LLM-Based Resume–Job Matching: Experiments and Performance

📄 **Paper (CLiC-it 2026):** [`paper/LLM_Based_Resume_Job_Matching_CLiC-it_2026.pdf`](paper/LLM_Based_Resume_Job_Matching_CLiC-it_2026.pdf)

## Overview
This project treats resume–job matching as a **listwise ranking** task. A language model ranks small groups of CVs for each job posting, and those rankings are combined into a single score for every CV.

We compare four set-ups:

- GPT-4o on raw CVs
- GPT-4o on CVs restructured into the Europass format
- an embedding-similarity baseline
- Llama 3.1 8B

We evaluate them with ranking and classification metrics. A counterfactual name-insertion study checks whether the rankings are sensitive to the demographic signals that names carry.

Data: [Resume-Job-Description Fit](https://huggingface.co/datasets/cnamuangtoun/resume-job-description-fit) (Hugging Face).

## Repository status
🚧 **Work in progress.** So far this repository contains only the paper.
The code, evaluation results and bias analysis will be added soon.

## Planned structure
```
paper/      final paper (PDF)
src/        data preparation, ranking, embedding, evaluation and bias-analysis code
data/       instructions for obtaining the dataset
results/    metrics and analysis outputs
```
