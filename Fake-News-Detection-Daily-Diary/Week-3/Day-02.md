# Week 3 — Day 2: Prediction API Workflow

**Date:** [Enter actual date]  
**Project:** Fake News Detection System  
**Student:** Navdeep Singh  
**Mentor/Instructor:** [Enter name, if applicable]

## 1. Objective

Understand how text prediction works through the API.

## 2. Topics and concepts covered

Prediction API Workflow. This session focused on understanding the relevant concepts and how they fit into the complete Fake News Detection System.

## 3. Practical work / implementation

Traced the `/predict` route: read JSON input, obtain `text`, transform it with the loaded vectorizer, call `model.predict` and `model.predict_proba`, calculate the maximum class probability and return a JSON response.

## 4. Challenges and observations

The current route expects a JSON body containing a `text` field. Input validation and handling of empty or malformed requests should be tested and improved where necessary.

## 5. Key learnings

- The API response includes the prediction, rounded confidence, model name and a short explanation.
- The project is made up of connected data, machine-learning, backend, frontend and deployment components.
- Implementation claims and performance figures should be supported by actual code, test output or screenshots.

## 6. Reflection

Today’s work helped connect the topic with the practical requirements of the Fake News Detection System. I will update this reflection with the exact work completed, issues faced and evidence from my own development session.

## 7. Evidence / screenshots

- [Add screenshot, code excerpt, terminal output or test result]
- [Add actual model metric or API response if relevant]

## 8. Next day’s plan

Study how prediction records are stored in SQLite.

---

**Thought of the day:** A reliable software project is built through clear requirements, careful implementation and continuous testing.
