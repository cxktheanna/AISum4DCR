AISum4DCR

This repository provides the implementation for the paper **"AISum4DCR: A Multi-Topic Dialog Summarization Approach for Developer Chat Rooms Integrating AI Chain and Prompt Engineering"**.


## 1. Brief Introduction

**AISum4DCR** is a multi-topic summarization framework designed for developer chat rooms. It integrates **AI Chain** and **prompt engineering** with large language models to improve the quality of dialog summarization in scenarios where conversations contain topic shifts, code snippets, and hyperlinks.

AISum4DCR processes dialog in four main steps:

1. **Dialog Preprocessing**: Disentangles multi-user dialog, marks special contents (e.g., code and links), and merges continuous utterances.
2. **Topic Shift Handling**: Uses semantic and structural features to segment conversation threads into topic-specific segments.
3. **Segmented Summarization**: Applies an AI Chain structure to generate summaries segment-by-segment.
4. **Summary Merging**: Consolidates the segment summaries into a comprehensive final summary.

We conduct evaluations using Gitter dialog data from three technical domains: Spring Boot, Angular, and Deep Learning. Experimental results show AISum4DCR improves both **usefulness** (↑18.7% in F1-score for downstream classification tasks) and **readability** (↑0.7 points) compared to ChatGPT and other baselines.


## 3. File structure

The Code is available on [Zenodo](https://zenodo.org/records/15075062). The code of AISum4DCR is located in the `process` folder. Use `pre-process.py` to process the raw data and clean the dialogs. Run `CutTextByGPT` to segment the dialogs, and then run `summarize.py` to generate segmented summaries.

```
.
├── Code            
│   ├── Chinese-Text-Classification-Pytorch-master  # Train text classifiers
│   ├── NO-process      # Main script for dialog summarization using OpenAI API  
│   ├── process     	# Convert JSON to Excel with simplified, merged dialog
│   ├── T5              # Test script for T5 summarization API
│   └── word2vec        # Compute sentence similarity using Word2Vec
└── Data                   
    ├── No-process
    ├── process                
    ├── all-pre.xlsx                  
    ├── angular.json         
    ├── deeplearning4.json  
    └── spring-boot.json          
```