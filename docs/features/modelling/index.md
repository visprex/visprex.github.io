# Quantify your intuition with regression

The **Modelling** tab helps you quantify relationships between a target variable (**Y: Dependent Variable**) and one or more explanatory variables (**X: Independent Variables**), supporting both numerical and categorical features:

- **Linear Regression (OLS)** when **Y** is a **numerical** variable.
- **Logistic Regression** when **Y** is a **binary categorical** variable (2 unique levels).

When you [load your dataset](../datasets/index.md), the `Data Schema` section describes the data types of your variables as well as the shape of the dataset (number of observations $n$ and columns). To use the **Modelling** tab, your dataset needs at least 1 numerical or binary categorical target and at least 2 eligible numerical or categorical columns.

## Linear Regression (Ordinary Least Squares)

When **Y** is numerical, Visprex fits an Ordinary Least Squares (OLS) model:

$$
y_{i} = \beta_{0} + \beta_{1} x_{i1} + \beta_{2} x_{i2} + \cdots + \beta_{p} x_{ip} + \varepsilon_{i}
$$

where $\beta_{0}$ is the intercept, $\beta_{j}$ is the coefficient for the $j$-th feature (or dummy indicator), and $\varepsilon_{i}$ is the error term.

![Linear Regression Interface](images/regression.png)

> **Example**: Using the `housing.csv` example dataset, set `price` as **Y** and select `area`, `bedrooms`, `stories`, `parking`, and `furnishingstatus` as **X** to estimate how property size, features, and furnishing status relate to price. Refer to the [scatterplot](../scatterplot/index.md) section for visualising bivariate relationships.

## Categorical Predictors (Dummy Encoding)

Categorical columns with **2 to 20 unique levels** can be selected as independent variables (**X**):

- **Automatic dummy encoding**: A categorical variable with $k$ unique levels is expanded into $k - 1$ binary (`0`/`1`) indicator variables displayed using `Column[Level]` notation (e.g. `furnishingstatus[furnished]`, `furnishingstatus[unfurnished]`).
- **Reference (baseline) category**: One level is omitted as the reference category to avoid multicollinearity with the intercept. By default, Visprex selects the **most frequent level** (e.g. `semi-furnished` in `housing.csv`), and displays an inline **Reference (baseline)** dropdown under **X** so you can switch the baseline category at any time. Each dummy coefficient represents the estimated difference relative to that reference level.
- **Cardinality guard**: Constant categorical columns (1 level) and high-cardinality columns (more than 20 unique levels, such as IDs) are disabled in **X**.

## Logistic Regression (Binary Categorical Targets)

When you select a **binary categorical** column (exactly 2 unique levels) as **Y**, Visprex automatically switches to **Logistic Regression**, modelling the log-odds of the positive class ($Y = 1$):

$$
\text{logit}\big(P(Y = 1 \mid X)\big) = \ln\left(\frac{P(Y = 1 \mid X)}{1 - P(Y = 1 \mid X)}\right) = \beta_{0} + \beta_{1} x_{i1} + \cdots + \beta_{p} x_{ip}
$$

![Logistic Regression Interface](images/logistic_regression.png)

> **Example**: In `housing.csv`, select `airconditioning` (`yes` / `no`) as **Y** and `area`, `bedrooms`, and `furnishingstatus` as **X** to model the likelihood that a house has air conditioning.

- **Positive class (`Y = 1`)**: An inline dropdown appears beneath **Y** showing which level is coded as `1` (the event of interest) vs `0`. Visprex defaults to common truthy labels (such as `yes`, `true`, `1`) when present, and you can flip the positive class anytime.
- **Separation & convergence**: If predictors perfectly separate the two classes or are collinear, Visprex displays a clear error message rather than returning unstable estimates.

## Model Specification & Summary

**Model Specification**

- **Y: Dependent Variable**: Select a numerical column for **Linear Regression (OLS)**, or a binary (2-level) categorical column for **Logistic Regression**. DateTime and multi-level (>2) categorical columns are disabled.
- **X: Independent Variables**: Select one or more numerical or categorical (2–20 levels) variables.

**Model Summary**

Once fit, the **Model Summary** displays the model type badge, fitted equation, goodness-of-fit metrics, and coefficient table:

- **Coefficient**: Estimated change in $Y$ per unit change in $X$ (OLS), or change in **log-odds** of $Y = 1$ (Logistic Regression).
- **Odds Ratio** *(Logistic Regression)*: $e^{\beta_j}$, showing the multiplicative change in odds per unit increase in $X$ (or relative to the reference level for dummy variables). Values above `1.00` indicate higher odds; values below `1.00` indicate lower odds.
- **\( R^2 \)** *(OLS)*: Proportion of variance in $Y$ explained by the model.
- **Pseudo-\( R^2 \) (McFadden) & Accuracy** *(Logistic Regression)*: McFadden's $1 - \ell / \ell_0$ comparing the fitted log-likelihood to an intercept-only model, alongside classification accuracy at a `0.5` probability threshold.
- **Standard Error, 95% Conf. Interval, Z-Score & P-Value**: Statistical significance is denoted by `***` ($p < 0.01$), `**` ($p < 0.05$), and `*` ($p < 0.10$).
- **Footer notes**: Lists the active **Reference categories** for categorical predictors and the **Target coding** for logistic regression.