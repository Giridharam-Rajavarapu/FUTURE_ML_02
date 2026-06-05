# Customer Support Ticket Classification & Priority Prediction System

## Overview

This project develops a Machine Learning-based Customer Support Ticket Classification and Priority Prediction System. The goal is to automatically analyze customer support tickets, categorize them into appropriate support departments, and assign priority levels to help support teams respond efficiently.

The system reduces manual effort, improves ticket routing, prioritizes critical issues, and enhances customer satisfaction.

---

## Problem Statement

Organizations receive hundreds or thousands of customer support tickets daily through emails, web forms, and support portals.

Common challenges include:

* Manual ticket sorting is time-consuming
* Critical issues may be delayed
* Incorrect ticket routing increases resolution time
* Growing ticket backlogs reduce customer satisfaction

This project addresses these challenges by automatically classifying support tickets and predicting their priority levels using Natural Language Processing (NLP) and Machine Learning.

---

## Objectives

The system is designed to:

* Read customer support ticket descriptions
* Automatically classify tickets into categories
* Predict ticket priority levels
* Reduce manual ticket processing
* Improve support team productivity
* Enhance customer experience

---

## Dataset

**File:** `customer_support_tickets.csv`

### Dataset Features

| Column             | Description                |
| ------------------ | -------------------------- |
| Ticket Description | Customer issue description |
| Ticket Type        | Ticket category label      |
| Ticket Priority    | Priority level label       |

### Sample Categories

* Billing Inquiry
* Technical Issue
* Cancellation Request
* Product Inquiry
* Refund Request
* Account Access
* Service Outage

### Sample Priorities

* Critical
* High
* Medium
* Low

---

## Project Workflow

### 1. Data Collection

Load customer support ticket data from CSV.

### 2. Data Cleaning

Text preprocessing includes:

* Convert text to lowercase
* Remove special characters
* Remove extra spaces
* Prepare text for feature extraction

### 3. Feature Extraction

Convert ticket text into numerical features using:

**TF-IDF (Term Frequency–Inverse Document Frequency)**

This helps Machine Learning models understand important words and patterns in support tickets.

### 4. Ticket Type Classification

Train a classification model to predict the ticket category.

Example:

**Input Ticket**

```text
Unable to access my account after password reset.
```

**Predicted Category**

```text
Account Access
```

### 5. Priority Prediction

Train a separate classification model to predict urgency.

Example:

**Input Ticket**

```text
Website is completely down and customers cannot login.
```

**Predicted Priority**

```text
Critical
```

### 6. Model Evaluation

Evaluate performance using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## Technologies Used

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Regular Expressions (re)

### Machine Learning Techniques

* TF-IDF Vectorization
* Multinomial Naive Bayes Classification

---

## Visualizations

### Ticket Type Distribution

Displays the frequency of different ticket categories.

### Priority Distribution

Shows the percentage of Critical, High, Medium, and Low priority tickets.

### Confusion Matrix

Visualizes classification performance and prediction accuracy.

---

## Machine Learning Models

### Ticket Classification Model

**Algorithm:**

```text
Multinomial Naive Bayes
```

Purpose:

* Predict ticket category
* Route tickets to correct support teams

### Priority Prediction Model

**Algorithm:**

```text
Multinomial Naive Bayes
```

Purpose:

* Identify urgent tickets
* Prioritize support resources

---

## Model Evaluation Metrics

### Accuracy

Measures overall prediction correctness.

### Precision

Measures how many predicted labels are correct.

### Recall

Measures how many actual labels are correctly identified.

### F1-Score

Balances Precision and Recall.

### Confusion Matrix

Provides detailed classification performance.

---

## Sample Output

### New Ticket Example

**Input**

```text
Payment was deducted twice from my account.
```

**Output**

```text
Predicted Type:
Billing Inquiry

Predicted Priority:
High
```

---

## Business Benefits

### Faster Ticket Routing

Automatically directs tickets to appropriate departments.

### Reduced Manual Work

Support agents spend less time sorting tickets.

### Improved Response Time

Critical issues receive immediate attention.

### Better Resource Allocation

Teams can prioritize workload effectively.

### Higher Customer Satisfaction

Faster resolution leads to improved customer experience.

---

## Business Use Cases

### SaaS Companies

Automatically categorize technical support requests.

### E-commerce Platforms

Handle billing, refund, and delivery complaints.

### IT Helpdesks

Prioritize system outages and access issues.

### Enterprise Support Teams

Manage large-scale customer service operations.

---

## Project Outputs

The system generates:

* Ticket category predictions
* Priority level predictions
* Performance evaluation metrics
* Confusion Matrix visualization
* Ticket distribution analysis
* Priority distribution analysis
* Classified ticket report (`classified_tickets.csv`)

---

## How to Run

### Install Dependencies

```bash
pip install pandas numpy matplotlib scikit-learn
```

### Run the Project

```bash
python ticket_classification.py
```

### Output Files

```text
classified_tickets.csv
```

Contains:

* Ticket Description
* Predicted Ticket Type
* Predicted Priority

---

## Future Enhancements

* Support for multilingual tickets
* Deep Learning models (LSTM, BERT)
* Real-time ticket classification API
* Sentiment analysis integration
* Automated ticket assignment to agents
* Power BI Dashboard integration
* Ticket resolution time prediction

---

## Conclusion

This project demonstrates how Natural Language Processing (NLP) and Machine Learning can automate customer support operations. By classifying tickets and predicting priority levels, the system helps organizations reduce response times, improve support efficiency, and enhance customer satisfaction. The solution serves as a practical decision-support system widely applicable in SaaS platforms, enterprise helpdesks, e-commerce businesses, and customer service operations.
