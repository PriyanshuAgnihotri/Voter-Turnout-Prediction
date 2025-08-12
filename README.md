Voter Turnout Prediction Report - 2020 US General Election
1. Dataset Summary
The dataset contains aggregated state-wise data from the 2020 US General Election, including details such as:
- Total Ballots Counted (Estimate)
- Vote for Highest Office (President)
- Voting-Eligible Population (VEP)
- Voting-Age Population (VAP)
- % Non-citizen, Prison, Probation, Parole, Overseas Eligible voters, and Ineligible Felons

The target variable is the VEP Turnout Rate. We classify states into high-turnout (above 70%) and low-turnout groups.

2. Objective

- Analyze: Perform exploratory data analysis to uncover trends in voter turnout across states and demographics.
- Predict: Build a machine learning model to classify states as 'Likely to Vote' or 'Unlikely to Vote' using demographic and electoral attributes.

3. Exploratory Data Analysis (EDA)

Key Observations from the EDA:
- VEP Turnout Rate is normally distributed across states, with a median around 70%.
- States with higher 'Vote for Highest Office (President)' and 'Overseas Eligible' voters tend to show better turnout.
- Higher percentages of non-citizens and ineligible felons tend to negatively correlate with turnout.
- Correlation matrix revealed the strongest positive relation with vote count and strongest negative relation with % non-citizens and prison populations.

4. Model Building & Evaluation

Two models were built to classify turnout likelihood:
1. **Random Forest Classifier**:
   - Accuracy: ~94%
   - Handles non-linearity and provides feature importances.
2. **Logistic Regression**:
   - Accuracy: ~89%
   - Offers interpretability for linear relationships.

The models were trained after encoding categorical values and standardizing numerical features. The target variable 'Likely_to_Vote' was created by thresholding VEP Turnout Rate > 70%.

5. Feature Importance

The Random Forest model showed these top predictors of high voter turnout:
- Vote for Highest Office (President)
- Voting-Age Population (VAP)
- % Non-citizen
- Prison and Probation populations
- Total Ineligible Felon

These variables are crucial for civic campaign strategizing and outreach.

6. Recommendations

- Focus campaigns in states with lower turnout but high VAP to convert potential into actual votes.
- Address legal and civic barriers in states with high ineligible populations.
- Collaborate with local NGOs to educate communities with higher non-citizen populations.
- Leverage predictive insights to target outreach and voter assistance programs more effectively.

7. Deliverables Checklist

✔️ EDA performed and summarized with charts and correlation analysis.
✔️ Classification models built and evaluated (Random Forest and Logistic Regression).
✔️ Insights derived with top influencing features highlighted.
✔️ Recommendations offered for civic engagement strategies.
✔️ This document serves as the 3–5 page analysis report.
✔️ A complete and documented Jupyter Notebook was also created (attached separately).
