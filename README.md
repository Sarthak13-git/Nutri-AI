# 🥗 Calory – Intelligent Food Nutrition Calculator

**Calory** is a nutrition analysis system that identifies food items from natural-language inputs and calculates their nutritional values based on food quantity. It uses USDA FoodData Central data, semantic food retrieval and a nutrition calculation engine. It also incorporates machine learning regression models to predict calorie content using nutritional features.

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Problem Statement](#-problem-statement)
3. [Objectives](#-objectives)
4. [Key Features](#-key-features)
5. [System Workflow](#-system-workflow)
6. [Technology Stack](#-technology-stack)
7. [Dataset Description](#-dataset-description)
8. [Project Architecture](#-project-architecture)
9. [Implementation Details](#-implementation-details)
10. [Machine Learning Models](#-machine-learning-models)
11. [Model Performance](#-model-performance)
12. [Installation and Setup](#-installation-and-setup)
13. [Usage](#-usage)
14. [Example Output](#-example-output)
15. [Project Limitations](#-project-limitations)
16. [Future Scope](#-future-scope)
17. [Conclusion](#-conclusion)

---

## 📖 Project Overview

Calory simplifies nutritional analysis by allowing users to enter food names and quantities in natural language.

Instead of manually searching nutritional databases, the system identifies the most relevant food record, processes the quantity and calculates nutritional values.

For example:

**User Input:**
`boiled egg – 100 g`

**System Output:**
- Identified food item
- Calories
- Protein
- Carbohydrates
- Fat
- Fiber
- Sugar

The project combines semantic food retrieval, nutritional data processing and machine learning-based calorie prediction.

---

## ❗ Problem Statement

Finding nutritional information for different food items often requires searching multiple sources and manually checking quantities.

Some major challenges include:

- Food names entered by users may differ from names in nutritional databases.
- Different portion sizes make nutritional calculations difficult.
- Manually searching for nutritional information is time-consuming.
- Accurate nutritional calculations require standardized food records.
- Predicting calorie content from nutritional features requires an effective regression model.

Calory aims to address these challenges through an integrated food identification and nutrition calculation system.

---

## 🎯 Objectives

- Develop a natural-language-based food identification system.
- Build a structured nutritional knowledge base using USDA FoodData Central.
- Implement semantic food matching using Sentence Transformers.
- Extract food quantities and convert portions into grams.
- Calculate nutritional values based on food quantity.
- Implement machine learning regression models for calorie prediction.
- Compare model performance using appropriate evaluation metrics.

---

## ✨ Key Features

### 1. Natural Language Food Identification
Identifies food items from user queries using semantic similarity and food retrieval.

### 2. Semantic Food Retrieval
Uses Sentence Transformers and the `all-MiniLM-L6-v2` embedding model to identify relevant food records.

### 3. Quantity Processing
Processes food quantities and supports conversion of portion information into grams.

### 4. Nutrition Calculation
Calculates nutritional values for a specified food quantity.

### 5. Nutritional Analysis
Provides:
- Calories (kcal)
- Protein (g)
- Carbohydrates (g)
- Fat (g)
- Fiber (g)
- Sugar (g)

### 6. Machine Learning-Based Calorie Prediction
Uses regression algorithms to predict calories based on nutritional features.

### 7. Model Comparison
Compares Linear Regression, Decision Tree and Random Forest using MAE, RMSE and R² score.

---

## 🔄 System Workflow

```text
              USER INPUT
                   |
                   v
        Food Name + Quantity
                   |
                   v
          FOOD IDENTIFICATION
                   |
                   v
         Semantic Food Retrieval
                   |
                   v
        Best Matching Food Record
                   |
                   v
          QUANTITY PROCESSING
                   |
                   v
          Portion-to-Gram Conversion
                   |
                   v
          NUTRITION CALCULATION
                   |
                   v
       Calories, Protein, Carbs,
          Fat, Fiber and Sugar
                   |
                   v
             FINAL OUTPUT
```

### Machine Learning Workflow

```text
       USDA FOOD DATASET
                |
                v
        DATA PREPROCESSING
                |
                v
       FEATURE SELECTION
                |
                v
       INPUT FEATURES (X)
                |
                v
       MODEL TRAINING
                |
       +--------+---------+
       |        |         |
       v        v         v
     Linear   Decision  Random
   Regression   Tree    Forest
       |        |         |
       +--------+---------+
                |
                v
        MODEL EVALUATION
                |
                v
          CALORIE PREDICTION
```

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Dataset processing and manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Scikit-learn | Machine learning algorithms and evaluation |
| Sentence Transformers | Semantic text embeddings |
| all-MiniLM-L6-v2 | Text embedding model |
| USDA FoodData Central | Nutritional data source |
| Google Colab | Development and execution environment |

---

## 📊 Dataset Description

**Dataset Source:** USDA FoodData Central

The processed dataset contains:

| Attribute | Description |
|---|---|
| Total food records | 22,043 |
| Total columns | 18 |
| Selected ML input features | 5 |
| ML target variable | Calories |

### Machine Learning Features

| Feature | Description |
|---|---|
| protein_g | Protein content |
| carbs_g | Carbohydrate content |
| fat_g | Fat content |
| fiber_g | Fiber content |
| sugar_g | Sugar content |
| calories | Target variable |

The five nutritional features are used as model inputs, while calories are used as the regression target.

---

## 🏗️ Project Architecture

Calory consists of the following major components:

**1. Dataset Processing**
- Load nutritional records.
- Process food names and descriptions.
- Prepare structured food metadata.

**2. Food Knowledge Base**
- Store food information and nutritional attributes.
- Generate semantic embeddings.
- Support food retrieval through similarity matching.

**3. Food Identification**
- Accept natural-language food queries.
- Retrieve relevant food records.
- Select the best matching food item.

**4. Quantity Processing**
- Extract the specified quantity.
- Convert portion information into grams.

**5. Nutrition Calculation Engine**
- Retrieve nutritional values.
- Calculate values according to the requested quantity.
- Return the nutritional analysis.

**6. Machine Learning Module**
- Prepare input features and target values.
- Train regression models.
- Evaluate and compare model performance.

---

## ⚙️ Implementation Details

The project was developed in two major phases.

### CE-1: Core Nutrition Calculator

The initial implementation focused on building the nutritional calculation system.

Major tasks:
- Dataset loading and preprocessing.
- Food knowledge base preparation.
- Food identification and matching.
- Quantity extraction.
- Portion-to-gram conversion.
- Nutrition calculation engine.
- Integration of food identification and nutrition calculation.
- Testing natural-language food queries.

### CE-2: Machine Learning Implementation

The second phase extended the existing project by introducing machine learning.

Major tasks:
- Preparation of the ML dataset.
- Feature selection and target variable definition.
- Train-test splitting.
- Linear Regression implementation.
- Decision Tree Regression implementation.
- Random Forest Regression implementation.
- Cross-validation.
- Model performance comparison.
- Residual analysis.
- Feature importance analysis.
- Hyperparameter tuning exploration.

---

## 🤖 Machine Learning Models

Three regression algorithms were implemented.

### 1. Linear Regression

Linear Regression models the relationship between nutritional features and calorie content.

### 2. Decision Tree Regressor

Decision Tree Regression uses feature-based splits to predict calorie values.

### 3. Random Forest Regressor

Random Forest combines predictions from multiple decision trees to improve predictive performance.

### Hyperparameter Tuning

GridSearchCV was explored for Random Forest optimization. The tuning execution was interrupted, so no optimized-model result is reported.

---

## 📈 Model Performance

The models were evaluated using an 80:20 train-test split.

### Hold-Out Evaluation Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 5.7786 | 16.1929 | 98.82% |
| Random Forest | 1.3920 | 8.9405 | 99.64% |
| Decision Tree | 0.8591 | 8.7472 | 99.66% |

### Cross-Validation Results

Five-fold cross-validation was used to examine model consistency.

| Model | Mean CV R² | Standard Deviation |
|---|---:|---:|
| Linear Regression | 0.98795 | 0.01370 |
| Random Forest | 0.9657 | 0.0138 |
| Decision Tree | 0.9492 | 0.0202 |

### Evaluation Metrics

- **MAE:** Measures average absolute prediction error.
- **RMSE:** Measures prediction error while penalizing larger errors.
- **R² Score:** Measures how much variation in calorie values is explained by the model.
- **Cross-Validation R²:** Evaluates model performance across multiple data partitions.

### Key Observations

- Decision Tree achieved the best hold-out test performance.
- Decision Tree obtained the lowest MAE and RMSE.
- Linear Regression achieved the highest mean cross-validation R².
- Random Forest showed strong hold-out performance.

**Note:** Hold-out performance and cross-validation performance are different evaluation measures. The results should not be interpreted as proof of generalization to every food dataset.

---

## 💻 Installation and Setup

The project was developed using Google Colab.

### Step 1: Open Google Colab

Visit:

https://colab.research.google.com/

### Step 2: Upload the Project Notebook

Upload the existing Calory project notebook.

### Step 3: Install Required Libraries

If the required libraries are not already installed in your environment:

```python
!pip install pandas numpy matplotlib scikit-learn sentence-transformers
```

### Step 4: Load the Dataset

Load the processed USDA FoodData Central dataset using the file path configured in your notebook.

### Step 5: Execute Notebook Cells

Run the notebook sequentially to:
- Load the dataset.
- Prepare the food knowledge base.
- Initialize the embedding model.
- Implement food retrieval.
- Perform quantity processing.
- Calculate nutritional values.
- Train and evaluate regression models.

---

## 🚀 Usage

The integrated food analysis function accepts a food query and quantity.

Example:

```python
result = analyze_food("boiled egg", 140)

if result:
    print("Food:", result["matched_food"])
    print("Weight:", result["weight_g"], "g")
    print("Nutrition:", result["nutrition"])
else:
    print("Food identification or nutrition calculation failed.")
```

The final demonstration function can also be used:

```python
demo_calory("boiled egg", 100)
```

The function identifies the food item and displays its calculated nutritional values.

---

## 📋 Example Output

**Example Query:**

```text
Food: boiled egg
Quantity: 100 g
```

The system identifies the matching USDA food record:

```text
egg, whole, boiled or poached
```

Example nutritional reference values for this record:

| Nutrient | Value per 100 g |
|---|---:|
| Calories | 143 kcal |
| Protein | 12.4 g |

Other nutritional values are calculated and displayed by the integrated nutrition calculation function.

---

## ⚠️ Project Limitations

- Food matching depends on the quality and coverage of the underlying food database.
- Similar food names may sometimes produce incorrect matches.
- Portion conversion depends on available portion descriptions and weight information.
- Nutritional values are database-based estimates and may differ from actual prepared food.
- Machine learning performance depends on the dataset and its distribution.
- The high R² scores should be interpreted cautiously because similar or duplicate food records may affect evaluation.
- The current implementation is a research and educational prototype, not a substitute for professional dietary advice.

---

## 🔮 Future Scope

- Integrate a larger and more comprehensive nutritional database.
- Improve semantic food matching for regional food names and spelling variations.
- Enhance quantity extraction for cups, bowls, tablespoons and household measurements.
- Add barcode scanning for packaged food identification.
- Integrate food image recognition.
- Develop personalized meal recommendations.
- Improve calorie prediction using advanced regression techniques.
- Develop a user-friendly web or mobile application.
- Add daily calorie and nutrient tracking.

---

## 🏁 Conclusion

Calory demonstrates an integrated approach to food identification and nutritional calculation using natural-language queries.

By combining USDA FoodData Central, semantic food retrieval, quantity processing and a nutrition calculation engine, the system simplifies access to nutritional information.

The CE-2 extension introduces machine learning regression models to predict calorie content using nutritional features. The project demonstrates the application of semantic retrieval, data processing and machine learning in a practical nutrition-focused system.

---

## 👨‍💻 Project Information

**Project Name:** Calory

**Project Type:** Nutrition Analysis and Machine Learning

**Academic Project:** Chitkara University – CE-1 and CE-2

**Dataset Source:** USDA FoodData Central

**Development Environment:** Google Colab

**Machine Learning Task:** Regression – Calorie Prediction

---

## 📚 References

1. USDA FoodData Central – https://fdc.nal.usda.gov/
2. Sentence Transformers – https://www.sbert.net/
3. Scikit-learn Documentation – https://scikit-learn.org/
4. Pandas Documentation – https://pandas.pydata.org/docs/
5. NumPy Documentation – https://numpy.org/doc/
6. Matplotlib Documentation – https://matplotlib.org/stable/
