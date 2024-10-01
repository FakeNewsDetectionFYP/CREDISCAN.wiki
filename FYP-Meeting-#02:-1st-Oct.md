# Meeting Agenda

**Date:** 01/10/2024 

**Time:** 18:00 - 19:00 

**Location:** Zoom

**Attendees:**  
- JEONG, Yeongmin
- KANG, Wooyoung
- KIM, Seoyoung
- PARK, Youkwang

---

## Objectives

1. Discuss the development of unsupervised learning methods.
2. Review the progress of the web crawler development.
3. Establish GitHub rules and design.

---

## Agenda Items

### 1. Development of Unsupervised Learning

- Wooyoung, Seoyoung, and Yeongmin began work on developing unsupervised learning.
- Discuss the methods of unsupervised learning.
- Explore lexicon-based learning methods.
- Plan to use the Liar dataset
- Compare the results from each member's model after developing one each. 

### 2. Web Crawler Development

- Use SQLite for initial development.
- Plan to migrate to a cloud database, such as MongoDB.
- Define the data fields: URL, title, content, author, published date, top image.
- Discuss how to partition the content.
- Address issues with news publishers that require subscriptions.
    - If the user is subscribed, use OCR to screenshot or copy the whole content.
    - Consider using Naver OCR or other OCR tools.
- Plan to dockerize the project to unify the development environment.

### 3. GitHub Rules and Design

- Establish three repositories.
- Upload meeting agendas by taking turns.
- Define branch rules:
    - Use a separate master branch.
    - Default branch is developed.
    - Branch naming conventions: feature/name-task.  
    - Bugfix branch for bugs found in released versions.
    - Hotfix branch for urgent fixes from the master branch.
- Require more than one pull request (PR) for merging.
- Set coding guidelines.
- Create issues when starting tasks and assign them to the "projects" section.
- Add labels and move status in the "projects" section.

---

## Discussion Points

1. Methods of unsupervised learning
- Wooyoung suggested categorizing unsupervised learning labeling as "biased" and "non-biased"
- Seoyoung and Yeongmin suggested to continue developing with "positive" and "negative" because having strong connotation already implies being biased. 

2. Security concerns with OCR
- Discuss the production phase and potential security issues with OCR as it requires screenshots from the users' view. 
- Suggest focusing on free news publishers to avoid issues with subscription-based publishers like Bloomberg and The New York Times as they are known to be relatively credible and reliable. 

---

## Action Items

- [x] Completed the initial research of unsupervised learning of sentiment analysis model.
- [x] Established GitHub rules and design.
- [x] Developed web crawler and database for 3 news publisher websites.  
- [ ] Complete developing one model each for the unsupervised sentiment analysis model by Wooyoung, Seoyeong, and Yeongmin.

---

## Next Meeting
**Date:** 08/10/2024

**Time:** 18:00 - 19:00

**Proposed Agenda:**  
1. Progress feedback meeting. 
