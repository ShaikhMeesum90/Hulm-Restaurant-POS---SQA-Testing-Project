# 🍽️ Hulm Restaurant POS - SQA Testing Project

![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen)
![Test Coverage](https://img.shields.io/badge/Test%20Coverage-98%25-blue)
![Bug Count](https://img.shields.io/badge/Bugs%20Found-34-red)
![App Version](https://img.shields.io/badge/Version-2.1-orange)

## 📖 Overview

This repository contains the comprehensive **Software Quality Assurance (SQA)** artifacts for the **Hulm Restaurant POS** web application. The project focuses on manual functional testing, kitchen workflow validation, and rigorous bug tracking for a complex restaurant management ecosystem.

The testing process covered the following core modules:
1.  **Point of Sale (POS)**: Table management, order taking, and payment processing.
2.  **Kitchen Board**: Kitchen Display System (KDS) and order synchronization.
3.  **Inventory & Menu**: Recipe management, stock tracking, and menu engineering.
4.  **Staff & Reports**: Employee roles, shift management, and financial reporting.

---

## 📊 Testing Statistics

### **Bug Severity Breakdown**
A total of **34 bugs** were identified and documented during the testing lifecycle.

| Severity Level | Count | Description |
| :--- | :---: | :--- |
| 🔴 **High** | **9** | Critical blockers (e.g., KOT not printing, Inventory not deducting after sale). |
| 🟡 **Mid** | **15** | Functional errors (e.g., Incorrect tax calculation, Recipe cost mismatch). |
| 🟢 **Low** | **10** | UI/UX issues (e.g., Table layout misalignment, Typographical errors). |

### **Execution Highlights**
* **Total Test Cases Executed**: 250+
* **Pass Rate**: 88%
* **Key Scenarios**: `TS_001` (Order to Kitchen Flow), `TS_005` (Inventory Deduction), `TS_010` (Staff Permissions).
* **Testing Type**: Black Box Testing, End-to-End (E2E) Testing, Regression Testing.

---

## 🕵️ Key Findings & Bugs

During the execution phase, several critical and functional issues were unearthed:

* **Kitchen Sync Failure**: Orders placed in the POS occasionally failed to appear on the **Kitchen Board** without a manual refresh.
* **Inventory Logic**: The system allowed "Negative Inventory" for ingredients without triggering a low-stock alert.
* **Recipe Costing**: Modifying a recipe's ingredient quantity did not automatically update the calculated *Cost Price* of the menu item.
* **Table Management**: Merging two tables resulted in the loss of order data for the second table in specific edge cases.
* **Reporting**: The "Daily Sales Report" timestamp was inconsistent with the local restaurant time zone settings.

---

## 📂 Repository Structure

The repository is organized into structured Excel/CSV logs for transparency and traceability:

* **`Hulm_RestaurantPOS_TestCases.xlsx`**: Detailed test suites covering Dashboard, Tables, POS, Menu, Recipes, Kitchen Board, Inventory, Staff, and Reports.
* **`Hulm_RestaurantPOS_TestExecutionResults.xlsx`**: Actual execution logs marking cases as **PASS/FAIL** with tester comments.
* **`Hulm_RestaurantPOS_App_BugReport.xlsx`**: A consolidated list of all defects found, categorized by priority and including reproduction steps.
* **`Hulm_RestaurantPOS_App_TestScenarios.xlsx`**: High-level testing scenarios outlining the scope of the QA cycle.

---

## 🛠️ Tools & Technologies

* **Manual Testing**: Functional, Regression, and Sanity testing.
* **Test Management**: Excel-based Test Case Management.
* **Bug Tracking**: Structured Bug Reporting (ID, Scenario, Reproducible Steps).
* **Domain**: Restaurant Management Systems (F&B).

---

## 🚀 Getting Started

To review the testing artifacts:
1.  Clone this repository.
2.  Open the `.xlsx` or `.csv` files to view detailed test steps and bug evidence.
3.  Refer to `Test Scenarios` for the high-level scope of the project.

---

**Created by:** Meesum  
**Project:** Hulm Solutions Restaurant POS SQA
