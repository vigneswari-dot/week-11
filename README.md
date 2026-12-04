# AUTOMOBILE DATA CLEANING AND ANALYSIS

## 1. Introduction
This project focuses on cleaning, preprocessing, and analyzing the Automobile dataset using Python. The main objective is to handle missing values, correct data types, create new features, and perform data analysis.

## 2. Objectives
- To understand and explore the Automobile dataset.
- To identify and handle missing values.
- To convert incorrect data types into suitable formats.
- To create new calculated features.
- To analyze automobile specifications based on body style and engine location.
- To prepare a clean dataset for further analysis.

## 3. Tools and Technologies Used
- **Programming Language:** Python
- **Platform:** Google Colab
- **Libraries:**
  - Pandas – Data manipulation and analysis.
  - NumPy – Numerical operations.
  - Matplotlib – Data visualization.
  - Seaborn – Statistical visualization.

## 4. Dataset Description
The Automobile dataset contains information about different vehicles and their technical specifications.

Important attributes include:
- Make
- Fuel Type
- Body Style
- Engine Location
- Horsepower
- Engine Size
- Curb Weight
- City MPG
- Highway MPG
- Price

## 5. Data Cleaning and Preprocessing

### 5.1 Loading the Dataset
The Automobile dataset is loaded using the Pandas library.

### 5.2 Data Exploration
- Displayed the first five records.
- Displayed the last five records.
- Checked dataset shape.
- Identified column names.
- Examined dataset information.
- Generated statistical summaries.

### 5.3 Handling Missing Values
- Replaced invalid '?' values with NaN.
- Identified missing values in each column.
- Converted selected columns into numeric format.
- Filled missing values using the median of each car manufacturer.
- Used the overall median for remaining missing values.

### 5.4 Data Type Conversion
Converted the following columns into appropriate data types:
- Horsepower
- Peak RPM
- Price
- Bore
- Stroke

## 6. Feature Engineering

### 6.1 Power-to-Weight Ratio
Created a new column called `power_to_weight_ratio`.

Formula:

Power-to-Weight Ratio = (Horsepower / Curb Weight) × 1000

### 6.2 Combined MPG
Created a new column called `combined_mpg`.

Formula:

Combined MPG = (City MPG + Highway MPG) / 2

These features help to understand vehicle performance and fuel efficiency.

## 7. Data Analysis

### 7.1 Body Style Analysis
Grouped the data based on body style and calculated the average:
- Horsepower
- Engine Size
- Curb Weight
- Price
- Combined MPG

### 7.2 Engine Location Analysis
Grouped the data based on engine location and calculated the average:
- Horsepower
- Engine Size
- Curb Weight
- Price

## 8. Data Validation
- Checked remaining missing values.
- Identified duplicate records.
- Displayed the final cleaned dataset.

## 9. Output
The cleaned dataset is saved as:

`automobile_cleaned.csv`

## 10. Conclusion
The Automobile dataset was successfully cleaned and analyzed using Python. Missing values were handled, data types were converted, and new features were created. Body style and engine location analysis were also performed. The final cleaned dataset is ready for further analysis and visualization.
