# Week 2 — Day 5: Saving the Model and Vectorizer

**Date:** 03/07/2026
**Project:** Fake News Detection System  
**Student:** Navdeep Singh  
**Mentor/Instructor:** Mr. Arshdeep Singh

## 1. Objective

Understand how trained components are reused by the application.

## 2. Topics and concepts covered

Saving the Model and Vectorizer. This session focused on understanding the relevant concepts and how they fit into the complete Fake News Detection System.

## 3. Practical work / implementation

Reviewed `joblib.dump` calls that save the classifier to `model/model.pkl` and the fitted vectorizer to `model/vectorizer.pkl`. The Flask application loads both files when it starts.

## 4. Challenges and observations

The model and vectorizer must remain compatible. Retraining one without updating the other can cause incorrect feature mapping or runtime issues.

## 5. Key learnings

- Persisting the fitted vectorizer is as important as persisting the classifier.
- The project is made up of connected data, machine-learning, backend, frontend and deployment components.
- Implementation claims and performance figures should be supported by actual code, test output or screenshots.

## 6. Reflection

Today’s work helped connect the topic with the practical requirements of the Fake News Detection System. I will update this reflection with the exact work completed, issues faced and evidence from my own development session.



## 7. Next day’s plan

Explore Flask routes and request-response handling.

---

**Thought of the day:** A reliable software project is built through clear requirements, careful implementation and continuous testing.
