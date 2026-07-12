# AI-Powered-Customer-Support
Salesforce AI-Powered Customer Support &amp; Service Automation Project
# 🤖 AI-Powered Customer Support & Service Automation

## 📌 Project Overview

The **AI-Powered Customer Support & Service Automation** project is developed using **Salesforce CRM** to automate customer service operations and improve support efficiency. The system manages customer records, products, customer orders, warranties, and support cases while leveraging Salesforce automation and AI capabilities to reduce manual effort and improve response times.

This project was completed as part of the **SmartBridge Salesforce Virtual Internship**.

---

## 🎯 Objectives

- Automate customer support operations.
- Manage customer, product, order, and warranty records.
- Automatically create warranty records using Record-Triggered Flows.
- Validate business data using Validation Rules.
- Route customer cases to the appropriate support queues.
- Generate AI-powered case summaries using Prompt Builder and Agentforce.
- Improve customer satisfaction and operational efficiency.

---

## 🛠️ Technology Stack

- Salesforce CRM
- Lightning Experience
- Custom Objects & Custom Fields
- Validation Rules
- Record-Triggered Flows
- Queues
- Lightning App Builder
- Prompt Builder
- Agentforce (Einstein AI)
- Reports & Dashboards

---

## 📂 Project Modules

### 👤 Customer Management
Stores customer information including contact details.

### 📦 Product Management
Maintains product details and warranty information.

### 🛒 Customer Order Management
Tracks customer purchases and delivery status.

### 🛡️ Warranty Management
Automatically creates warranty records when customer orders are delivered.

### 🎫 Case Management
Manages customer support cases and automatically assigns them to the correct support queue.

### 🤖 AI Support
Uses Prompt Builder and Agentforce AI to generate intelligent customer case summaries.

---

## ⚙️ Key Features

- Customer Management
- Product Management
- Customer Order Management
- Warranty Management
- Case Management
- AI Summary Generation
- Automated Warranty Creation
- Automated Case Routing
- Lightning Record Pages
- Validation Rules
- Prompt Builder Integration

---

## 🔄 Workflow

```text
Customer
      │
      ▼
Customer Order
      │
      ▼
Order Delivered
      │
      ▼
Warranty Created Automatically
      │
      ▼
Customer Raises Case
      │
      ▼
Case Assignment Flow
      │
      ├────────► Warranty Queue
      │
      └────────► Damage Queue
      │
      ▼
AI Summary Generated
      │
      ▼
Support Team Resolves Case
```

---

## ✅ Validation Rules

### Customer Order
- Purchase Date cannot be in the future.

### Warranty
- Warranty End Date must be after Warranty Start Date.

---

## 🔁 Automation

### Record-Triggered Flow
Automatically creates a Warranty record when the Order Status changes to **Delivered**.

### Case Assignment Flow
Automatically routes support cases based on the selected Issue Type.

---

## 🤖 AI Features

- Prompt Builder
- Agentforce AI
- AI Summary Field
- Intelligent Case Summarization

---

## 📸 Project Screenshots

The repository contains screenshots of:

- Customer Object
- Product Object
- Customer Order
- Warranty Object
- Validation Rules
- Flow Builder
- Queue Configuration
- Prompt Builder
- AI Summary
- Lightning App Builder
- Reports & Dashboards

---

## 🧪 Testing

The project was tested for:

- Warranty Creation Flow
- Validation Rules
- Queue Assignment
- AI Summary Generation
- Lightning Record Pages

All test cases were successfully executed.

---

## 🚀 Future Enhancements

- Omni-Channel Support
- Email Notifications
- Customer Self-Service Portal
- AI Chatbot Integration
- Predictive Analytics
- Mobile Support

---

## 🎓 Internship Details

**Internship:** Salesforce Virtual Internship

**Organization:** SmartBridge

**Platform:** Salesforce CRM

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Salesforce Administration
- CRM Concepts
- Flow Builder
- Validation Rules
- Prompt Builder
- Agentforce AI
- Lightning App Builder
- Business Process Automation
- Case Management
- Low-Code Development

---

## 📜 License

This project is developed for educational and internship purposes.

---

## 👨‍💻 Author

M RAVI JAISHEEL

B.Tech – Computer Science and Engineering

Salesforce Virtual Internship – SmartBridge
