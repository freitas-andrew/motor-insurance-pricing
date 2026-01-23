# Motor Insurance Pricing: Predictive Modelling and Model Comparison

<!-- TABLE OF CONTENTS -->
## 📑 Table of Contents

- [Motor Insurance Pricing: Predictive Modelling and Model Comparison](#motor-insurance-pricing-predictive-modelling-and-model-comparison)
  - [📑 Table of Contents](#-table-of-contents)
  - [📝 About The Project](#-about-the-project)
  - [📊 Project report](#-project-report)
  - [🛠️ Prerequisites](#️-prerequisites)
    - [R Packages](#r-packages)
  - [🚀 Installation](#-installation)
  - [📁 Project Structure](#-project-structure)
  - [▶️ Usage](#️-usage)
  - [🔍 Details](#-details)
  
<!-- ABOUT THE PROJECT -->
## 📝 About The Project

This project investigates how accurately motor insurance claims costs can be predicted using observable policyholder, vehicle, and contract characteristics. It uses a real-world, anonymised motor insurance portfolio from an insurance company operating in Spain, provided by the University of Valencia [(Lledó & Pavía, 2024)](https://data.mendeley.com/datasets/5cxyb5fp4f/). The dataset contains over 100,000 policies and a rich set of risk, demographic, vehicle, and economic variables, alongside observed claims outcomes.

The data was used to inform premium pricing by estimating the pure premium, defined as the expected total claims cost per policy. To address the highly skewed and zero-inflated nature of claims data, the project adopts a frequency–severity decomposition, modelling (i) the claims frequency (ii) the claim severity, with the expectation that an insurer would then combine the two, to then estimate total expected claims costs.

The central prediction question of the project is:

>"How accurately can observable policy and risk characteristics predict motor insurance claims costs, and how does model performance compare across approaches?"

To answer this question, a range of machine learning and regression methods were applied, including negative binomial models, backwards stepwise selection, ridge/lasso regression and random forests. These models were then used to assess how well claims frequency and severity can be predicted from the data, and then compared to evaluate which provided the best predictive accuracy and why.

## 📊 Project report

The full project report is available in two formats

- [**Static PDF**](./report.pdf) - The pre-rendered PDF version of the report, if you simply wish to read the report.

- [**R Markdown**](./report.rmd) - If you wish to reproduce the analysis, modify the code or re-run models. This will re-generate the report, figures and results from the raw data, and requires prerequisites.

<!-- PREREQUESITES -->
## 🛠️ Prerequisites

- [**R (4.5.2+)**](https://cran.r-project.org/)

- [**$\LaTeX$ distribution**](https://yihui.org/tinytex/) (for knitting to PDF output; [TinyTeX](https://yihui.org/tinytex/#installation) recommended).

### R Packages

- tidyverse  
- knitr
- gridExtra
- MASS
- DHARMa
- glmnet
- pls
- tree
- rpart
- ranger
- caret
- doParallel
- rmarkdown *(for rendering .Rmd files)*

<!-- INSTALLATION -->
## 🚀 Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/freitas-andrew/motor-insurance-pricing
   cd motor-insurance-pricing
   ```

2. **Install Required Packages** *(only necessary if running .RMD file)*
   - Make sure you have R (4.5.2+) installed.
   - Install the required R packages (see "Prerequisites" above). You can do this in R with:

    ```R
    install.packages(c(
    "tidyverse", "knitr", "gridExtra", "MASS", "DHARMa", "glmnet",
    "pls", "tree", "rpart", "ranger", "caret", "doParallel", "rmarkdown"
    ))
    ```

<!-- PROJECT STRUCTURE -->
## 📁 Project Structure

Overview of the project's structure:

```text
motor-insurance-pricing/
├── motor_insurance_data.csv        # The dataset
├── README.md                       # This file
├── report.pdf                      # The generated pdf output 
└── report.rmd                      # The rmarkdown file

4 files
```
<!-- USAGE EXAMPLES -->
## ▶️ Usage

To reproduce the analysis and generate the report:

1. Ensure all prerequisites are installed (see above).

2. Open R or RStudio in this folder.

3. Render the report with:

```R
rmarkdown::render("report.rmd")
```

This will generate `report.pdf` with all results and figures.


<!-- DETAILS -->
## 🔍 Details

- **Author:** [_**Andrew Freitas**_](https://github.com/freitas-andrew/)
- **Source code:** [_GitHub Repository_](https://github.com/freitas-andrew/motor-insurance-pricing)
