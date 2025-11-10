# Smarter Insurance Claim Investigations


## Project Overview

This project applies AI and machine learning to optimize insurance claim investigations by making smarter, data-driven decisions on whether to conduct on-site, desk, or no investigations. The goal is to balance accuracy and cost, reducing unnecessary expenses and improving overall efficiency. Since investigations are essential to prevent fraud and errors but are often time-consuming and costly, this system aims to streamline the process and enhance decision-making through intelligent automation.

## Objectives

- Identify inefficiencies in current investigation decisions  
- Build a predictive model for claim outcomes  
- Use optimization methods to choose the best investigation type  
- Recommend strategies to reduce costs and improve processes  


## Methodology

1. **Data Analysis**  
   - Explored and cleaned claim, payment, and customer datasets  
   - Found data issues such as unrealistic dates and birth years  
   - Designed new features: saving metric, claim-payment gap, time delay, customer age, investigation cost, and file type  

2. **Feature Selection**  
   - Used correlation analysis, ANOVA, and one-hot encoding  
   - Applied LassoCV to select key features  
   - Selected variables included claimed_amount, investigation_cost, and several categorical indicators  

3. **Modeling**  
   - Tested Linear Regression, Random Forest, XGBoost, LightGBM, and CatBoost models  
   - The LightGBM model performed best, with an R² score of 0.742  

4. **Optimization**  
   - Used a Genetic Algorithm to maximize total savings  
   - The loss function was based on the custom saving metric  
   - Produced an optimized list of investigation types for all claims  

## Results and Impact

| Metric | Before Optimization | After Optimization | Improvement |
|--------|---------------------|--------------------|-------------|
| Total Saving (€) | 212,374 | 682,708 | More than 3× higher |
| Cost Reduction (if all on-site → desk) | — | €2.97M (20%) | — |



## Achievements

- Designed a custom cost–benefit metric called "saving"  
- Built a high-performing LightGBM model (R² = 0.742)  
- Used a Genetic Algorithm that tripled the total savings  
- Identified cost reduction opportunities of up to €2.97M
- The solution reduced costs and speeds up claim handling, delivered practical and explainable insights for business improvement

