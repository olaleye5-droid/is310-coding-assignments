# Exploring and Visualizing African-American Periodical Poetry (1900–1928)

## Project Overview

This project explores the African-American Periodical Poetry dataset, which contains poetry published in periodicals between 1900 and 1928.

The purpose of this project is to use exploratory data analysis (EDA) and data visualization to identify patterns in historical poetry publications, author representation, and publication venues.

## Research Questions

1. How did the number of recorded poetry publications change between 1900 and 1928?
2. Which authors are most frequently represented in the dataset?
3. Which periodicals contain the most recorded poetry?
4. What is the distribution of predominantly Black and predominantly White magazines in the collection?

## Dataset Information

**Dataset:** African-American Periodical Poetry (1900–1928)

**Creators:** Amardeep Singh and Kate Hennessey, Lehigh University

**Records:** 983

**Columns:** 15

The dataset includes information about:
- Poem titles and text
- Authors
- Publication months and years
- Publication venues
- Editors
- Poetry forms
- Author gender, when known
- Themes
- Publication locations
- Magazine types

## Tools and Technologies

- Python
- Pandas
- Altair
- Jupyter Notebook
- Visual Studio Code

## Project Contents

- `periodical-poetry-eda.ipynb` – Jupyter notebook containing the data exploration, analysis, and visualizations.
- `African-American-Periodical-Poetry_1900-1928-Created-by-Amardeep-Singh-and-Kate-Hennessey,-Lehigh-University.csv` – Original dataset.
- `README.md` – Project documentation.

## Analysis and Visualizations

The project includes:

1. **Publication Trends:** A bar chart examining the number of recorded poems by publication year.
2. **Author Representation:** A horizontal bar chart displaying the ten most frequently represented authors.

Additional analysis examines publication venues, magazine types, and missing values.

## Key Findings

- The dataset contains 983 poetry records.
- The year 1927 has the highest number of recorded poems, with 152.
- Langston Hughes is the most represented author, with 87 records.
- The Crisis is the most represented publication venue, with 275 records.
- Most records are associated with predominantly Black magazines.

## Limitations

Some columns contain substantial missing information. The Author Bio. column is entirely empty, while the themes and poetry form columns have many missing values.

The dataset represents a historical collection and should not be interpreted as a complete record of all African-American poetry published between 1900 and 1928.

## How to Run

1. Clone or download the repository.
2. Open the `pandas-eda` folder in Visual Studio Code.
3. Install the required libraries:

   `pip install pandas "altair[all]" jupyter`

4. Open `periodical-poetry-eda.ipynb`.
5. Select a Python kernel with the required libraries installed.
6. Run the notebook cells in order.

Keep the CSV file in the same folder as the notebook so the relative file path works.