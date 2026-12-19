# ProcureFlow AI – Smart Procurement Management System

A Smart Procurement Management System built using **Pega Platform** and **Pega GenAI Blueprint**.

## Project Overview

ProcureFlow AI organizes the purchase request process through a structured case lifecycle, covering request submission, evaluation, vendor assessment, purchase approval, fulfillment, and closure.

The project demonstrates how business requirements can be translated into structured workflows using Pega's low-code application development capabilities.

## Project Details

- **Project Name:** ProcureFlow AI
- **Domain:** Procurement Management
- **Platform:** Pega Platform
- **Design Approach:** Pega GenAI Blueprint
- **Blueprint ID:** BP-2975140
- **Primary Case Type:** Purchase Request
- **Project Type:** Personal Learning Project

## Application Highlights

- **5 Case Types**
- **6 Data Objects**
- **7 Personas**
- **4 Channels**
- **405+ Generated Rules**

> Note: The rule count represents rules generated within the Pega application. It does not mean every rule was individually developed manually.

## Purchase Request Case Life Cycle

The primary Purchase Request case consists of six stages.

### 1. Request Intake
- Capture Request Details
- Check Required Information
- Summarize Purchase Request
- Register Request
- Confirm Submission

### 2. Request Evaluation
- Validate Request
- Check Budget
- Determine Procurement Route

### 3. Vendor Assessment
- Identify Vendors
- Compare Vendor Options
- Document Recommendation
- Review Recommendation
- Submit Recommendation

### 4. Purchase Decision
- Review Purchase Package
- Approve Purchase
- Record Decision
- Notify Decision

### 5. Purchase Fulfillment
- Create Purchase Order
- Confirm Order
- Send Vendor Order
- Track Delivery
- Notify Requester

### 6. Request Closure
- Confirm Fulfillment
- Reconcile Purchase
- Close Request
- Send Closure Notice

## Data Model

The application includes six data objects.

One example is the **Supplier** data object, which includes the following fields:

- Compliance Status
- Currency
- Delivery Reliability Rating
- Certification Expiry Date

These fields represent supplier-related information used in the procurement application.

## Personas and Channels

The application includes seven personas representing different user roles and four channels representing different ways of accessing the application.

Examples of personas include:

- Employee
- Procurement Manager
- Procurement Officer
- Vendor Representative

## Testing and Validation

A sample Purchase Request was used to validate the primary case lifecycle.

- **Test Case:** P-2227
- **Sample Item:** Dell Latitude 5540 Laptop
- **Testing Result:** All six primary stages completed
- **Final Case Status:** RESOLVED-UNSPECIFIED

This test demonstrates successful completion of the main Purchase Request workflow.

## Challenges and Learning

During the project, I gained practical experience in understanding and configuring Pega application components.

Some challenges and solutions included:

- **Assignment Routing:** Specific User routing did not have a valid requesting-employee reference in the test flow. I changed the routing to Current User to complete the test flow.
- **Data Transformation:** Configured the ReconcilePurchase Data Transform.
- **Closure Notification:** Configured the notification recipient as All Participants.

These activities helped me understand case assignments, routing, data transformations, and notification configuration.

## Pega Academy Concepts Applied

This project helped me connect Pega Academy learning concepts with practical application development.

Concepts explored include:

- Low-code Application Development
- App Studio
- Dev Studio
- Case Life Cycle
- Data Model
- Data Pages
- Systems of Record
- Assignment Routing
- Data Transforms
- Multi-step Forms
- Draft Mode
- Center-out Design and Accessibility
- GenAI Blueprint Concepts

## Limitations and Future Enhancements

The current project focuses on the structured procurement workflow and its primary case lifecycle.

The following are potential future enhancements and should not be considered implemented features:

- Live external vendor API integration
- Real-time automated supplier selection
- Independent testing of all alternate case paths
- Advanced procurement analytics
- Dashboards and reporting

## What I Learned

Through ProcureFlow AI, I gained practical exposure to translating business requirements into a Pega application structure.

I learned how to understand case lifecycles, work with data objects, configure assignment routing, use Data Transforms, and validate the progression of a business case.

This project improved my understanding of how Pega Platform can be used to develop structured business applications through low-code development.

## Repository Structure

```text
ProcureFlow-AI/
│
├── README.md
│
├── Documentation/
│   ├── Project-Documentation.pdf
│   └── Interview-Preparation.pdf
│
├── Screenshots/
│   ├── 01-Blueprint-Overview.png
│   ├── 02-Blueprint-Workflow.png
│   ├── 03-Application-Overview.png
│   ├── 04-Case-Lifecycle.png
│   ├── 05-Data-Model.png
│   ├── 06-Personas-and-Channels.png
│   ├── 07-Purchase-Request-Details.png
│   └── 08-Testing-Evidence.png
│
└── Project-Notes/
    └── Learning-and-Challenges.md
```

## Project Summary

**Project:** ProcureFlow AI – Smart Procurement Management System  
**Domain:** Procurement Management  
**Platform:** Pega Platform  
**Design Approach:** Pega GenAI Blueprint  
**Primary Case Type:** Purchase Request  
**Blueprint ID:** BP-2975140
## Screenshots

### Blueprint Overview
![Blueprint Overview](01-Blueprint-Overview.png)

### Application Context
![Application Context](02-Application-Context.png)

### Workflows
![Workflows](03a-Workflows.png)
![Workflows Continued](03b-Workflows-Continued.png)

### Case Lifecycle
![Case Lifecycle Part 1](04a-Case-Lifecycle-Part1.png)
![Case Lifecycle Part 2](04b-Case-Lifecycle-Part2.png)
![Alternate Stages](04c-Alternate-Stages.png)

### Data and Integrations
![Data and Integrations](05-Data-and-Integrations.png)

### Personas and Channels
![Personas and Channels](06-Personas-and-Channels.png)

### Purchase Request Details
![Purchase Request Details](07-Purchase-Request-Details.png)

### Testing Evidence
![Testing Evidence](08-Testing-Evidence.png)
