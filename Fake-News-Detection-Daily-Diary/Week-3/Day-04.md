# Week 3 — Day 4: TXT and PDF File Upload

**Date:** [Enter actual date]  
**Project:** Fake News Detection System  
**Student:** Navdeep Singh  
**Mentor/Instructor:** [Enter name, if applicable]

## 1. Objective

Understand document upload and text extraction.

## 2. Topics and concepts covered

TXT and PDF File Upload. This session focused on understanding the relevant concepts and how they fit into the complete Fake News Detection System.

## 3. Practical work / implementation

Reviewed the `/upload` route, which accepts a file, reads TXT content directly and uses `PyPDF2.PdfReader` through `extract_pdf_text` for PDF files. The extracted text is passed through the same vectorizer and classifier.

## 4. Challenges and observations

Scanned PDFs may not contain extractable text. File size, encoding, empty documents and invalid file types should be included in testing. The route currently allows TXT and PDF extensions.

## 5. Key learnings

- File extraction is a separate step before the normal classification pipeline.
- The project is made up of connected data, machine-learning, backend, frontend and deployment components.
- Implementation claims and performance figures should be supported by actual code, test output or screenshots.

## 6. Reflection

Today’s work helped connect the topic with the practical requirements of the Fake News Detection System. I will update this reflection with the exact work completed, issues faced and evidence from my own development session.

## 7. Evidence / screenshots

- [Add screenshot, code excerpt, terminal output or test result]
- [Add actual model metric or API response if relevant]

## 8. Next day’s plan

Inspect the React frontend structure and user flow.

---

**Thought of the day:** A reliable software project is built through clear requirements, careful implementation and continuous testing.
