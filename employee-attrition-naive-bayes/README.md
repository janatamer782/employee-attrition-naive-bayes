**Employee Attrition Prediction using Naive Bayes**



A Data Mining and Machine Learning project focused on preprocessing employee HR records and building a \*\*Naive Bayes\*\* classification model to predict employee attrition (Yes / No).





**Project Overview**



Employee turnover is a critical challenge for organizations. In this project, raw HR data was cleaned, transformed, and discretized using \*\*Google Colab\*\* (Python), then exported into a structured ARFF format (employee\_attrition\_processed.arff) to train and evaluate a \*\*Naive Bayes\*\* classifier.





**Dataset \& Features**



The processed dataset (Employee\_Attrition) contains categorical and ordinal attributes prepared for classification modeling:



\* \*\*Age:\*\* Categorized into `Young`, `Middle`, and `Senior`

\* \*\*OverTime:\*\* Indicates whether the employee works overtime (Yes, `No`)

\* \*\*JobSatisfaction:\*\* Ordinal satisfaction rating (1, `2`, `3`, `4`)

\* \*\*MonthlyIncome:\*\* Discretized into `Low`, `Medium`, and `High`

\* \*\*YearsAtCompany:\*\* Grouped into tenure tiers (`New`, `Experienced`, `Long-term`)

\* \*\*Attrition (Target Variable):\*\* Indicates whether the employee left the company (`Yes`, `No`)





&#x20;**Workflow \& Methodology**



1\. \*\*Data Preprocessing (Google Colab):\*\*

&#x20;  \* Handled and cleaned raw HR records.

&#x20;  \* Selected relevant attributes influencing employee turnover.

&#x20;  \* Applied discretization/binning to convert continuous variables (`Age`, `MonthlyIncome`, `YearsAtCompany`) into meaningful categories.

&#x20;  \* Exported the cleaned dataset into `.arff` format (`employee\_attrition\_processed.arff`).



2\. \*\*Classification Modeling:\*\*

&#x20;  \* Applied the \*\*Naive Bayes\*\* classification algorithm to predict `Attrition`.

&#x20;  \* Evaluated model performance and analyzed feature relationships with employee turnover.







&#x20;**Repository Structure**



1\) README.md

2\) employee\_attrition\_processed.arff    # Preprocessed dataset ready for modeling

3\) preprocessing\_and\_model.ipynb        # Google Colab notebook (preprocessing \& Naive Bayes)

4\) raw-data/                            # Original raw dataset 







**Tools \& Technologies**

Python (Pandas, NumPy, Scikit-learn)



Google Colab



ARFF / Weka (for dataset formatting and classification verification)



**Results**

Successfully transformed raw employee data into a clean, structured classification dataset.



Built a Naive Bayes classifier capable of predicting employee attrition patterns 











