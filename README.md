

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.
For example:
Technique 1 – Straightforward Prompt
Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.
Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

#**STUDENT SUBMISSION FORMAT**
Each student/team should submit:
Project title and problem statement
Selected engineering scenario
Base prompt
Minimum four improved prompts using different techniques
AI-generated outputs
Comparison/evaluation table
Analysis and observations
Final selected prompting technique
Refined/final prompt
Engineering validation

# EXP.NO: 5 – COMPARING PROMPTING TECHNIQUES THROUGH ENGINEERING PROBLEM-SOLVING SCENARIOS

**Date:** 07/12/2026  
**Register Number:** 212225050021  
**Department:** Electrical and Electronics Engineering

## 1. AIM

To compare different Prompt Engineering techniques and evaluate their effectiveness in solving a real-world engineering problem related to an Electric Go-Kart project. The AI-generated responses are analyzed based on relevance, accuracy, completeness, clarity, feasibility, and usefulness.

## 2. AI TOOLS REQUIRED

1. ChatGPT
2. Google Gemini
3. GitHub (for documentation and report submission)

## 3. PROJECT TITLE

**Design and Development of an Intelligent Battery Monitoring System for an Electric Go-Kart**

## 4. PROJECT INTRODUCTION

An Electric Go-Kart is a battery-powered vehicle that uses an electric motor to produce mechanical motion.

The battery is one of the most important components of an electric go-kart because it supplies electrical energy to the motor and other electrical systems.

Monitoring battery conditions is essential for improving vehicle reliability, identifying abnormal operating conditions, and maintaining battery performance.

This project proposes an intelligent battery monitoring system that continuously monitors important battery parameters and provides alerts when abnormal conditions are detected.

## 5. PROBLEM STATEMENT

In an electric go-kart, improper battery monitoring can lead to unexpected power interruptions, reduced battery performance, and overheating-related problems.

Without continuous monitoring, it may be difficult for the operator to identify abnormal battery conditions at an early stage.

Therefore, an intelligent battery monitoring system is proposed to monitor voltage, current, temperature, and State of Charge (SOC).

The system aims to provide useful battery information and early warnings to improve the reliability and safety of the electric go-kart.

## 6. PROJECT OBJECTIVES

1. Monitor battery voltage and current continuously.
2. Measure battery temperature during operation.
3. Estimate the battery State of Charge (SOC).
4. Generate alerts when monitored parameters exceed safe operating limits.
5. Display battery information through a monitoring interface.
6. Improve battery monitoring and overall vehicle reliability.

## 7. EXPERIMENTAL PROCEDURE

### Step 1 – Selection of Engineering Problem

The engineering problem selected is the development of an intelligent battery monitoring system for an electric go-kart.

### Step 2 – Writing the Base Prompt

A simple prompt is created to explain the engineering problem without providing detailed instructions.

### Step 3 – Applying Different Prompting Techniques

The same engineering problem is rewritten using five different prompting approaches.

### Step 4 – Generating AI Responses

The prompts are entered into ChatGPT to obtain different responses.

### Step 5 – Comparing the Responses

The generated responses are compared based on:

- Relevance
- Accuracy
- Completeness
- Clarity
- Feasibility
- Practical usefulness

### Step 6 – Engineering Validation

The suggested solutions are checked against engineering requirements and component specifications before considering implementation.

## 8. IMPLEMENTATION OF PROMPTING TECHNIQUES

### 8.1 NAÏVE PROMPTING (BASE PROMPT)

**Definition:**

Naïve prompting is the simplest form of prompting in which the user provides a basic question without additional context, technical requirements, or output instructions.

**Prompt:**

"How can I monitor the battery of an electric go-kart?"

**Sample AI-Generated Output:**

An electric go-kart battery can be monitored using voltage sensors, current sensors, and temperature sensors.

A microcontroller can collect the sensor information and display battery conditions. A battery monitoring system can also estimate the State of Charge and provide alerts when abnormal conditions occur.

**Observation:**

The AI provided a general explanation of battery monitoring. However, the response did not specify the complete system architecture, component selection criteria, or implementation requirements.

**Evaluation:**

- Relevance: Good
- Accuracy: Good
- Completeness: Moderate
- Clarity: High
- Practical usefulness: Moderate

### 8.2 STRAIGHTFORWARD PROMPTING

**Definition:**

Straightforward prompting provides direct and specific instructions to the AI without unnecessary background information.

**Prompt:**

"Suggest a battery monitoring system for an electric go-kart that measures voltage, current, temperature, and State of Charge (SOC). Explain the main components and their functions."

**Sample AI-Generated Output:**

A battery monitoring system for an electric go-kart can contain the following components:

| Component | Function |
|---|---|
| Voltage Sensor | Measures battery voltage. |
| Current Sensor | Measures the current flowing through the battery circuit. |
| Temperature Sensor | Monitors battery temperature. |
| Microcontroller | Collects and processes sensor information. |
| Display Unit | Displays battery parameters. |
| Battery Management System (BMS) | Provides battery protection and monitoring functions. |

The system collects battery information and displays it to the operator. The BMS provides battery protection according to the battery manufacturer's specifications.

**Observation:**

The AI generated a more specific response than the naïve prompt. It identified the major components and explained their functions.

**Evaluation:**

- Relevance: High
- Accuracy: High
- Completeness: High
- Clarity: High
- Practical usefulness: High

### 8.3 ROLE-BASED PROMPTING

**Definition:**

Role-based prompting assigns a particular professional role to the AI so that it generates responses from the perspective of that professional.

**Prompt:**

"Act as an Electric Vehicle Design Engineer. I am developing an electric go-kart and want to implement an intelligent battery monitoring system.

Recommend suitable categories of sensors, a monitoring controller, a display interface, and essential battery protection features. Explain how these components work together and mention the important safety considerations."

**Sample AI-Generated Output:**

As an Electric Vehicle Design Engineer, I recommend the following system architecture for an electric go-kart.

**1. Battery Monitoring:**

Voltage and current measurement systems can be used to monitor electrical parameters.

**2. Temperature Monitoring:**

Temperature sensors can monitor battery operating conditions and identify abnormal temperature variations.

**3. Control Unit:**

A suitable microcontroller can collect and process sensor data.

**4. Display Interface:**

An LCD or digital dashboard can display voltage, current, temperature, and estimated SOC.

**5. Battery Protection:**

A properly rated Battery Management System (BMS), fuse, and other required electrical protection devices should be selected according to the battery specifications.

**Working Principle:**

The sensors collect battery information and send it to the monitoring controller. The controller processes the information and displays the results. If abnormal conditions are detected, the system provides an alert.

**Observation:**

The AI responded from an engineering perspective and included component functions, system operation, and safety considerations.

**Evaluation:**

- Relevance: Excellent
- Accuracy: High
- Completeness: High
- Clarity: Excellent
- Practical usefulness: Excellent

### 8.4 CONTEXT-RICH PROMPTING

**Definition:**

Context-rich prompting provides detailed background information, project requirements, and constraints before asking the AI to solve an engineering problem.

**Prompt:**

"I am working on an Electric Go-Kart project as an Electrical and Electronics Engineering student.

The vehicle uses a rechargeable battery to supply power to an electric motor. I want to develop an intelligent battery monitoring system that is affordable, beginner-friendly, and suitable for a student engineering project.

The system should:

1. Monitor battery voltage and current.
2. Measure battery temperature.
3. Estimate State of Charge (SOC).
4. Display battery information on a digital display.
5. Provide alerts for abnormal operating conditions.

Suggest a suitable system architecture, required component categories, working principle, and possible implementation challenges. Avoid unnecessary complexity and explain the solution in simple technical English."

**Sample AI-Generated Output:**

A low-cost intelligent battery monitoring system can be developed using sensors, a microcontroller, and a digital display.

**Proposed System Architecture:**

| Section | Proposed Component | Purpose |
|---|---|---|
| Power Source | Rechargeable battery | Supplies electrical energy |
| Voltage Measurement | Voltage sensing circuit | Measures battery voltage |
| Current Measurement | Current sensor | Measures electrical current |
| Temperature Measurement | Temperature sensor | Monitors battery temperature |
| Processing | Microcontroller | Processes sensor information |
| Display | LCD or digital display | Shows battery parameters |
| Protection | Compatible BMS and fuse | Provides battery protection |

**Working Principle:**

1. The battery supplies power to the electric go-kart.
2. Sensors monitor voltage, current, and temperature.
3. The microcontroller collects the sensor readings.
4. The system estimates SOC using an appropriate battery-specific method.
5. The display shows the collected information.
6. Alerts are generated when monitored conditions exceed configured limits.

**Possible Challenges:**

- Sensor measurement accuracy.
- Calibration of voltage and current readings.
- Reliable SOC estimation.
- Electrical noise during motor operation.
- Proper integration with the existing battery protection system.

**Observation:**

The AI generated a more customized solution because the prompt included project background, objectives, and implementation constraints.

**Evaluation:**

- Relevance: Excellent
- Accuracy: High
- Completeness: Excellent
- Clarity: Excellent
- Practical usefulness: Excellent

### 8.5 TABULAR FORMAT PROMPTING (STRUCTURED OUTPUT)

**Definition:**

Structured output prompting instructs the AI to present information in a specific format, such as a table, list, or organized report.

**Prompt:**

"Prepare a component selection report for an intelligent battery monitoring system used in an electric go-kart.

Present the information in a table containing:

1. Component name.
2. Purpose.
3. Important selection factor.
4. Expected output.

Include voltage sensing, current sensing, temperature sensing, microcontroller, display, and battery protection system."

**Sample AI-Generated Output:**

| Component | Purpose | Selection Factor | Expected Output |
|---|---|---|---|
| Voltage Sensor | Measures battery voltage | Compatible measurement range | Voltage reading |
| Current Sensor | Measures current | Suitable current rating | Current reading |
| Temperature Sensor | Measures temperature | Suitable operating range | Temperature reading |
| Microcontroller | Processes sensor data | Input compatibility and processing capability | Processed data |
| LCD Display | Displays information | Display compatibility | Battery status |
| BMS | Battery monitoring and protection | Battery chemistry and pack compatibility | Protection and monitoring functions |

**Observation:**

The AI organized the component information in a systematic table. This made it easier to compare the components and understand their selection requirements.

**Evaluation:**

- Relevance: High
- Accuracy: High
- Completeness: High
- Clarity: Excellent
- Practical usefulness: Excellent

## 9. COMPARISON OF NAÏVE AND IMPROVED PROMPTS

The same engineering problem was tested using a basic naïve prompt and four improved prompting techniques.

| Comparison Criteria | Naïve Prompt | Straightforward | Role-Based | Context-Rich | Structured Output |
|---|---|---|---|---|---|
| Problem Understanding | Moderate | High | High | Excellent | High |
| Technical Detail | Low | High | High | Excellent | High |
| Accuracy | Good | High | High | High | High |
| Clarity | Good | High | Excellent | Excellent | Excellent |
| Completeness | Low | High | High | Excellent | High |
| Presentation | Basic | Good | Good | Excellent | Excellent |

## 10. EVALUATION USING A SCORING RUBRIC

A five-point scoring system is used to evaluate the generated responses.

**Scoring Criteria:**

| Score | Description |
|---|---|
| 5 | Excellent |
| 4 | Very Good |
| 3 | Good |
| 2 | Satisfactory |
| 1 | Poor |

**Evaluation Table:**

| Prompting Technique | Relevance | Accuracy | Completeness | Clarity | Feasibility | Total |
|---|---:|---:|---:|---:|---:|---:|
| Naïve Prompting | 3 | 3 | 2 | 4 | 2 | 14/25 |
| Straightforward | 5 | 4 | 4 | 5 | 4 | 22/25 |
| Role-Based | 5 | 4 | 4 | 5 | 4 | 22/25 |
| Context-Rich | 5 | 5 | 5 | 5 | 5 | 25/25 |
| Structured Output | 5 | 4 | 4 | 5 | 4 | 22/25 |

**Note:** These are illustrative scores based on the sample outputs. Actual evaluation scores should be assigned after executing the prompts and checking the generated responses.

## 11. ANALYSIS AND OBSERVATIONS

The following observations were made during the comparison:

1. The naïve prompt generated a general answer but did not provide enough engineering details.
2. Straightforward prompting generated a more focused answer by clearly specifying the required parameters.
3. Role-based prompting provided an engineering-oriented response with additional safety considerations.
4. Context-rich prompting generated the most complete and project-specific response because it included the project background and constraints.
5. Structured output prompting presented component information in an organized and easy-to-understand format.

**Does ChatGPT consistently provide better results with improved prompts?**

In this experiment, improved prompts generally produced more relevant, detailed, and organized responses than the naïve prompt.

However, a simple naïve prompt may be sufficient for basic questions that do not require detailed technical information.

Therefore, the effectiveness of a prompting technique depends on the complexity of the engineering problem and the expected output.

## 12. FINAL SELECTED PROMPTING TECHNIQUE

<ins>Selected Technique: Context-Rich Prompting</ins>

Context-rich prompting was selected as the most suitable technique for this engineering problem.

**Reasons for Selection:**

- Provides detailed project information.
- Considers the actual engineering requirements.
- Produces more complete technical solutions.
- Includes practical implementation challenges.
- Helps generate solutions suitable for student engineering projects.

## 13. REFINED / FINAL PROMPT

The following is the refined prompt selected for the electric go-kart battery monitoring project.

**Final Prompt:**

"Act as an Electric Vehicle Systems Engineer with experience in battery monitoring and embedded control systems.

I am developing an electric go-kart as an Electrical and Electronics Engineering project. I want to design an affordable and reliable intelligent battery monitoring system.

The system must monitor battery voltage, current, temperature, and State of Charge (SOC).

Suggest:

1. A suitable system architecture.
2. The major hardware components and their functions.
3. The working principle of the monitoring system.
4. A suitable method for estimating battery SOC.
5. A method for generating alerts during abnormal battery conditions.
6. Important electrical safety and battery protection requirements.
7. Possible implementation challenges and their solutions.

Keep the design beginner-friendly, cost-conscious, and suitable for a student engineering project. Explain the technical concepts in simple English and organize the response using headings and tables.

Clearly distinguish estimated values from verified specifications. Do not assume battery ratings or operating limits without knowing the battery specifications."

## 14. ENGINEERING VALIDATION

The AI-generated suggestions must be checked against actual engineering requirements before implementation.

The following validation criteria are considered:

| Validation Parameter | Method of Validation | Expected Outcome |
|---|---|---|
| Voltage Measurement | Compare sensor readings with a suitable calibrated measuring instrument | Reliable voltage readings |
| Current Measurement | Compare sensor readings with a suitable current measurement instrument | Consistent current readings |
| Temperature Measurement | Compare sensor readings with a suitable temperature reference | Reliable temperature readings |
| SOC Estimation | Compare estimated SOC with an appropriate battery reference method | Reasonable SOC estimation |
| Alert Generation | Check the alert logic using safe simulated or test inputs | Correct warning indication |
| Display Operation | Verify displayed parameters against measured values | Clear and consistent information |
| Battery Protection | Verify BMS compatibility and protection specifications | Appropriate battery protection |

**Engineering Considerations:**

- Sensor ratings must match the electrical specifications of the battery system.
- The BMS must be compatible with the battery chemistry and configuration.
- Electrical protection must be selected according to the system requirements.
- SOC estimation requires battery-specific calibration and an appropriate estimation method.
- Actual testing must be performed using suitable laboratory procedures and supervision.

**Validation Status:** Proposed validation methodology. Physical prototype testing and measured results are required before claiming that the system has been experimentally validated.

## 15. REAL-WORLD APPLICATIONS

The proposed intelligent battery monitoring concept can be applied in:

1. Electric go-karts.
2. Electric two-wheelers.
3. Electric three-wheelers.
4. Small electric utility vehicles.
5. Battery-powered industrial vehicles.

## 16. CONCLUSION

This experiment compared different Prompt Engineering techniques through an engineering problem related to an electric go-kart battery monitoring system.

The results demonstrated that the quality of AI-generated responses depends significantly on the clarity, context, and structure of the given prompts.

Naïve prompting was suitable for obtaining general information, while straightforward, role-based, context-rich, and structured output prompting generated more focused and useful engineering responses.

Among the techniques evaluated, context-rich prompting was identified as the most suitable approach for this project because it considered the project requirements, technical constraints, and expected outcomes.

The experiment also highlighted the importance of engineering validation, as AI-generated suggestions must be verified using actual component specifications and practical testing before implementation.

## 17. RESULT

Different Prompt Engineering techniques were successfully implemented and compared using an intelligent battery monitoring system for an electric go-kart as the selected engineering problem. The generated responses were evaluated based on relevance, accuracy, completeness, clarity, feasibility, and usefulness. Context-rich prompting was identified as the most suitable technique for obtaining detailed and project-oriented engineering solutions.





