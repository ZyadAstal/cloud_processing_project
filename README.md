# Cloud-Based Distributed Data Processing Service

## Project Description
This project is a cloud-based data processing service using **PySpark** on **Google Colab**. Users can upload datasets (CSV, JSON, TXT, PDF) and analyze them in a distributed way.

## Features
- **File Upload & Conversion**: Upload files and convert them to Spark DataFrames.
- **Data Validation**: Validate data and show column information, missing values, and unique counts.
- **Machine Learning Jobs**: Run 4 machine learning jobs on the data:
  - Linear Regression
  - KMeans Clustering
  - Logistic Regression
  - FP-Growth (frequent itemsets extraction)
- **Performance Testing**: Test KMeans performance with different nodes (1, 2, 4, 8) and calculate **Speedup** and **Efficiency**.
- **Cloud Storage**: Save all results directly to Google Drive.

## Requirements
- Python 3.x
- PySpark
- Google Colab
- Python libraries: `pandas`, `pdfplumber`, `google.colab`

## How to Run
1. Open the project in **Google Colab**.
2. Run the cells in order.
3. Mount **Google Drive** when prompted.
4. Upload the dataset you want to analyze.
5. Results will be automatically saved to:
   `/content/drive/MyDrive/ColabResults`

## Notes
- The project works best with large datasets to test Spark’s distributed processing.
- Supports most common file types and results can be viewed directly in Colab or downloaded from Drive.


