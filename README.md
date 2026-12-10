# Electricity_Consumption_dbscan
Machine Learning project using DBSCAN clustering to analyse electricity consumption patterns across Indian states and identify unusual consumption records using unsupervised learning. 
Project Overview

This project analyses electricity consumption patterns across different Indian states using DBSCAN (Density-Based Spatial Clustering of Applications with Noise), an unsupervised machine learning algorithm.

The main objective is to group similar electricity consumption patterns and identify unusual observations using density-based clustering.

Objectives

Analyse electricity consumption patterns across Indian states.

Apply DBSCAN clustering to electricity consumption data.

Identify Core Points, Border Points and Noise Points.

Detect unusual electricity consumption patterns.

Visualize clustering results using graphs.

Understand how different epsilon (eps) values affect clustering.

Machine Learning Algorithm

DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

DBSCAN is an unsupervised machine learning algorithm that groups data points based on their density.

It identifies three types of points:

Core Points: Points with a sufficient number of neighbouring points.

Border Points: Points that belong to a cluster but do not have enough neighbours of their own.

Noise Points: Points that do not belong to any cluster.

Dataset

The project uses the dataset_tk.csv dataset.

Total Records: 503

Total Columns: 34

Numerical Features: 33

Date Column: Unnamed: 0

The dataset contains electricity consumption values for different Indian states and regions.

Technologies Used

Python

Pandas

NumPy

Matplotlib

Scikit-learn

Jupyter Notebook / Google Colab

Project Workflow

Import the required libraries.

Load the electricity consumption dataset.

Select numerical features.

Standardize the data using StandardScaler.

Apply DBSCAN clustering.

Identify Core, Border and Noise Points.

Generate a K-Distance Plot to help select epsilon.

Compare clustering results using different epsilon values.

Visualize the results using PCA.

Save the final clustering results.

Installation

Install the required Python libraries:

pip install pandas numpy matplotlib scikit-learn

How to Run

Clone or download this repository.

Place dataset_tk.csv in the project folder.

Open the Python notebook or script.

Install the required libraries.

Run the code cells or Python script.

Expected Results

Electricity consumption clusters.

Core, Border and Noise point identification.

K-Distance Plot.

DBSCAN clustering visualizations.

Identification of unusual consumption records.

Final clustered dataset.

Conclusion

This project demonstrates how unsupervised machine learning can be used to analyse electricity consumption patterns across Indian states.

By applying DBSCAN, we can identify groups of similar consumption patterns and detect unusual observations without using predefined labels.
