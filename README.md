# CHM 320 — Fundamentals of Physical Chemistry

Python notebooks for the kinetics part of the course (Chapters 11 to 13 of
Roussel, *A Life Scientist's Guide to Physical Chemistry*).

Prof. Sharon Loverde, College of Staten Island, CUNY

Each notebook takes a worked example from the textbook, does the fit in Python,
and explains **why** the fit is done that way: what gets linearized, what the
slope and intercept mean physically, what the units of the rate constant have to
be, and how to tell a good fit from one that only looks good. Open any of them
in Colab with the badge; nothing needs installing.

| Notebook | Lecture | What it does |
|---|---|---|
| [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sloverde/CHM320/blob/main/01_vant_hoff_example_12_4.ipynb) **Van 't Hoff method** | 10, slide 31 | Example 12.4. Finds the order *n* and rate constant *k* from initial rates by fitting ln *v* against ln *a*. Ends with the caution about log-log plots. |
| [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sloverde/CHM320/blob/main/02_first_order_example_13_1.ipynb) **First-order kinetics** | 10, slide 40 | Example 13.1, azomethane decomposition at 300 °C. Fits ln *p* against *t*, gets *k* = 2.55 × 10⁻³ s⁻¹ and a half-life of 271 s. |
| [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sloverde/CHM320/blob/main/03_epr_decay_exercise_13_1.ipynb) **EPR decay** | 10, slide 45 | Exercise group 13.1 (1), the 2,5-DHF radical cation at 77 K. Reproduces the textbook answers of 3.43 min and 22.8 min. |

Each notebook ends with a short **Try it yourself** section, so they can be used
as homework starters as well as lecture demonstrations.

## Running them

Click a Colab badge. Colab already has numpy, scipy and matplotlib, so the
notebooks run top to bottom with no setup. To work locally instead:

```
pip install numpy scipy matplotlib
jupyter notebook
```

## Data

All data is typed into the notebooks from the textbook, so there are no data
files to download and nothing to go stale.
