# NutriAI — AI-Based Nutrition Analysis & Personalized Meal Planning

## Problem Statement

Understanding the nutritional value of food usually requires searching through
different food databases and manually calculating calories and nutrients based
on the quantity consumed.

NutriAI aims to develop an AI-based nutrition system that can understand
natural-language food inputs such as:

- "2 rotis and 2 eggs"
- "2 small rotis, 2 medium rotis and 1 egg"
- "250 ml milk and 1 banana"

The system will use a trusted nutrition dataset and AI-based techniques to
retrieve relevant food information and calculate nutrition according to the
quantity consumed.

This Evaluation 1 focuses on dataset understanding, data cleaning,
exploratory data analysis, feature selection, categorical encoding, and
feature engineering.

---

## Dataset

**Dataset:** USDA FoodData Central — FNDDS 2021–2023

**Project Dataset File:** `nutriai_foods.csv`

**Dataset Size:** 22,083 rows × 11 columns (raw/unclean project dataset)

**Target Column:** `calories`

### Features

The dataset contains nutritional information for different food items and
their portion information.

### Numerical Features

- `carbs_g` — Carbohydrates in grams
- `calories` — Energy value in kcal
- `fiber_g` — Dietary fiber in grams
- `protein_g` — Protein in grams
- `sodium_mg` — Sodium in milligrams
- `sugar_g` — Total sugar in grams
- `fat_g` — Total fat in grams
- `portion_weight_g` — Portion weight in grams

### Categorical/Text Features

- `food_name` — Name of the food item
- `portion_description` — Description of the food portion

### Identifier

- `fdc_id` — USDA FoodData Central food identifier

The dataset contains nutritional values and portion information obtained from
the USDA FoodData Central database.

---

## What's Been Done So Far

### 1. Dataset Loading

- Loaded the NutriAI nutrition dataset.
- Inspected the first few records.
- Checked dataset shape and structure.
- Verified column names and data types.

### 2. Dataset Information

- Checked the number of records and features.
- Identified numerical and categorical/text columns.
- Examined the data types of each feature.

### 3. Missing Value Analysis

Missing values were checked across all columns.

The raw project dataset contained:

- 3 records with missing food/nutritional information
- 37 records with missing portion descriptions/weights
- 95 total missing values across the dataset

Missing-value analysis was performed before cleaning the dataset.

### 4. Duplicate Record Analysis

Duplicate records were checked using the complete dataset.

No exact duplicate rows were found in the raw project dataset.

### 5. Data Cleaning

The dataset was cleaned by:

- Removing records with missing food names
- Removing records with missing nutritional values
- Removing records with missing portion information
- Removing invalid or zero portion weights
- Removing negative nutritional values
- Cleaning and standardizing text fields
- Converting numerical columns to appropriate numeric data types
- Validating the cleaned dataset

After cleaning:

**22,083 → 22,043 records**

A total of **40 records were removed**, resulting in approximately **99.82% data retention**.

The cleaned dataset contains no missing values, duplicate rows, or negative
nutritional values in the selected features.

---

## Exploratory Data Analysis

Exploratory Data Analysis (EDA) was performed to understand the distribution
and relationships between nutritional features.

### Visualizations Created

- Calories Distribution
- Protein Distribution
- Carbohydrate Distribution
- Fat Distribution
- Fiber Distribution
- Sugar Distribution
- Sodium Distribution
- Nutrient Correlation Heatmap
- Calories vs Protein
- Top Food Records

### Key Observations

#### Calories

Most food records contain low to moderate calorie values, while a smaller
number of records have considerably higher calorie values.

#### Protein

Protein values are generally concentrated at lower to moderate levels, with
some high-protein food records.

#### Carbohydrates

Carbohydrate values show a wide range across different food items.

#### Fat

Fat values show a broad distribution, with some food records containing very
high fat values.

#### Fiber

Most food records contain relatively low amounts of fiber, while some
food items contain considerably higher fiber values.

#### Sugar

Sugar values vary considerably between food items, with many records having
low sugar values and some foods having very high sugar values.

#### Sodium

Sodium shows a wide distribution. Some food records contain substantially
higher sodium levels than the majority of the dataset.

#### Nutrient Correlation

The correlation analysis shows that:

- Calories have a strong positive relationship with fat.
- Calories have a moderate positive relationship with carbohydrates.
- Carbohydrates and sugar also show a positive relationship.
- Protein has a moderate relationship with calories.
- Nutritional features do not all have the same relationship with calories.

These relationships help in understanding which nutritional features may be
useful for future nutrition prediction and analysis.

---

## Feature Selection

For the next stage of the project, nutritional features were selected as
input variables.

### Input Features (X)

```text
protein_g
carbs_g
fat_g
fiber_g
sugar_g
sodium_mg
portion_weight_g