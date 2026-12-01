# CHM 320 · Chemical Kinetics in Google Colab

Four beginner-friendly Google Colab notebooks that accompany Lectures 9 and 10 of
**CHM 320 Fundamentals of Physical Chemistry**, CUNY. Each one takes a worked example
straight from Roussel, *A Life Scientist's Guide to Physical Chemistry*, fits it in
Python, and explains why the fit is done that way: what gets linearized, what the slope
and the intercept mean, what the units of the rate constant have to be, and how to tell a
good fit from one that only looks good.

No installation or programming experience is needed: students run cells and change a few
numbers.

## Open a notebook

| Notebook | Open in Colab | What it finds | Course connection |
|---|---|---|---|
| **Van 't Hoff method** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sloverde/CHM320/blob/main/01_vant_hoff_example_12_4.ipynb) | The reaction order *n* = 2.4 and rate constant *k* = 1.76 from four initial rates | Chapter 12, Example 12.4 |
| **First-order kinetics** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sloverde/CHM320/blob/main/02_first_order_example_13_1.ipynb) | *k* = 2.55 × 10⁻³ s⁻¹ and a half-life of 271 s for azomethane at 300 °C | Chapter 13, Example 13.1 |
| **EPR decay** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sloverde/CHM320/blob/main/03_epr_decay_exercise_13_1.ipynb) | A half-life of 3.43 min, and 22.8 min until only 1% is left | Chapter 13, Exercise group 13.1 (1) |
| **FRET distance** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sloverde/CHM320/blob/main/04_fret_exercise_13_5.ipynb) | Donor lifetimes with and without the acceptor, and the end-to-end distance of polyglutamine DQ16 | Chapter 13, Exercise group 13.5 (1), with Example 13.10 as a warm-up |

Click a badge. Or, in Google Colab, choose File → Open notebook → GitHub and paste the
address of this repository. To keep your own copy, use File → Save a copy in Drive.

## What students do (about 15 minutes each)

| Part | Activity | Course connection |
|---|---|---|
| 1 | Read the data straight off the slide and take logarithms by hand before any fitting | Linearizing a rate law |
| 2 | Fit a straight line with `scipy.stats.linregress`, and read *k* and the order off the slope and intercept | Van 't Hoff method, integrated rate laws |
| 3 | Plot the raw data beside the linearized fit, so the curve and the line are seen as the same data | Reading scientific graphics |
| 4 | Look at the residuals, not just at *r*², and find out why a high *r*² can still hide a wrong model | The caution about log-log plots, Exercise group 12.2 (2) |
| 5 | Work out the units of *k* from the rate law and check them against the fit | Fractional orders and composite mechanisms |
| 6 | **Try it yourself**: drop a point and refit, add noise, change the target from 1% to 0.1% | Homework starters for Chapters 12 and 13 |

## Files

| File | Purpose |
|---|---|
| `01_vant_hoff_example_12_4.ipynb` | Van 't Hoff method. Fits ln *v* against ln *a* for four initial rates, gets a fractional order, and ends with why log-log plots flatter a bad model |
| `02_first_order_example_13_1.ipynb` | Decomposition of azomethane followed by pressure. Explains why pressure can stand in for concentration, fits ln *p* against *t*, and checks the intercept against the measured *p*₀ |
| `03_epr_decay_exercise_13_1.ipynb` | Decay of the 2,5-DHF⁺• radical cation in a CF₃CCl₃ matrix at 77 K, followed by EPR. Shows why arbitrary units are fine, and reproduces the textbook answers |
| `04_fret_exercise_13_5.ipynb` | Fluorescence kinetics and FRET. Checks the FRET formulas on the cameleon calcium sensor (Example 13.10), fits the DQ16 donor decay together in class, then has students fit DQ16A and find the N- to C-terminal distance. A collapsed instructor solution stays hidden until a checkbox is ticked |

Every notebook ends with a short **Try it yourself** section, so they work as homework
starters as well as lecture demonstrations.

## Running outside Colab

Colab already has everything. To run them locally instead:

```
pip install numpy scipy matplotlib jupyter
```

then open the notebook in Jupyter from the top folder of this repository.

## Data

All data is typed into the notebooks from the textbook, so there are no data files to
download and nothing to go stale. The EPR notebook reproduces the published answers of
3.43 min and 22.8 min exactly.

## Credits

Textbook: Marc R. Roussel, *A Life Scientist's Guide to Physical Chemistry*, 1st edition,
Cambridge University Press (2012). Examples 12.4, 13.1 and 13.10 and Exercise groups 13.1 and 13.5 are
worked from that text. The polyglutamine FRET data are from J. L. Digambaranath et al.,
*Proteins* **79**, 1427 (2011), as quoted in the textbook.

Fitting with [NumPy](https://numpy.org) and [SciPy](https://scipy.org); plots with
[Matplotlib](https://matplotlib.org).

Notebooks developed by Prof. Sharon Loverde (College of Staten Island / CUNY Graduate Center).
