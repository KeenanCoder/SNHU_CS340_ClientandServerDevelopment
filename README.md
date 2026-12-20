# SNHU_CS340_ClientandServerDevelopment
CS340 SNHU is a repository where my projects for this course (Project One and Project Two) are showcased. Each project reflects how MongoDB was used and developed to meet the criteria for the assignments

# Grazioso Salvare Dashboard & MongoDB Project

This repository contains the artifacts and reflection for Project Two, building on the database work from Project One to connect a MongoDB backend with interactive and accurate dashboard for **Grazioso Salvare**.

## Repository Contents
- Project Two application / dashboard code and configuration
- CRUD Python module (from Project One, then updated in Project Two) used for database operations
- Supporting screenshots, queries, or documentation

---

## Reflection & Engineering Notes

### 1. Writing Maintainable, Readable, and Adaptable Programs
Writing maintainable, readable, and adaptable software started off with first initializing variables and naming conventions for specific data that we are to use throughout the projects. The question is where all these variables for initialized? At the top of the CRUD_Python_Module.py, we see that it imports information from the dataset of AnimalShelter and then those variables are used. We then reuse those variables by calling them either through all the methods in CRUD (Create, Read, Update, and Delete methods), or another method/function that was located in any .ipynb files like the Project One and Project Two files. Inside the other ipynb files, we add comments to clarify any changes or updates to the prexisting codebase. Other times, comments were added when new code was being developed such as json type initialization (inside the Project.ipynb fileS). This allowed for consistent and familiar coding practices that came in handy for future development.


### 2. Approaching Problems as a Computer Scientist
Approaching Grazioso Salvare’s database and dashboard requirements meant starting from the beginning. Understanding what Grazioso Salvare wanted to achieve in their program through use cases that were clearly defined in the scenario section of each project assignment. After defining these use cases, we would develop the changes basing it off of pdfs that contained specific json variables under what each group had to contain (the specific dogs and their roles). To meet a requirement for a use case, we would build a method around that satisfies it. After development of the changes, we then apply testing techniques that were very straightforward as running the program through Codio would also give us logic or runtime errors (even inside the dashboard window of the program). This allowed us to ensure that we could tackle all potential bugs that could lead to inconsistent data querying or mismatched data retrieval from the database. I believe this procedure did allow for a complete and accurate development for the project.

### 3. What Computer Scientists Do—and Why It Matters
As computer scientists, we design, model, automate, and verify systems that turn raw, messy data into dependable software and decisions. If we were to just hard-code or lazily output data, then it would really make it difficult to update and track information. Data is always changing and moving, it is necessary that a organized path would be created to prevent the risk of misinterpreting records, enable filtering and reporting repeatable across teams, and creating a foundation that can scale as requirements evolve.
