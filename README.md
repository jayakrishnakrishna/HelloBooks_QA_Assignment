HelloBooks QA Automation Assignment 
 
 Author  
B. Jayakrishna  
QA Automation Intern Candidate  
krishnajaya200003@gmail.com

 Project Overview  
This project automates the Login and Signup/Onboarding workflows of the HelloBooks finance/accounting SaaS application using Playwright (Java).  
It validates user authentication, input validations, password policy, and OTP-based signup using Mailinator temporary email service.  

The assignment was created to assess end-to-end QA automation capability  from test design to execution and reporting.  

 Tools & Technologies  
| Category | Tool/Tech |
|-----------|-----------|
| Language | Java 11+ |
| Framework | Playwright for Java |
| Build Tool | Maven |
| Test Runner | TestNG |
| Design Pattern | Page Object Model (POM) |
| Reporting | Playwright HTML Report / PDF Summary |
| Email Handling | Mailinator (OTP verification) |

 Scope of Testing  
Signup / Onboarding
- Happy path signup with OTP verification  
- Required field & format validations  
- Weak/invalid password rejection  
- Duplicate email and error messages  
- Onboarding wizard field checks and navigation  

Login
- Valid and invalid login  
- Remember-Me functionality  
- Logout and session invalidation  
- Session timeout and cookie security  

 Automation Framework Structure  
HelloBooks_QA_Assignment/
┣ 📁 pages/ → Page Object classes (LoginPage, SignupPage)
┣ 📁 tests/ → Test classes (LoginTests, SignupTests)
┣ 📁 utils/ → Utilities (ConfigReader, MailinatorHelper)
┣ 📁 reports/ → Execution reports & screenshots
┣ 📄 pom.xml → Maven dependencies
┣ 📄 HelloBooks_TestCases.xlsx
┣ 📄 DefectLog.xlsx
┣ 📄 ExecutionReport_HelloBooks.pdf
┗ 📄 README.md

---

## 🔐 OTP Handling with Mailinator  
- Unique email generated dynamically:  
  `qa.automation.<timestamp>@mailinator.com`  
- OTP is fetched from Mailinator inbox via API/UI.  
- OTP value is extracted and entered automatically into the HelloBooks verification page.  
- If Mailinator is blocked, OTP can be mocked using a preset environment variable.


Setup Instructions  
 Clone the Repository  
bash
git clone https://github.com/jayakrishnakrishna/HelloBooks_QA_Assignment.git
cd HelloBooks_QA_Assignment
Install Dependencies
mvn clean install
Run Tests (Headless)
mvn test
View HTML Report
npx playwright show-report
or open the generated report:
/reports/index.html
 Test Case Coverage
Suite	Count	Example Scenarios
Signup	13	Happy path, validation, OTP, duplicate email
Login	12	Valid login, invalid credentials, Remember Me, logout

Total: 25 test cases (P1, P2, P3 priorities)
Refer to HelloBooks_TestCases.xlsx for full documentation.
Reporting

Detailed HTML/PDF report generated after each run.
Screenshots captured for failed tests.
Summary included in ExecutionReport_HelloBooks.pdf.
