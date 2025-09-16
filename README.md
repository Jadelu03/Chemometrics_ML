# Predicting Tilapia Quality: A Chemometrics Approach

## Project Goal
A small Tilapia farm wants to know if chemical water tests can replace a costly human taste panel for quality control. This project uses multivariate statistics and machine learning to find the answer.

## Key Questions Answered
1.  **Can chemical measures replace the panel?** -> Yes, a PLS-R model effectively predicts key taste scores from chemical data.
2.  **Do ponds/days influence quality?** -> Yes, statistical testing (KW-test) confirms both factors significantly influence taste and chemical readings.
3.  **Are the panelists in agreement?** -> A classification model could not accurately identify panelists, indicating low agreement. 

## Repository Structure
├── tilapia_quality_analysis.ipynb # Full analysis & storytelling
├── data/tilapia.csv # Data (synthetic!)
├── images/ # Folder for saved plots
└── README.md # This file


## Methodology
The analysis followed a structured workflow:
1.  **Exploratory Data Analysis (EDA):** Understood distributions and relationships.
2.  **Dimensionality Reduction (PCA):** Identified key patterns in taste and chemical data separately.
3.  **Regression Modeling (PLS-R, PCR):** Built models to predict taste from chemistry.
4.  **Statistical Testing:** Confirmed the significance of pond and day effects.
5.  **Classification:** Assessed the level of agreement between different taste panelists.

###  Key Takeaways for the Tilapia Farm:

*   **Don't Replace the Panel (Yet):** Current chemical water tests (Nitrite, Nitrate, Turbidity, Detritus) are not enough to predict taste.
*   **Do This Instead:** Clean ponds to reduce detritus (and thus soil flavor) and sample fish earlier to avoid flavor degradation.
*   **Next Steps:** Analyze for specific compounds like **Geosmin** and **2-MIB** to build a better predictive model.
*   **Panel Management:** The taste panel shows significant variability; training or calibration might be needed to improve agreement.

