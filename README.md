# TutorialsNinja Login Manual Testing Project

## Project Overview

This repository contains a manual software testing project for the **Login module** of the TutorialsNinja demo eCommerce web application.

The project demonstrates a structured manual QA process covering test planning, test scenario design, test case preparation, test data creation, execution evidence, traceability, defect management, and reporting.

The focus of this project is to validate the Login functionality from a user perspective and confirm that the application responds correctly to valid, invalid, blank, and security-related login scenarios.

---

## Application Under Test

| Item              | Details                             |
| ----------------- | ----------------------------------- |
| Application       | TutorialsNinja Demo Web Application |
| Module Tested     | Login                               |
| Application Type  | eCommerce Web Application           |
| Testing Type      | Manual Functional Testing           |
| Testing Approach  | Black-box Testing                   |
| Main Browser Used | Microsoft Edge                      |
| Tester            | Alex Fatogun                        |

Application URL:

```text
https://tutorialsninja.com/demo/
```

Login page:

```text
https://tutorialsninja.com/demo/index.php?route=account/login
```

---

## Project Objective

The objective of this project is to verify that the Login module works correctly under different user conditions.

The project checks whether users can log in successfully with valid credentials and whether the application correctly prevents login when invalid, blank, inactive, or incorrect credentials are used.

This project also includes checks for password masking, field placeholders, keyboard navigation, browser back-button behaviour, forgotten password navigation, session behaviour, and unsuccessful login attempt handling.

---

## Scope of Testing

### In Scope

The following Login module areas are covered:

| Area                     | Coverage                                                                |
| ------------------------ | ----------------------------------------------------------------------- |
| Login page navigation    | Accessing the Login page from the My Account menu                       |
| Valid login              | Login using a registered email address and valid password               |
| Invalid credentials      | Login using invalid email and password combinations                     |
| Blank credentials        | Login attempt without entering email or password                        |
| Forgotten password link  | Navigation to the Forgotten Password page                               |
| Keyboard login           | Login using keyboard navigation                                         |
| Placeholder validation   | Checking that Login fields display appropriate placeholder text         |
| Browser Back behaviour   | Checking behaviour after login and logout                               |
| Inactive credentials     | Checking login behaviour using inactive or invalid account details      |
| Login attempt limit      | Checking warning behaviour after repeated unsuccessful attempts         |
| Password masking         | Confirming the password field masks entered characters                  |
| Password copy behaviour  | Checking whether entered password text can be copied                    |
| Browser inspection check | Confirming the password field remains protected in browser inspection   |
| Password change login    | Checking that login works only with the updated password                |
| Session persistence      | Checking whether the user remains logged in after reopening the browser |
| Login success page       | Confirming successful navigation to the My Account page                 |

### Out of Scope

The following areas are not covered in this Login module cycle:

* Register Account testing
* Checkout testing
* Payment gateway testing
* Backend or database validation
* API testing
* Automation testing
* Security penetration testing
* Performance testing
* Admin panel testing

---

## Test Artefacts Included

This repository includes the main QA artefacts for the Login module.

| Artefact              | Description                                                                                           |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| Test Plan             | Defines the testing scope, approach, environment, risks, and deliverables                             |
| Test Workbook         | Contains login test scenarios, test cases, test data, execution results, traceability, and defect log |
| Evidence Screenshots  | Screenshot evidence captured during test execution                                                    |
| Test Execution Report | Summary of the Login test execution activity                                                          |
| Test Summary Report   | Final summary of the testing completed for the Login module                                           |
| Login Mind Map        | Visual coverage map showing Login test areas                                                          |
| README                | Project overview and repository guide                                                                 |

---

## Folder Structure

```text
tutorialsninja-login-manual-testing-project/
│
├── README.md
│
├── 01-test-plan/
│   └── login-test-plan.pdf
│
├── 02-test-workbook/
│   └── login-test-pack.xlsx
│
├── 03-evidence/
│   ├── screenshots/
│   │   └── login/
│   └── pending-evidence/
│
├── 04-reports/
│   ├── login-test-execution-report.pdf
│   └── login-test-summary-report.pdf
│
└── 05-assets/
    └── login-test-cases-mind-map.pdf
```

---

## Login Test Coverage

The Login module test cases are structured using the following IDs:

| Test Case ID | Test Area                                           |
| ------------ | --------------------------------------------------- |
| TC_LOGIN_001 | Login with valid credentials                        |
| TC_LOGIN_002 | Login with invalid credentials                      |
| TC_LOGIN_003 | Login with invalid email address and valid password |
| TC_LOGIN_004 | Forgotten Password link navigation                  |
| TC_LOGIN_005 | Login using keyboard navigation                     |
| TC_LOGIN_006 | Login field placeholders                            |
| TC_LOGIN_007 | Browser Back button behaviour after login           |
| TC_LOGIN_008 | Browser Back button behaviour after logout          |
| TC_LOGIN_009 | Login with inactive credentials                     |
| TC_LOGIN_010 | Limit on unsuccessful login attempts                |
| TC_LOGIN_011 | Password field masking                              |
| TC_LOGIN_012 | Password copy behaviour                             |
| TC_LOGIN_013 | Browser inspection of password field                |
| TC_LOGIN_014 | Login after password change                         |
| TC_LOGIN_015 | Session persistence after browser close and reopen  |
| TC_LOGIN_016 | Navigation to the correct page after login          |
| TC_LOGIN_017 | Login session timeout                               |
| TC_LOGIN_018 | Navigation to Login page from New Customer section  |

---

## Test Design Techniques Used

The following manual testing techniques were applied:

| Technique                  | How It Was Used                                                        |
| -------------------------- | ---------------------------------------------------------------------- |
| Positive Testing           | Used to verify successful login with valid credentials                 |
| Negative Testing           | Used to verify invalid, blank, inactive, and incorrect login scenarios |
| Error Guessing             | Used to identify likely user input mistakes                            |
| Equivalence Partitioning   | Used to separate valid and invalid login data                          |
| Use Case Testing           | Used to validate the Login flow from a user perspective                |
| UI Validation              | Used to check Login page fields, labels, and placeholders              |
| Basic Security Observation | Used to check password masking and browser inspection behaviour        |

---

## Evidence Captured

Screenshot evidence was captured for executed test cases and stored under:

```text
03-evidence/screenshots/login/
```

Evidence includes examples such as:

* successful login result;
* invalid credential warning;
* invalid email with valid password warning;
* forgotten password page navigation;
* keyboard login success;
* login field placeholders;
* password masking;
* browser inspection observation;
* password copy behaviour;
* inactive credential warning;
* unsuccessful login attempt warning;
* password change confirmation;
* My Account page after successful login.

Pending evidence items are tracked separately under:

```text
03-evidence/pending-evidence/
```

This allows completed evidence and outstanding evidence to remain clearly separated.

---

## Reports

The reporting folder includes:

| Report                      | Purpose                                                                     |
| --------------------------- | --------------------------------------------------------------------------- |
| Login Test Execution Report | Summarises test execution activity, execution status, and evidence captured |
| Login Test Summary Report   | Provides a final summary of the Login module testing cycle                  |

Reports are stored under:

```text
04-reports/
```

---

## Tools Used

| Tool                    | Purpose                                                                                |
| ----------------------- | -------------------------------------------------------------------------------------- |
| Microsoft Excel         | Test scenarios, test cases, test data, traceability, execution results, and defect log |
| Microsoft Word / PDF    | Test planning and reporting                                                            |
| Microsoft Edge          | Test execution browser                                                                 |
| Snipping Tool           | Screenshot evidence capture                                                            |
| Browser Developer Tools | Password field inspection check                                                        |
| GitHub                  | Portfolio presentation and project storage                                             |
| XMind-style Mind Map    | Visual test coverage planning                                                          |

---

## Skills Demonstrated

This project demonstrates practical manual QA skills, including:

* understanding application functionality;
* identifying test scenarios from a user workflow;
* writing structured manual test cases;
* preparing positive and negative test data;
* executing manual test cases;
* recording expected and actual results;
* classifying test status, priority, and severity;
* capturing screenshot evidence;
* organising evidence by test case ID;
* preparing a traceability matrix;
* maintaining a defect log;
* preparing test execution and test summary reports;
* presenting QA work in a clean GitHub portfolio structure.

---

## Project Status

| Area                       | Status                            |
| -------------------------- | --------------------------------- |
| Login Test Plan            | Completed                         |
| Login Test Cases           | Completed                         |
| Login Test Data            | Completed                         |
| Evidence Screenshots       | In Progress / Partially Completed |
| Defect Log                 | Prepared                          |
| Traceability Matrix        | Completed                         |
| Test Execution Report      | Completed                         |
| Test Summary Report        | Completed                         |
| GitHub Portfolio Structure | Completed                         |

---

## Next Steps

Planned next steps include:

1. Complete any remaining pending Login evidence screenshots.
2. Review the Login workbook for consistency after all screenshots are captured.
3. Add final evidence links to the evidence index.
4. Upload the completed project folder to GitHub.
5. Continue the TutorialsNinja portfolio with the next module, such as Forgotten Password, Search, Add to Cart, or Shopping Cart.

---

## Notes

This is an independent manual testing portfolio project based on the publicly available TutorialsNinja demo eCommerce application. The testing is limited to user-visible behaviour and does not include backend, database, payment gateway, automation, or production-level security testing.

