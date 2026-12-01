# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## Aim:

To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems using an existing third-year engineering project. To analyse how prompt clarity and structure influence the quality, accuracy, completeness, and usefulness of AI-generated solutions.

## AI Tools Required:

- ChatGPT
- Google Gemini
- Python
- FastAPI
- Pandas
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Experiment Overview:

In this experiment, an engineering problem from the project titled **"AI-Based Drug Supply Chain Disruption Prediction for Government Hospitals"** is selected.

The same problem is given to AI tools using different prompting techniques. The generated responses are compared based on relevance, accuracy, completeness, clarity, feasibility, and usefulness.

The experiment demonstrates how different prompting techniques can improve the quality of AI-generated engineering solutions.

## 1. Project Title:

**AI-Based Drug Supply Chain Disruption Prediction for Government Hospitals**

### Problem Statement:

Government hospitals may experience medicine shortages due to supplier delays, transportation problems, unexpected demand, and poor inventory management. These disruptions can affect patient care and hospital operations.

The proposed system uses machine learning to predict potential supply chain disruptions by analysing hospital inventory, supplier information, and other relevant factors. It helps hospital administrators identify risks and take preventive action.

## 2. Selected Engineering Scenario:

Develop an AI-based system that predicts the risk of medicine supply chain disruptions in government hospitals.

### Main Objectives:

- Predict potential medicine supply chain disruptions.
- Monitor hospital inventory and medicine availability.
- Identify low-stock and expiring medicines.
- Analyse supplier and order-related information.
- Generate early warnings for possible shortages.
- Help hospital administrators make better inventory decisions.

## 3. Base Prompt (Naive Prompt):

"Create an AI-based system to predict medicine supply chain disruptions in government hospitals."

### Expected Output:

The AI suggests developing a machine learning system that analyses medicine inventory and supplier information to predict possible shortages. It may recommend using historical data, classification algorithms, and a dashboard to display disruption risks.

## 4. Improved Prompts Using Different Prompting Techniques:

### Technique 1 – Straightforward Prompt

**Definition:** Giving a direct and simple instruction to the AI tool.

**Prompt:**

"Suggest a machine learning-based solution to predict medicine supply chain disruptions in government hospitals. Explain the important input features, suitable algorithms, and expected output."

### Technique 2 – Role-Based Prompting

**Definition:** Assigning a professional role to the AI tool to obtain a response from a specific perspective.

**Prompt:**

"Act as a Machine Learning Engineer specializing in healthcare supply chain management. Design an AI-based drug supply chain disruption prediction system for government hospitals. Explain the dataset requirements, preprocessing methods, feature selection, model training, evaluation metrics, and deployment architecture."

### Technique 3 – Context-Based Prompting

**Definition:** Providing background information and project requirements to generate a more relevant response.

**Prompt:**

"I am developing an AI-based drug supply chain disruption prediction system for government hospitals. The system uses hospital inventory data and supplier information to identify possible medicine shortages. Important factors include stock levels, ordered quantities, expiry dates, and supplier-related details. Suggest a suitable machine learning workflow using these requirements. Explain how the system can identify disruption risks and generate alerts."

### Technique 4 – Step-by-Step Prompting (Prompt Chaining)

**Definition:** Dividing a complex engineering problem into smaller connected tasks and generating the solution step by step.

**Prompt Chain:**

**Prompt 1 – Problem Analysis**

"Analyse the problem of medicine supply chain disruptions in government hospitals. Identify the major causes and challenges."

**Prompt 2 – Requirement Analysis**

"Based on the problem analysis, identify the functional and non-functional requirements of the proposed prediction system."

**Prompt 3 – System Architecture**

"Design the system architecture for the AI-based drug supply chain disruption prediction system. Include data collection, preprocessing, machine learning, backend, database, and dashboard components."

**Prompt 4 – Algorithm Selection**

"Suggest suitable machine learning algorithms for predicting medicine supply chain disruption risks. Explain why XGBoost can be considered for this classification problem."

**Prompt 5 – Flowchart**

"Create a flowchart showing the complete workflow, from collecting hospital inventory and supplier data to predicting disruption risks and displaying alerts."

**Prompt 6 – Python Code**

"Generate Python code using Pandas and XGBoost to preprocess the supply chain dataset, train a classification model, and predict disruption risks. Include appropriate evaluation metrics."

**Prompt 7 – Testing**

"Suggest test cases to evaluate the prediction system, including low-stock conditions, supplier delays, expiring medicines, and normal inventory conditions."

**Prompt 8 – Documentation**

"Prepare technical documentation for the developed system, including its objectives, architecture, technologies, methodology, model evaluation, limitations, and future enhancements."

## 5. AI-Generated Outputs:

### ChatGPT Output

**1. Base Prompt Output:**

A machine learning-based prediction system can be developed using hospital inventory and supplier data. The system analyses medicine availability and identifies possible supply chain disruptions. It can generate alerts to help hospital administrators prevent shortages.

**2. Straightforward Prompt Output:**

The system can use features such as current stock, ordered quantity, supplier delivery information, and expiry dates. Classification algorithms such as Decision Tree, Random Forest, and XGBoost can be evaluated to predict disruption risks.

**3. Role-Based Prompt Output:**

As a Machine Learning Engineer, I recommend the following workflow:

1. Collect hospital inventory and supplier datasets.
2. Clean missing and inconsistent values.
3. Perform feature engineering.
4. Train an XGBoost classification model.
5. Evaluate the model using accuracy, precision, recall, F1-score, and ROC-AUC.
6. Integrate the model with a backend API.
7. Display predictions through a monitoring dashboard.

**4. Context-Based Prompt Output:**

The proposed system should focus on important inventory indicators such as low stock, ordered quantity, and medicines nearing their expiry dates. The model can classify supply chain conditions into risk categories and generate alerts when a potential disruption is detected.

**5. Step-by-Step Prompt Chain Output:**

The system development process can be divided into eight stages:

1. Problem identification and requirement analysis.
2. Dataset collection and preprocessing.
3. System architecture design.
4. Feature selection and algorithm selection.
5. Model training and evaluation.
6. Backend development and database integration.
7. Dashboard development and testing.
8. Final documentation and deployment.

### Google Gemini Output

**1. Base Prompt Output:**

An AI-powered healthcare supply chain system can analyse inventory and supplier information to identify possible medicine shortages. Machine learning techniques can help forecast disruptions and support better inventory planning.

**2. Straightforward Prompt Output:**

The system should consider medicine stock availability, supplier reliability, order quantities, and expiry dates. Machine learning classification models can identify potential disruptions and help generate risk notifications.

**3. Role-Based Prompt Output:**

As a healthcare technology specialist, I suggest developing a system with the following components:

1. Inventory data collection module.
2. Data preprocessing module.
3. Machine learning prediction engine.
4. Risk classification module.
5. Alert generation system.
6. Web-based monitoring dashboard.

The system should provide understandable risk information to hospital administrators.

**4. Context-Based Prompt Output:**

The system can analyse inventory records and supplier information to detect warning signs. For example, low medicine stock combined with delayed supplier deliveries may indicate a possible shortage. The prediction engine can identify such conditions and notify hospital staff.

**5. Step-by-Step Prompt Chain Output:**

The development process includes:

1. Understand the medicine supply chain problem.
2. Identify system requirements.
3. Design the hardware and software architecture.
4. Select appropriate machine learning algorithms.
5. Develop and train the prediction model.
6. Integrate the model with the backend.
7. Test predictions using different inventory scenarios.
8. Prepare project documentation.

## 6. Comparison and Evaluation:

The responses generated by ChatGPT using the base prompt and improved prompts are compared below.

| Evaluation Criteria | Base Prompt | Improved Prompts |
|---|---|---|
| Quality | General solution | More structured solution |
| Accuracy | Limited technical details | More specific technical details |
| Depth | Basic explanation | Detailed development workflow |
| Relevance | Relevant to the project | Closely aligned with requirements |
| Completeness | Covers the main idea | Covers multiple development stages |
| Practical Usefulness | Requires further clarification | Provides more actionable guidance |

### ChatGPT and Gemini Comparison:

| Evaluation Criteria | ChatGPT | Gemini |
|---|---|---|
| Clarity | 9/10 | 9/10 |
| Technical Detail | 9/10 | 8/10 |
| Relevance | 9/10 | 9/10 |
| Completeness | 9/10 | 9/10 |
| Practical Usefulness | 9/10 | 8/10 |
| **Overall Rating** | **9/10** | **8.6/10** |

*Note: These are illustrative ratings based on the sample outputs, not results from a controlled benchmark.*

## 7. Analysis and Observations:

- The base prompt generates a general solution with limited technical details.
- Straightforward prompting produces a direct and focused response.
- Role-based prompting provides technical suggestions from a specific professional perspective.
- Context-based prompting improves relevance by providing project background and requirements.
- Step-by-step prompting breaks a complex engineering problem into smaller tasks.
- Prompt chaining provides a connected development workflow from problem identification to documentation.
- Both ChatGPT and Gemini generate relevant solutions, but their level of detail and presentation may differ.

## 8. Final Selected Prompting Technique:

**Selected Technique: Step-by-Step Prompting (Prompt Chaining)**

Step-by-step prompting is selected because the project involves multiple development stages, including requirement analysis, system architecture, algorithm selection, model development, testing, and documentation.

It helps organize the engineering problem into smaller tasks and makes the overall development process easier to understand and implement.

## 9. Refined / Final Prompt:

"Act as an experienced AI and Machine Learning Engineer. Help me develop an AI-based drug supply chain disruption prediction system for government hospitals.

The system should analyse hospital inventory and supplier information to predict potential medicine shortages.

Guide me through the complete development process in the following order:

1. Analyse the problem statement and identify the major challenges.
2. Identify functional and non-functional requirements.
3. Design the complete system architecture.
4. Suggest suitable machine learning algorithms and explain their selection.
5. Explain data preprocessing and feature engineering.
6. Develop Python code using Pandas and XGBoost for model training and prediction.
7. Explain model evaluation using accuracy, precision, recall, F1-score, and ROC-AUC.
8. Design a flowchart representing the complete workflow.
9. Suggest test cases to validate the prediction system.
10. Explain how to integrate the trained model with a FastAPI backend and a monitoring dashboard.
11. Prepare technical documentation covering the complete project.

Provide each stage separately and maintain consistency with the decisions made in the previous stages. Do not assume that unverified results or implementation steps have been completed."

## 10. Engineering Validation:

The AI-generated suggestions should be validated before implementation.

| Validation Area | Validation Method |
|---|---|
| Dataset | Check missing values, duplicates, and data consistency |
| Model | Train and test using separate datasets |
| Prediction | Test with known and unseen inventory scenarios |
| Performance | Evaluate accuracy, precision, recall, F1-score, and ROC-AUC |
| Backend | Verify API responses and prediction integration |
| Dashboard | Check whether risk information is displayed correctly |
| Practical Feasibility | Verify whether predictions are useful for hospital inventory decisions |

The existing project model achieved approximately 74.3% test accuracy and a ROC-AUC of 0.818. These are previously reported project results and should be independently reproduced during validation before being treated as final results.

## Conclusion:

Different prompting techniques were applied to the selected engineering problem using ChatGPT and Google Gemini. The experiment showed that improving prompt structure and providing relevant context can produce more detailed and useful responses. Step-by-step prompting was particularly useful for dividing the engineering project into connected development stages.

## Output:

The engineering problem was successfully processed using different prompting techniques, and the generated responses were compared and evaluated.

## Result:

The experiment was successfully completed by applying multiple prompting techniques to the selected engineering project. The results demonstrate that structured prompts and prompt chaining help generate clearer, more relevant, and organized solutions for engineering problem-solving.
