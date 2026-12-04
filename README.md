# EDA_EXP_4   Titanic Survival Analysis using Univariate Analysis
## Name: Sri Jayakrishna E
## Reg no:212225240158

**Aim**

To perform univariate analysis on the Titanic dataset to understand the distribution and characteristics of individual variables (such as Age, Sex, Pclass, Fare, and Survived) and to draw insights about passengers and their survival patterns.


**Algorithm**

**1)Import Libraries:**

Load the required Python libraries (pandas, numpy, matplotlib, seaborn).

**2)Load the Dataset:**

Read the Titanic dataset from available sources (e.g., seaborn’s built-in Titanic dataset or a CSV file).

**3)Data Inspection:**

View the first few rows using head().

Get dataset summary using info() and describe().

**4)Handle Missing Data:**
Identify missing values using isnull().sum() and handle them appropriately (e.g., fill or drop).

**5)Univariate Analysis:**
Perform univariate analysis for each variable:

**Categorical Variables: (e.g., Sex, Pclass, Survived, Embarked)**
Use frequency tables and count plots.

**Numerical Variables: (e.g., Age, Fare)**
Use histograms, box plots, and summary statistics.

**6)Interpretation:**
Analyze distributions, central tendencies, and spread.
Identify patterns (e.g., more passengers in 3rd class, survival differences by gender).


**Program**


A. Data Understanding

```
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# Load Titanic dataset
df = sns.load_dataset('titanic')

# Display first 5 records
print("First 5 Records:")
print(df.head())

# Find dataset shape
print("\nDataset Shape:")
print(df.shape)

# Identify missing values
print("\nMissing Values:")
print(df.isnull().sum())
```

B. Categorical Variable Analysis

```
1. Distribution of the sex variable
print("Sex Distribution:")
print(df['sex'].value_counts())

2. Percentage of passengers who survived
print("\nSurvival Percentage:")
print(df['survived'].value_counts(normalize=True) * 100)

3. Passenger class with maximum passengers

print("\nPassenger Class Distribution:")
print(df['class'].value_counts())

print("\nClass with Maximum Passengers:")
print(df['class'].value_counts().idxmax())

4. Number of passengers embarked from each port

print("\nPassengers by Embarked Port:")
print(df['embarked'].value_counts())


5. Deck with the most passengers

print("\nPassengers by Deck:")
print(df['deck'].value_counts())

print("\nDeck with Maximum Passengers:")
print(df['deck'].value_counts().idxmax())
```

C. Numerical Variable Analysis
```
# Age histogram
plt.figure(figsize=(8, 5))

sns.histplot(df['age'].dropna(), bins=20, kde=True)

plt.title("Distribution of Passenger Age")
plt.xlabel("Age")
plt.ylabel("Number of Passengers")
plt.show()

# Calculate mean, median and range
print("Mean Age:", df['age'].mean())
print("Median Age:", df['age'].median())
print("Age Range:", df['age'].max() - df['age'].min())

```

2. Plot a boxplot for fare and identify outliers

```
plt.figure(figsize=(8, 5))

sns.boxplot(x=df['fare'])

plt.title("Boxplot of Passenger Fare")
plt.xlabel("Fare")
plt.show()
```
3. Plot the fare histogram

```

plt.figure(figsize=(8, 5))

sns.histplot(df['fare'], bins=30, kde=True)

plt.title("Distribution of Passenger Fare")
plt.xlabel("Fare")
plt.ylabel("Number of Passengers")
plt.show()
```

4. Compare mean and median for fare

```
print("Mean Fare:", df['fare'].mean())
print("Median Fare:", df['fare'].median())

```

**Output**

<img width="1110" height="763" alt="image" src="https://github.com/user-attachments/assets/3168ac9f-89db-4c3d-91b7-6adbff33c9fe" />

<img width="425" height="162" alt="image" src="https://github.com/user-attachments/assets/7dc64606-bc21-42ee-8723-66b4ce0fc84c" />
<img width="602" height="185" alt="image" src="https://github.com/user-attachments/assets/a3cf7b6b-b834-4f00-9e1e-8773dce546c1" />

<img width="535" height="347" alt="image" src="https://github.com/user-attachments/assets/d8ae3bbb-2999-4a81-a6cd-b7fd50557a6d" />

<img width="541" height="228" alt="image" src="https://github.com/user-attachments/assets/d60b0a6c-9df9-4d2f-b91e-36b3b8d93de8" />
<img width="506" height="397" alt="image" src="https://github.com/user-attachments/assets/eb8bfc7f-3f22-4f51-818c-bfd75d669f66" />

<img width="821" height="646" alt="image" src="https://github.com/user-attachments/assets/f9ea78f1-b4d2-4f8c-9e61-73407edcf013" />

<img width="815" height="537" alt="image" src="https://github.com/user-attachments/assets/e308349a-17cd-4e9e-b975-0c9d3f9a1b9d" />

<img width="887" height="748" alt="image" src="https://github.com/user-attachments/assets/a0d1fd56-79e6-4050-826c-d5ef4fe3a39b" />


**Result**


From the univariate analysis:

Majority of passengers were male and in 3rd class.

Around 38% survived, majority being females and higher-class passengers.

Age is right-skewed with most passengers aged 20–40 years.

Fare distribution shows a few high outliers for 1st class passengers.

Thus, univariate analysis helps understand the distribution and spread of each individual feature in the Titanic dataset before moving to bivariate or multivariate analysis.

Visualization:
Plot appropriate charts for each variable using Matplotlib/Seaborn.
