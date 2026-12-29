# ML Algorithms

This repository contains a collection of machine learning examples implemented with both Python and R. The examples cover data preprocessing and the core algorithms commonly taught in machine learning courses.

The project is primarily a learning workspace: most examples are Jupyter notebooks or standalone R scripts, and they include a local CSV/TSV dataset and generate plots or printed results.

## Topics covered

| Part | Topic | Python | R |
| --- | --- | --- | --- |
| Part 1 | Data preprocessing | Jupyter notebook | R script |
| Part 2 | Regression | Simple, multiple, polynomial, SVR, decision tree, random forest, and model selection | Simple, multiple, polynomial, SVR, decision tree, and random forest |
| Part 3 | Classification | Logistic regression, K-NN, SVM, kernel SVM, naive Bayes, decision trees, and random forests | Same algorithms with R |
| Part 4 | Clustering | K-means and hierarchical clustering | K-means and hierarchical clustering |
| Part 5 | Association rule learning | Apriori and Eclat | Apriori and Eclat |
| Part 6 | Reinforcement learning | Upper confidence bound and Thompson sampling | Upper confidence bound and Thompson sampling |
| Part 7 | Natural language processing | Bag-of-words sentiment/review classification | Bag-of-words sentiment/review classification |

## Project structure

```text
Part 1 - Data Preprocessing/
Part 2 - Regression/
Part 3 - Classification/
Part 4 - Clustering/
Part 5 - Association Rule Learning/
Part 6 - Reinforcement Learning/
Part 7 - Natural Language Processing/
```

Each section normally contains:

- `Python/` for Jupyter notebooks (`.ipynb`) and its CSV/TSV data file
- `R/` for R scripts (`.R`) and its data file
- Reinforcement learning folders may also contain slide images

## Prerequisites

### Python

- Python 3.11
- Anaconda or Miniconda
- JupyterLab or Jupyter Notebook

### R

- R
- RStudio is recommended
- R packages required by individual scripts

## Python setup

The repository includes an exported Conda environment named `ML_Algorithms`.

From the repository root:

```powershell
conda env create -f environment.yml
conda activate ML_Algorithms
```

If the environment name differs on your Conda installation, use:

```powershell
conda env list
```

To update an existing environment instead:

```powershell
conda env update --file environment.yml --prune
conda activate ML_Algorithms
```

If Conda is not available, create a virtual environment with the packages used by the notebooks:

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install jupyterlab numpy pandas matplotlib scikit-learn nltk apyori
```

The NLP notebook also downloads NLTK stopwords. Run this once in the active Python environment:

```powershell
python -c "import nltk; nltk.download('stopwords')"
```

## Run a Python example

Most notebooks read a data file by filename from the current working directory. Change into the section's `Python` folder before starting Jupyter.

Example:

```powershell
cd "Part 1 - Data Preprocessing\Python"
jupyter lab
```

Open `data_preprocessing_tools.ipynb`, then select **Run All** or run the cells in order.

Another example:

```powershell
cd "Part 3 - Classification\Section 14 - Logistic Regression\Python"
jupyter lab logistic_regression.ipynb
```

The notebooks may depend on a specific dataset already stored in the same folder. Do not move or rename the notebook and CSV files unless you also update the notebook's `read_csv` path.

## R setup

Install R and RStudio, then open an R console or RStudio terminal in the repository.

Install packages used across the R scripts:

```r
install.packages(c(
  "caTools",
  "ElemStatLearn",
  "randomForest",
  "ggplot2",
  "cluster",
  "arules",
  "tm",
  "SnowballC"
))
```

Some packages and scripts may require additional CRAN or system dependencies. Install only packages reported missing for the script you are running.

## Run an R example

R scripts read data files using relative paths, so set the working directory to the script's folder:

```r
setwd("D:/ML-Algorithms/Part 1 - Data Preprocessing/R")
source("data_preprocessing.R")
```

In RStudio, open the `.R` file and use **Session > Set Working Directory > To Source File Location** before running it.

When a script contains interactive or visualization output, run it from the first line to the end in RStudio. This is generally sufficient:

```r
source("Part 2 - Regression/Section 4 - Simple Linear Regression/R/simple_linear_regression.R")
```

## Notebook and script conventions

- Set random seeds where the scripts already provide them for reproducible splits and models.
- Run cells/scripts from top to bottom; later cells depend on earlier preprocessing.
- Data files are local to each section and are not downloaded at runtime, except for NLTK's stopword corpus.
- Generated plots appear in the notebook or R graphics device.

## Troubleshooting

### Dataset not found

The path in an example is relative to the process working directory. Open a terminal or RStudio in the example's `Python` or `R` directory, or update the `read_csv`/`read.csv` call to use the correct absolute or relative path.

### Missing Python package

Install it in the currently active Conda or virtual environment:

```powershell
python -m pip install <package-name>
```

### Missing R package

Install it from an R console:

```r
install.packages("<package-name>")
```

### NLTK stopwords not found

Activate the Python environment and download the data:

```powershell
python -c "import nltk; nltk.download('stopwords')"
```
