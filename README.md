# Smart-Filter-Before-AI-Save-Tokens-Answer-Faster 
 
A small Python pipeline that answers routine customer questions from a price sheet before they ever reach an AI model - so you pay tokens only for the hard questions. 
 
This is Week 1 of my 12-week AI Engineering journey (start-ai-engineering roadmap). Built with Python standard library only - no dependencies. 
 
## The idea 
 
Not every customer message deserves an AI call. 
 
Customer message - then smart filter - then routine? - then answer from the sheet (free, instant) 
complex? - then send to the AI (or a human) 
 
Routine questions (price, hours, address, booking) have fixed answers that already live in your data. Sending them to an LLM wastes tokens, costs money, and risks a hallucinated price. 
 
## What it does 
 
- estimate_cost(text) - Estimates the dollar cost of sending a text to an LLM (words x 1.3 tokens, priced per 1M tokens). 
- is_routine(message) - Returns True for routine questions (price, hours, address, booking), False for complex ones (complaints, diagnosis, open questions). 
- answer_from_sheet(question, prices) - Returns the product price if its name appears in the question, otherwise None - meaning send this to the AI. 
- clean_order(order) - Validates and cleans a customer order dict: strips the name, converts qty to int, raises ValueError if a field is missing or qty is not a number. 
- summarize(messages) - Daily report in one dict: routine count, complex count, and total cost - reusing the filter and the cost calculator above. 
 
## How to run 
 
python week1/python-basics.py 
 
If everything is correct, you will see: All exercises correct - m2 done 
 
## Project structure 
 
week1/python-basics.py - the five functions and assert tests 
week1/README.md - this file 
 
## What I learned 
 
- A keyword filter is a valid Layer 0: free, fast, and deterministic - but it cannot cover every phrasing. Real systems add a semantic layer on top of it. 
- None is a better I do not know signal than 0: zero looks like a real price, None forces the caller to route the question to the AI. 
- Validation must happen before saving: check that all fields exist before reading them, or Python raises KeyError instead of the intended ValueError. 
- Reusing small functions inside a bigger one is how a pipeline is built - no duplicated logic. 
 
## What is next 
 
- m3 - Files, CSV and Web APIs: read real clinic bookings from a CSV, clean them, call a free Web API, and write output/cleaned.json. 
- Later in the plan: rebuild this same filter as a production RAG system, then as a LangGraph agent - with evals measuring cost saved, not just it works. 
 
## Tech 
 
- Python 3 (standard library only: no pip installs) 
- AI Python for Beginners - Modules 1 and 2 (Coursera / DeepLearning.AI) 
