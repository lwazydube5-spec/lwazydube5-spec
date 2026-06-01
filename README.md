# Hi, I'm Nolwazi 👋

Data Scientist and ML Engineer building end-to-end machine learning systems —
from raw data to production APIs with CI/CD, Docker, and cloud deployment.

---

## 🔧 What I build

I specialise in financial risk ML systems — fraud detection, credit risk, and
loan approval — with a focus on production engineering, not just modelling.
Every project goes from EDA and feature engineering all the way to a live
REST API with automated tests and a CI/CD pipeline.

---

## 🚀 Featured Projects

### 🤖 Fraud Detection LLM Investigation System
An end-to-end AI system combining machine learning, explainability, and generative AI into a live fraud investigation tool. Submit a claim and receive a complete investigation brief — red flags, questions to ask the claimant, documents to request, and a recommended action.

**Stack:** Python · Random Forest · SHAP · Amazon Bedrock · Claude Haiku 4.5 · FastAPI · Docker · Render · GitHub Pages

- Augmented prompt combining 13 claim fields + model score + SHAP reasons sent to Claude Haiku 4.5 via Amazon Bedrock
- Structured investigation brief returned in plain English — summary, red flags, 5 investigation questions, verification checklist, recommended action
- Live REST API deployed to Render with a single-page frontend hosted on GitHub Pages
- Estimated 15 to 20 minutes saved per flagged claim — thousands of investigator hours saved per batch
- Built on top of the fraud detection model below — extends ML scoring into actionable AI guidance

🔗 **[Live Demo →](https://lwazydube5-spec.github.io/fraud-investigation-ui)** &nbsp;|&nbsp; **[View Repository →](https://github.com/lwazydube5-spec/fraud-detection-llm)**

---

### 🔍 Insurance Fraud Detection
End-to-end fraud scoring system for 15,420 insurance claims in real time.

**Stack:** Python · Random Forest · SHAP · FastAPI · Docker · AWS SageMaker · GitHub Actions

- 95.6% recall at threshold 0.30 — catching 882 of 923 fraud cases
- SHAP explainability endpoint explaining why each claim was flagged
- Deployed to AWS SageMaker with identical predictions verified across local, Docker, and cloud
- CI/CD pipeline running 11 automated tests and smoke testing Docker on every push
- Net benefit of $11.7M per batch based on cost-benefit threshold analysis

[![CI](https://github.com/lwazydube5-spec/fraud-detection-ml/actions/workflows/ci.yml/badge.svg)](https://github.com/lwazydube5-spec/fraud-detection-ml)
[View Repository →](https://github.com/lwazydube5-spec/fraud-detection-ml)

---

### 💳 Loan Approval Prediction
End-to-end loan approval system predicting application outcomes in real time.

**Stack:** Python · Gradient Boosting · scikit-learn · Flask · Docker · GitHub Actions

- Gradient Boosting selected over Random Forest and Logistic Regression on F1 and Gini Coefficient
- Credit_History missing values treated as a third category — preserving 64% approval rate signal
- Flask REST API demonstrating range alongside FastAPI in fraud detection
- CI/CD pipeline running 17 automated tests and smoke testing Docker on every push
- Gini Coefficient 0.526 — strong performance by industry credit risk standards

[![CI](https://github.com/lwazydube5-spec/loan-approval-ml/actions/workflows/ci.yml/badge.svg)](https://github.com/lwazydube5-spec/loan-approval-ml)
[View Repository →](https://github.com/lwazydube5-spec/loan-approval-ml)

---

### 🤖 AI High School Math Tutor
An AI agent that tutors Grade 10–12 South African students in CAPS mathematics.
Built using the Strands Agents SDK, Amazon Nova Pro via Bedrock, and deployed on Bedrock AgentCore Runtime.
- 6 custom tools: quadratic solver, trig calculator, statistics engine, answer checker, calculator, past papers finder
- Containerised with Docker, pushed to ECR, deployed on AgentCore Runtime

[View Repository →](https://github.com/lwazydube5-spec/AI-Math-Tutor)

**Stack:** Python · Strands Agents SDK · Amazon Nova Pro · Amazon Bedrock · Bedrock AgentCore Runtime · Docker · Amazon ECR · AWS IAM

---

## 🛠 Tech Stack

```
Languages      Python
ML             scikit-learn · XGBoost · Random Forest · Gradient Boosting · SHAP
Agentic AI     Strands Agents SDK · Amazon Bedrock · Amazon Nova Pro · Bedrock AgentCore Runtime
APIs           FastAPI · Flask 
Infrastructure Docker · AWS SageMaker · AWS ECR · GitHub Actions
Data           pandas · numpy · matplotlib · seaborn · Jupyter
```

---

## 📜 Certifications

- AWS Certified Cloud Practitioner
- AWS Certified Solutions Architect
- AWS Certified Machine Learning Engineer Associate

---

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://www.linkedin.com/in/nolwazi-dube-b08228b7/)


