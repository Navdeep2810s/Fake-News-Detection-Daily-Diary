# Week 2 — Day 2: Training and Testing Split

**Date:** [Enter actual date]  
**Project:** Fake News Detection System  
**Student:** Navdeep Singh  
**Mentor/Instructor:** [Enter name, if applicable]

## 1. Objective

Understand how to separate data for model training and evaluation.

## 2. Topics and concepts covered

Training and Testing Split. This session focused on understanding the relevant concepts and how they fit into the complete Fake News Detection System.

## 3. Practical work / implementation

Reviewed `train_test_split` with `test_size=0.2` and `random_state=42`. Identified the training portion as the data used to fit the vectorizer and classifier, and the test portion as held-out data for evaluation.

## 4. Challenges and observations

Fitting the vectorizer before splitting can cause data leakage. The project script splits first and fits the vectorizer on training text only.

## 5. Key learnings

- A held-out test set gives a more realistic estimate of performance on unseen examples.
- The project is made up of connected data, machine-learning, backend, frontend and deployment components.
- Implementation claims and performance figures should be supported by actual code, test output or screenshots.

## 6. Reflection

Today’s work helped connect the topic with the practical requirements of the Fake News Detection System. I will update this reflection with the exact work completed, issues faced and evidence from my own development session.

## 7. Evidence / screenshots

- [Add screenshot, code excerpt, terminal output or test result]
- [Add actual model metric or API response if relevant]

## 8. Next day’s plan

Study Logistic Regression for binary text classification.

---

**Thought of the day:** A reliable software project is built through clear requirements, careful implementation and continuous testing.
