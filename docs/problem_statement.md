# Problem Statement — PRCP-1000 Portuguese Bank

**Task 1:** Prepare a complete data analysis report on the given data.

**Task 2:** Create a predictive model which will help the bank marketing team know which
customer will buy the product.

**Task 3:** Suggestions to the bank marketing team to make customers buy the product.

## Dataset

Direct phone call marketing campaigns aimed at promoting term deposits among existing
customers, by a Portuguese banking institution, May 2008 – November 2010.

**Domain:** Finance / Banking

Use `Data > bank-additional > bank-additional-full.csv` for this use case.

## Attribute Information

**Input variables:**
1. age (numeric)
2. job — type of job (categorical)
3. marital — marital status (categorical; 'divorced' includes widowed)
4. education (categorical)
5. default — has credit in default? (categorical)
6. housing — has housing loan? (categorical)
7. loan — has personal loan? (categorical)

*Related to the last contact of the current campaign:*

8. contact — communication type (cellular/telephone)
9. month — last contact month
10. day_of_week — last contact day
11. duration — last contact duration in seconds. **Important:** highly affects the target
    (duration=0 → y='no'), but isn't known before a call is made — include only for
    benchmarking, discard for a realistic predictive model.

*Other attributes:*

12. campaign — number of contacts during this campaign
13. pdays — days since last contact from a previous campaign (999 = not previously contacted)
14. previous — number of contacts before this campaign
15. poutcome — outcome of the previous campaign

*Social and economic context attributes:*

16. emp.var.rate, 17. cons.price.idx, 18. cons.conf.idx, 19. euribor3m, 20. nr.employed

**Output variable:** 21. y — has the client subscribed a term deposit? (yes/no)

## Deliverables

- Model Comparison Report — performance of multiple models with a production recommendation
- Report on Challenges Faced — data challenges and techniques used, with reasoning

All tasks completed in a single Jupyter notebook.
