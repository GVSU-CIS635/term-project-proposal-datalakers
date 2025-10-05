# Data Lakers: Disease Prediction from Symptoms

## Overview

The Data Lakers project is a data analysis and disease prediction initiative for the CIS 635 course at Grand Valley State University. The primary goal of this project is to utilize a dataset mapping diseases to their associated symptoms in order to explore disease-symptom relationships and develop foundational tools for predicting diseases based on symptom input.

## Dataset

The project uses a comprehensive dataset sourced from [Columbia University's Disease Symptom Knowledge Base](http://people.dbmi.columbia.edu/~friedma/Projects/DiseaseSymptomKB/index.html). This dataset contains rows mapping each disease to its symptoms, along with the frequency of disease occurrences.

## Project Workflow

1. **Data Acquisition & Preparation**:  
   - Data is imported from the source and organized in a structured format (`raw_data.xlsx`).
   - The data is cleaned, including filling missing values and normalizing disease/symptom names.

2. **Exploratory Data Analysis (EDA)**:  
   - Statistical and visual analysis is performed to understand disease and symptom distributions.
   - Relationships between diseases and symptoms are mapped for pattern discovery.

3. **Disease-Symptom Mapping**:  
   - Diseases are associated with their respective symptoms using dictionary structures.
   - The frequency of symptoms for each disease is analyzed.

4. **Potential Applications**:  
   - Laying the groundwork for predictive modeling (e.g., predicting possible diseases given a set of symptoms).

## Technologies Used

- Python (Pandas, NumPy, Seaborn, Matplotlib)
- Jupyter Notebook

## Getting Started

1. Download the dataset from the [source](http://people.dbmi.columbia.edu/~friedma/Projects/DiseaseSymptomKB/index.html) and save it as `raw_data.xlsx`.
2. Open and run the Jupyter Notebook (`Data_Lakers_EDA_Code.ipynb`) to perform data cleaning, EDA, and disease-symptom mapping.

## Project Status

This project currently focuses on data cleaning and exploratory analysis.

## Contributors

- Data Lakers Team (Fall 2024, CIS 635, GVSU)

## License

This project is for educational purposes as part of CIS 635 at GVSU.
