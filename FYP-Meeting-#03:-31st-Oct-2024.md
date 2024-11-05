# Meeting Agenda

**Date:** 31/10/2024 

**Time:** 17:00 - 18:00 

**Location:** HKUST Room 3520

**Attendees:**  
- Professor Dit-Yan Yeung
- JEONG, Yeongmin
- KANG, Wooyoung
- KIM, Seoyoung
- PARK, Youkwang

---

## Objectives

1. Report the project progress to the professor. 
2. Discuss the application of the softmax function in sentiment representation.
3. Explore the potential of unsupervised learning for sentiment analysis.
4. Determine the minimum data requirements for sentiment analysis and fake news detection.

---

## Agenda Items

### 1. Monthly Progress Report

- Reported progress until the end of October, which is development of web crawler with GDELT 2.0
- In the progress of fine-tuning sentiment analysis model with various pre-trained models, such as RoBERTa, DeBERTa, and Llama3. 

### 2. Softmax Function for Sentiment Representation

- Softmax function is considered more practical in sentiment analysis due to probability representation.
- Lots of existing models already gives numerical score or quantification on the level of confidence. 
- Need for a spectrum of sentiment scores rather than binary outputs.
- Exploration of sentiment scoring through regression models.
- Fake news detection can be binary, but it is more about the confidence of the result, rather than the ground truth itself.

### 3. Unsupervised Learning for Sentiment Analysis

- Utilize Large Language Models (LLM) for performance evaluation on unlabelled datasets. 
- Incorporate in-context learning in prompt engineering for sentiment assessment. 
- Manually label small set of articles, provide those examples in the prompt, and evaluate if it aligns with our expectations.

### 4. Data Requirements

- Quality of data is emphasized over quantity.
- Smaller datasets can suffice for simpler models with high-quality data.
- Initial focus on smaller datasets, with a shift to larger datasets if needed.

### 5. Fine-tuning Existing Models

- Avoid direct model modification for fine-tuning as there is a high chance that further training will worsen the performance. 
- Prefer API calls over further model training to maintain performance.
- Use prompt modifications for fine-tuning and aligning model expectations.

---

## Action Items

- [ ] Research and implement softmax function for sentiment representation in the sentiment analysis model.
- [ ] Experiment with unsupervised learning techniques, leveraging LLM for sentiment analysis performance evaluation.
- [ ] Engineer effective prompts for pre-trained models to align with expectations.

---

## Next Meeting
**Date:** 05/11/2024

**Time:** 23:30 - 24:00

**Proposed Agenda:**  
1. Reflect on professor feedback and discuss the project alignments. 
