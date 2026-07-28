# Date-A-Scientist

A portfolio project from Codecademy's Data Science: Machine Learning path, analyzing profile data from OKCupid, a dating app that matches users on multiple-choice and short-answer questions.

## Project Brief

In recent years, there has been a massive rise in the usage of dating apps to find love. Many of these apps use sophisticated data science techniques to recommend possible matches to users and to optimize the user experience. These apps give us access to a wealth of information that we've never had before about how different people experience romance.

In this portfolio project, you will analyze some data from OKCupid, an app that focuses on using multiple choice and short answers to match users.

You will also create a presentation about your findings from this OKCupid dataset.

The purpose of this project is to practice formulating questions and implementing machine learning techniques to answer those questions. However, the questions you ask and how you answer them are entirely up to you.

We're excited to see the different topics you explore.

**Project Objectives:**
- Complete a project to add to your portfolio
- Use Jupyter Notebook to communicate findings
- Build, train, and evaluate a machine learning model

## This Attempt

`date-a-scientist.ipynb` looks at the correlation between drop-down answers (`Age`, `Body Type`, `Diet`, `Drinks`, `Drugs`, `Education`, `Height`, `Income`, `Offspring`, `Orientation`, `Sex`, `Smokes`) and the `Status` label (single vs. in a relationship), across three models: K-Nearest Neighbors, Logistic Regression, and a small PyTorch Neural Network.

This is a first attempt — the models run end-to-end and are evaluated with proper classification metrics (not accuracy alone, since the `Status` label is heavily imbalanced), but they aren't tuned. Known things-to-do:

- **K-Nearest Neighbors** currently only predicts the majority class — `Age` and `Income` alone don't appear to separate the classes with this approach. Worth revisiting with different/more features or a different `k`.
- **Neural Network** trains (loss decreases steadily) but its predictions still collapse to the majority class at the default 0.5 threshold. Needs class-imbalance handling — e.g. `pos_weight` in the loss function, oversampling the minority class, or adjusting the decision threshold.

## Data

`profiles.csv` is the raw OKCupid export provided by Codecademy for this exercise. It isn't tracked in this repository (it's large, and redistribution isn't ours to decide) — place your own copy in the project root before running the notebook.
