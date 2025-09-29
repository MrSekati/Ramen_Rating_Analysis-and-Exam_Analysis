# Exam & Ramen Data Analysis Projects

This repository contains two practical projects demonstrating **data analysis using Pandas** in Python:

1. **Exam Data Analysis** – `exams.csv`  
2. **Ramen Ratings Analysis** – `ramen-ratings.csv`  

Each project includes step-by-step tasks and questions to analyze the datasets.

---

## 1️⃣ Exam Data Analysis

**Dataset**  
[Kaggle – Exams](https://www.kaggle.com/datasets)  

**Notebook**  
`Exam_Analysis.ipynb`

**Tasks**
1. Read the CSV into a DataFrame and display the first five rows.  
2. Display basic information for the DataFrame and its columns using `info()`.  
3. Display statistical information for `math score`, `reading score`, and `writing score` columns using `describe()`.  
4. Group the data by `race/ethnicity` and display the mean scores.  
5. Display a single column as a **DataFrame** with bracket notation.  
6. Display a single column as a **Series** with bracket notation.  
7. Display a single column as a **Series** with dot notation.  
8. Display only rows for **females** with `math score >= 90`.

**Questions**
9. Does taking a **test preparation course** improve average scores?  
10. Which **gender** is better on average at math?  
11. Which gender is better on average at all three subjects? *(Hint: add a column with total score)*  
12. Does the **parents’ level of education** influence the average scores?

---

## 2️⃣ Ramen Ratings Analysis

**Dataset**  
[Kaggle – Ramen Ratings](https://www.kaggle.com/datasets/residentmario/ramen-ratings)  

**Notebook**  
`Ramen_Analysis.ipynb`

**Tasks**
1. Read the CSV into a DataFrame.  
2. Display the first five rows of data.  
3. Display the last five rows of data.  
4. Display statistical information for numeric columns using `describe()`.  
5. Display the number of **unique values** for each column.  
6. Display only rows where the country is **Vietnam**.  
7. Display only the `Brand` and `Style` columns.  
8. Display only the `Country` column.  
9. Display the data sorted by `Stars` from high to low.  
10. In the `Country` column, replace `"USA"` with `"United States"` and verify the change.

**Questions**
11. How many countries are represented in the data?  
12. Which three countries have the **highest average rating**?  
13. Which three countries have the **lowest average rating**?  
14. Which three countries have the **most brands**, and how many brands does each have?

---

## Project Structure
