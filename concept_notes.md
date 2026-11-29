# Concept Notes · Box Office Estimator

A one-page recap of the ideas from the class. Use it when you work on the project.

**Regression.** Predicting a **number** (earnings). Predicting a category (hit or flop) is a different task, called classification.

**Features and target.** Features are details we feed the model (budget, summer, holiday, sequel). The target is the answer we want (earnings). Features must be known **before** the film opens.

**A model is a rule.** *earnings = intercept + (coefficient × feature) + ...* The model **learns** by trying many numbers and keeping the ones with the smallest overall miss on the training films.

**Flag.** A column that is 1 when something is true and 0 when not (summer, holiday, sequel, rated R).

**Cleaning.** A model believes what the table says. Impossible values (earnings of $0 for a released film) and missing values mislead it. Count after every step.

**Train and test.** Hide a share of the films (the **test set**) before learning. Learn on the **training set**. Judge the model only on the test set. A model tested on films it learned from looks better than it is.

**Baseline.** Predict the **training** average for every film. Any model must beat it.

**MAE (mean absolute error).** The average size of the miss, in dollars, ignoring whether too high or too low. Smaller is better. Compare it with the baseline's MAE.

**R².** The share of the ups and downs of earnings that the model explains. 0 means no better than the average. 1 means perfect.

**Coefficient.** How much predicted earnings change when the feature goes up by one. Always say **holding the other features constant**: compare two films that differ in only this one thing.

**Intercept.** The starting number when every feature is 0. A starting point, not something to read alone.

**Association, not cause.** A coefficient describes a pattern in past films. It does not say that changing the feature would change earnings.

**Floor at zero.** A straight line can predict below $0. Earnings cannot be negative, so we floor predictions at 0.

**Typical miss by band.** Big films are harder to predict. Measuring the miss for small, mid and big budgets gives an honest range for each.

**Estimator with a range.** Prediction ± the typical miss of the budget band. It is honest because the range comes from real misses on unseen films.

**Limits.** The estimator cannot see cast, reviews, marketing or a film becoming a phenomenon. Runaway hits fall outside any range. Dollars are not adjusted for inflation. The sequel rule is only a title rule.
