# 🥗 Nutri AI – Intelligent Food Nutrition Calculator

**Nutri AI** is an intelligent nutrition analysis system that identifies food items from natural-language queries and calculates their nutritional values based on food quantity. The system uses USDA FoodData Central, semantic food retrieval, Sentence Transformers and machine learning regression models to simplify nutritional analysis and calorie prediction.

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
9. [Implementation](#-implementation)
10. [Machine Learning Models](#-machine-learning-models)
11. [Model Performance](#-model-performance)
12. [Installation and Setup](#-installation-and-setup)
13. [Usage](#-usage)
14. [Example](#-example)
15. [Project Limitations](#-project-limitations)
16. [Future Scope](#-future-scope)
17. [Conclusion](#-conclusion)
18. [References](#-references)

---

## 📖 Project Overview

Finding nutritional information for different food items can be time-consuming. Users often need to search databases manually, identify the correct food item and calculate nutritional values according to serving size.

Nutri AI simplifies this process by allowing users to enter food names and quantities in natural language.

The system:
- Identifies the food item using semantic retrieval.
- Retrieves the most relevant food record.
- Processes the requested quantity.
- Calculates nutritional values.
- Uses machine learning models to predict calorie content.

**Example input:**

`boiled egg, 100 g`

**Expected output includes:**
- Matched food item
- Calories
- Protein
- Carbohydrates
- Fat
- Fiber
- Sugar

---

## ❗ Problem Statement

Traditional nutritional analysis often requires users to manually search for food items and calculate nutritional values.

Major challenges include:

- Food names entered by users may differ from database descriptions.
- Similar food items can have different nutritional compositions.
- Different serving sizes make nutritional calculations difficult.
- Manual nutritional lookup is time-consuming.
- Predicting calorie content from nutritional features requires an appropriate machine learning approach.

Nutri AI addresses these challenges through semantic food identification, quantity processing and automated nutritional calculation.

---

## 🎯 Objectives

- Develop a natural-language-based food identification system.
- Build a structured nutritional knowledge base using USDA FoodData Central.
- Implement semantic food matching using Sentence Transformers.
- Extract food quantities and convert portions into grams.
- Calculate nutritional values based on food quantity.
- Implement machine learning regression models for calorie prediction.
- Compare regression models using appropriate evaluation metrics.

---

## ✨ Key Features

### 1. Natural Language Food Identification
Identifies food items from user queries written in everyday language.

### 2. Semantic Food Retrieval
Uses Sentence Transformers and the `all-MiniLM-L6-v2` embedding model to find relevant food records.

### 3. Food Matching
Ranks retrieved food records and selects the most relevant matching item.

### 4. Quantity Processing
Processes food quantities and supports portion-to-gram conversion using available portion information.

### 5. Nutrition Calculation
Calculates nutritional values according to the selected food item and requested quantity.

### 6. Nutritional Analysis
Provides:
- Calories (kcal)
- Protein (g)
- Carbohydrates (g)
- Fat (g)
- Fiber (g)
- Sugar (g)

### 7. Machine Learning-Based Calorie Prediction
Uses regression models to predict calories from nutritional features.

### 8. Model Evaluation
Compares machine learning models using MAE, RMSE, R² score and cross-validation.

---

## 🔄 System Workflow

### Nutrition Calculation Workflow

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
| Python | Core
