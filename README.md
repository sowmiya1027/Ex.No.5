# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios
## Name: Sowmiya R
## Reg No: 212225040420


## Aim:
To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 


## Project Title:
Intelligent Food Spoilage Prediction System

<img width="1535" height="1024" alt="image" src="https://github.com/user-attachments/assets/f08945d5-51c6-4371-84df-e34f21b9d486" />

## Scenario

Food spoilage is a major problem in supermarkets, food warehouses, restaurants and cold storage facilities. Improper storage conditions, such as high temperature and humidity, can accelerate food spoilage and lead to food wastage.

For example, vegetables, fruits, dairy products and other perishable items require specific storage conditions to maintain their freshness.

The proposed Intelligent Food Spoilage Prediction System continuously monitors storage conditions using temperature and humidity sensors. It analyzes the collected data using an AI-based prediction model to identify the possibility of food spoilage.
When abnormal storage conditions are detected, the system generates an alert to warehouse managers so that they can take preventive action and reduce food wastage.

## Objectives

1. To monitor food storage conditions using temperature and humidity sensors.
2. To collect and analyze real-time storage data.
3. To predict the possibility of food spoilage using machine learning techniques.
4. To identify abnormal storage conditions.
5. To generate alerts when food spoilage risk is detected.
6. To reduce food wastage and improve food storage management.
7. To implement and test the proposed system using Python.
8. To understand prompt chaining through multiple engineering problem-solving stages.


##  Prompt chaining with different prompting techniques

The following prompts must be executed sequentially. Use the previous stage's output as context for the next stage.

# 1. Zero-shot Prompting
### Stage 1: Problem Identification

**Prompt:**

Identify the major causes of food spoilage in supermarkets and cold storage warehouses. Explain why an Intelligent Food Spoilage Prediction System is needed and suggest an AI and IoT-based solution.

**Expected Output:**

- Food spoilage causes.
- Problems in traditional storage.
- Need for an intelligent system.
- Proposed solution.


# 2. Persona Prompting
### Stage 2: Requirement Analysis

**Prompt:**
Act as an IoT and software engineering expert. Perform requirement analysis for an Intelligent Food Spoilage Prediction System. Identify its functional requirements, non-functional requirements, hardware components, software components, inputs and expected outputs.

**Expected Output:**

**Functional Requirements**
- Collect temperature and humidity readings.
- Monitor food storage conditions.
- Analyze sensor data.
- Predict spoilage risk.
- Generate alerts.

**Non-Functional Requirements**
- Accuracy and reliability.
- Fast response time.
- Easy-to-use interface.
- Continuous monitoring.
- Data security.

**Input:** Temperature, humidity, food type and storage duration.
**Output:** Predicted spoilage risk and alert message.

# 3. Few-shot Prompting
### **Stage 3: System Architecture**

**Prompt:**

Consider this example: A smart irrigation system collects soil moisture data using sensors, sends it to a controller, processes the data and automatically controls a water pump.

Using a similar architecture pattern, design an Intelligent Food Spoilage Prediction System. Include temperature and humidity sensors, ESP32, Python processing, a machine learning model, database and user dashboard. Explain each component and provide a block diagram.

**Expected Output:**

**Block diagram:**
<img width="670" height="557" alt="image" src="https://github.com/user-attachments/assets/60e2c265-d74a-4218-8ba7-ec856660cc85" />

**Component Explanation**
1. Temperature and Humidity Sensors: Collect temperature and humidity data.
2. ESP32: Receives and transmits sensor data through Wi-Fi.
3. Python Processing: Cleans and prepares the collected data.
4. Machine Learning Model: Predicts food spoilage risk (Low, Medium, High).
5. Database: Stores sensor readings and prediction results.
6. User Dashboard: Displays results and warning alerts.

# 4. Chain-of-Thought Prompting
### **Stage 4: Algorithm Design**

**Prompt:**

Develop a step-by-step algorithm for the Intelligent Food Spoilage Prediction System. Analyze the input parameters, including temperature, humidity, food type and storage duration. Explain the data processing, machine learning prediction, risk classification into Low, Medium and High, and alert generation. Present the algorithm in numbered steps.

**Expected Output:**

**Algorithm:**

1. Start the system.
2. Initialize temperature and humidity sensors.
3. Collect temperature, humidity, food type and storage duration.
4. Validate the collected data.
5. Preprocess the sensor readings.
6. Pass the data to the trained machine learning model.
7. Predict the spoilage risk.
8. Classify the result into Low, Medium or High Risk.
9. If the risk is high, generate an alert.
10. Display the prediction on the dashboard.
11. Repeat the monitoring process.
12. Stop when the system is switched off.

# 5. Structured Prompting
### **Stage 5: Flowchart Design**

**Prompt:**

Create a flowchart for the Intelligent Food Spoilage Prediction System based on the algorithm. Show sensor initialization, data collection, validation, machine learning prediction, risk classification and alert generation. Include decision branches for high, medium and low spoilage risk.

**Expected Output:**

<img width="709" height="800" alt="image" src="https://github.com/user-attachments/assets/aeeed594-9ad7-4b44-b00b-bc7d60bee74d" />

# 6. Contextual Prompting
### **Stage 6: Python Code Implementation**

**Prompt:**

Based on the previously designed architecture and algorithm, develop a Python program for the Intelligent Food Spoilage Prediction System. Use simulated temperature, humidity, food type and storage duration data. Apply a suitable machine learning classification algorithm to predict Low, Medium or High spoilage risk. Include preprocessing, model training, prediction and alert generation. Explain the code briefly.

**Expected Output:**

The Python program should:

- Create or load a sample dataset.
- Process the input values.
- Train a machine learning classification model.
- Predict spoilage risk.
- Display the result.
- Generate an alert for high-risk conditions.

**Sample input:**

| Parameter        | Value      |
| ---------------- | ---------- |
| Food Type        | Vegetables |
| Temperature      | 15°C       |
| Humidity         | 85%        |
| Storage Duration | 5 days     |

**Illustrative output:**

```
Food Spoilage Prediction System

Food Type: Vegetables
Temperature: 15°C
Humidity: 85%
Storage Duration: 5 Days

Predicted Risk: HIGH

ALERT!
Unfavourable storage conditions detected.
Please inspect the stored food immediately.
```

# 7. Constraint-based Prompting
### **Stage 7: Testing and Evaluation**

**Prompt:**

Design test cases for the Intelligent Food Spoilage Prediction System under the following constraints:

- Test normal storage conditions.
- Test high temperature.
- Test high humidity.
- Test extended storage duration.
- Test invalid sensor readings.
- Test combined unfavourable conditions.

Provide a testing table with test case ID, input values, expected output and actual output. Include suitable machine learning evaluation metrics such as accuracy, precision, recall and F1-score.

**Expected Output:**

| Test Case | Input Condition                  | Expected Result         |
| --------- | -------------------------------- | ----------------------- |
| TC01      | Normal temperature and humidity  | Low Risk                |
| TC02      | High temperature                 | Increased spoilage risk |
| TC03      | High humidity                    | Increased spoilage risk |
| TC04      | Extended storage duration        | Increased spoilage risk |
| TC05      | Invalid sensor reading           | Error message           |
| TC06      | Unfavourable combined conditions | High Risk Alert         |

**Evaluation Metrics:**

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

# 8. Template-based Prompting
### **Stage 8: Project Documentation**

**Prompt:**
Prepare concise project documentation for the **Intelligent Food Spoilage Prediction System**, covering abstract, introduction, problem statement, objectives, requirements, architecture, algorithm, flowchart, Python implementation, testing, advantages, limitations, applications and conclusion. Use simple technical language.

**Expected Output:**

A complete project report containing all the development stages and implementation details.


##  Comparison of Prompting Techniques



| Stage                  | Prompting Technique        | Main Purpose                                                                   |
| ---------------------- | -------------------------- | ------------------------------------------------------------------------------ |
| Problem Identification | Zero-shot Prompting        | Identify food spoilage problems and suggest a solution without examples.       |
| Requirement Analysis   | Persona Prompting          | Obtain expert-oriented functional and non-functional requirements.             |
| System Architecture    | Few-shot Prompting         | Generate system architecture using a similar example as a reference.           |
| Algorithm Design       | Chain-of-Thought Prompting | Develop a logical, step-by-step algorithm.                                     |
| Flowchart Design       | Structured Prompting       | Generate an organized flowchart with clear process steps and decisions.        |
| Python Implementation  | Contextual Prompting       | Develop code using previously generated project requirements and architecture. |
| Testing and Evaluation | Constraint-based Prompting | Generate test cases under specific conditions and constraints.                 |
| Project Documentation  | Template-based Prompting   | Generate complete documentation using a predefined format.                     |


## Comparison of AI Tools**


| Evaluation Criteria  | ChatGPT                                   | Microsoft Copilot                            |
| -------------------- | ----------------------------------------- | -------------------------------------------- |
| Requirement Analysis | Provides detailed structured requirements | Provides clear requirement summaries         |
| Architecture         | Explains component interactions clearly   | Helps generate architecture ideas            |
| Algorithm            | Provides step-by-step algorithms          | Provides alternative algorithm approaches    |
| Python Coding        | Helps develop and debug code              | Assists with code generation and suggestions |
| Testing              | Generates detailed test cases             | Suggests useful testing scenarios            |
| Documentation        | Produces well-organized project reports   | Helps prepare concise documentation          |

## RESULT

The Intelligent Food Spoilage Prediction System was successfully explored using eight different prompting techniques. The experiment demonstrated how different prompting techniques influence the quality, accuracy, clarity and completeness of AI-generated responses across various stages of engineering problem-solving.
