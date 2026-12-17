# Texas Employee Salary Prediction (PRCP-1024)

Capstone 1 of the DataMites internship. One Jupyter notebook: data analysis, a salary prediction model, model comparison and a challenges report.

## The problem

The data has the salary records of positions at all 113 agencies of the Texas state government (149,481 records). The goal is to help the Texas state government team know the payroll information of its employees. The notebook:

- prepares a data analysis report (Task 1)
- builds a model that predicts yearly pay (Task 2)
- answers three questions (Task 3): who the salary outliers are, where managers and employees have the biggest pay gaps, and how pay and head-count changed over time
- compares several models and picks the best one for production
- reports the challenges, the technique used and the reason

## Data

The data file (`salary.csv`) is **not in this repo**. It has the real names of state employees, so I do not upload it. The salary records were obtained by the Texas Tribune from the state comptroller under the Texas Public Information Act, and the download link is in the project brief (PRCP-1024). To run the notebook, download it and put `salary.csv` in the same folder as the notebook.

## How to run

I ran it on my own computer in JupyterLab, with an Anaconda environment (Windows). The libraries are in `requirements.txt` (Anaconda already has most of them).

```
pip install -r requirements.txt
jupyter lab
```

Open `PRCP-1024_Texas_Salary_Prediction.ipynb`, then Restart & Run All. The tree models take a few minutes. On some Windows setups, joblib prints a harmless `wmic` message when it counts the CPU cores. It does not change the results.

## What I did

1. Chose yearly pay (ANNUAL) as the target and left out the pay columns that give the answer away (MONTHLY, HRLY RATE, summed_annual_salary).
2. Cleaned the data: a hire date read as 2068 instead of 1968, extra spaces in text, one wrong STATUS label.
3. Analysed pay: general story, outliers (IQR rule), manager vs employee pay (the manager flag is built from job title words, never from pay), change by hire year, gender and ethnicity gaps (described only, not used as model inputs).
4. Split the data 80/20 first, then grouped rare job titles and one-hot encoded agency, title and status, using the train rows only.
5. Compared a baseline (median pay for everyone), Ridge, Linear Regression, Random Forest and Gradient Boosting on the same test rows.

## Results (test rows)

| Model | MAE ($) | RMSE ($) | R2 |
|---|---|---|---|
| Random Forest (tuned) | 3,473.19 | 8,462.84 | 0.89 |
| Linear Regression | 3,681.05 | 8,198.54 | 0.90 |
| Ridge | 3,720.20 | 8,252.66 | 0.89 |
| Gradient Boosting (tuned) | 3,784.96 | 9,687.12 | 0.85 |
| Baseline (median) | 15,873.08 | 26,043.65 | -0.06 |

I chose **Random Forest (tuned)** for production: lowest MAE and a smaller typical miss ($1,315.29 vs $1,734.87 for Linear Regression).

## Limits

- The scores come from one train/test split, and the top two models differ by only about $208 in MAE.
- The data is one snapshot from 2020 with cash pay only, so the model learned 2020 pay and says nothing about total compensation.
- Records with a rare job title and pay above $100,000 have the largest errors.
- Gender and ethnicity gaps are raw gaps. They do not show unfair treatment.

## Author

Rishi Jitendrakumar Prajapati
