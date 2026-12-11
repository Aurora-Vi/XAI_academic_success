# Explainable AI: Student Dropout - Group 06

**Members:** Roni Berri, Noah Boekelman, Irina Demina, Belén Remedi

## What this is

We predict student dropout (dropout vs. not dropout) with random forests and explain the predictions. We compare two models: one that uses only enrolment data, and one that also uses first-year results. Dataset: UCI "Predict Students' Dropout and Academic Success" (ID 697).

## How to run

1. Install Python 3.12. The first cell of each notebook installs the packages from `requirements.txt`.
   If your editor says the kernel needs `ipykernel`, create an environment first and select it as the kernel:
   ```
   python3.12 -m venv .venv
   .venv/bin/pip install -r requirements.txt
   ```
2. The data is not included. Each notebook downloads it directly from UCI (internet connection needed).
3. Open the notebooks in `model/` and run all cells, in any order:

| Notebook | Content |
|---|---|
| `model.ipynb` | Preprocessing, random forest, decision tree, Question 2 (anchors, manual what-if), Question 3 |
| `logistic_regression.ipynb` | Logistic regression benchmark |
| `q1_feature_importance.ipynb` | Question 1: permutation importance and SHAP check |
| `q2_shap_check.ipynb` | Question 2: SHAP for the three students |
| `q2_counterfactuals.ipynb` | Question 2: counterfactual search |
| `extra_b_day_evening.ipynb` | Extra B: daytime vs. evening students |

**Run time:** A few minutes in total on a normal laptop (most of it is the grid search in `model.ipynb`).

## Contributions

**Code**
- Preprocessing, random forest, decision tree: Irina
- Logistic regression: Belén
- Question 1: Belén
- Question 2: anchors and manual what-if: Irina; SHAP and counterfactuals: Belén
- Question 3: Roni
- Extra B: Noah

**Report:** 
Data, task and models: Irina. 
Question 1: Belén. 
Question 2: Irina. 
Question 3: Roni. 
Extra B: Noah. 
Limitations, conclusion and poster: all.

Each member reviewed the others code, report and poster.

## AI-use statement

**Irina:** I used GitHub Copilot for guiding me how to perform small-scale tasks defined by me, such as how to modify my plot template to obtain a desired layout, how to troubleshoot, and in some cases also fix, errors, and for performing a final check of the code for correctness and coherency.

**Noah:** I used Claude (Fable 5.2, medium effort) to brainstorm and to help write code for Extra B. I decided what to build, and Claude helped with syntax and library details. I reviewed all code and checked the results myself. I rejected some of Claude's suggestions, for example an impossible counterfactual student (age 18 but applying through the over-23 route, mode 39).

**Belén:** I used Claude Opus mostly to brainstorm and clarify concepts before I committed to a specific approach. I also used Claude Opus to help troubleshoot issues such as bugs or other programmatical issues that could be a blocker. I also asked Claude to find any issues, whether conceptual or programmatical, and report them to me so that I could myself take a look at it and fix any outstanding issues that I’ve missed.  

**Roni:** Claude was not used in producing intellectual value, but rather helped in other ways such as debugging the code, explaining topics that are unclear and formatting text.
