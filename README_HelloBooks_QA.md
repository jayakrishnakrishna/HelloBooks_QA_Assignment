# 📘 README.md — HelloBooks QA Automation Assignment

### 🧩 Project Overview
This project automates the **Login** and **Signup/Onboarding** workflows of the **HelloBooks** application using **Playwright (Java)**.  
The goal is to validate functional correctness, field-level validations, password policy enforcement, and the OTP-based verification flow using a temporary email solution (**Mailinator**).

---

### ⚙️ Tools & Technologies
- **Language:** Java 11+  
- **Automation Framework:** Playwright for Java  
- **Build Tool:** Maven  
- **Test Runner:** TestNG  
- **Design Pattern:** Page Object Model (POM)  
- **Reporting:** Playwright HTML Report / Allure Report (optional)  
- **Email Handling:** Mailinator for OTP verification  

---

### 🧠 Scope of Automation
**In-scope journeys:**
1. **Signup / Onboarding**
   - Happy path signup with OTP verification  
   - Required field & format validations  
   - Password policy, masking & duplicate handling  
   - Onboarding steps validation (organization setup, etc.)
2. **Login**
   - Valid & invalid login attempts  
   - Remember Me  
   - Logout & session invalidation  
   - Security checks (cookies, lockout)

---

### 🧪 Test Suite Structure
```
HelloBooks_QA_Assignment/
 ┣ 📁 pages/
 ┃ ┣ LoginPage.java
 ┃ ┗ SignupPage.java
 ┣ 📁 tests/
 ┃ ┣ LoginTests.java
 ┃ ┗ SignupTests.java
 ┣ 📁 utils/
 ┃ ┣ ConfigReader.java
 ┃ ┗ MailinatorHelper.java
 ┣ 📁 reports/
 ┃ ┗ index.html
 ┣ 📄 pom.xml
 ┣ 📄 README.md
 ┗ 📄 HelloBooks_TestCases.xlsx
```

---

### 🔐 Mailinator OTP Handling (Temporary Email)
To handle OTP verification during signup, the test suite dynamically generates a unique Mailinator email using a timestamp.

**Example:**  
```
qa.automation.<timestamp>@mailinator.com
```

**Process:**  
1. After signup submission, OTP is sent to the Mailinator inbox.  
2. The automation uses **Mailinator’s public API/UI** to fetch the latest email.  
3. Extract OTP from the message body.  
4. Enter OTP into the verification form and complete onboarding.

If Mailinator is rate-limited, manual OTP entry can be done for one test, while the rest mock the OTP value via environment variable.

---

### 🧰 Setup Instructions

#### 1️⃣ Clone the Repository
```bash
git clone https://github.com/<your-username>/HelloBooks_QA_Assignment.git
cd HelloBooks_QA_Assignment
```

#### 2️⃣ Install Dependencies
```bash
mvn clean install
```

#### 3️⃣ Run Tests (Headless Mode)
```bash
mvn test
```

#### 4️⃣ Run in UI Mode (for debugging)
```bash
mvn exec:java -Dexec.mainClass="com.hellobooks.Main" -Dheadless=false
```

#### 5️⃣ Generate and View Report
After execution, Playwright automatically generates an HTML report:
```bash
npx playwright show-report
```
or open:
```
/reports/index.html
```

---

### ⚙️ Environment Configuration
You can modify test data and URLs in `.env` or `ConfigReader.java`.

| Parameter | Description | Example |
|------------|--------------|----------|
| baseURL | Target UAT URL | https://dev.hellobooks.ai/ |
| otpMode | Manual / Mailinator / Mock | Mailinator |
| browser | chromium / firefox / webkit | chromium |

---

### 🧾 Test Case Coverage Summary
| Suite | Count | Example Scenarios |
|--------|--------|-------------------|
| Signup | 13 | Happy Path, Validation, OTP, Duplicate Email, Onboarding |
| Login | 12 | Valid Login, Invalid Password, Remember Me, Logout |

Total: **25 test cases** (P1, P2, P3 priority mix)  
Refer to: `HelloBooks_TestCases.xlsx`

---

### 📊 Reporting & Artifacts
After test execution:
- HTML report auto-generated under `/reports`
- Screenshots captured for failures
- Summary includes pass/fail counts and error details

---

### 🚀 Bonus: CI Integration (Optional)
To run tests in CI (like GitHub Actions or Jenkins):
```bash
mvn clean test -Dheadless=true
```
You can add a step:
```yaml
- name: Run Playwright Tests
  run: mvn test
```

---

### 🐞 Defect Log (If Applicable)
Any observed issues are documented in `DefectLog.xlsx` with steps, screenshots, and severity levels.

---

### 👤 Author
**B. Jayakrishna**  
QA Automation Intern Candidate  
**Email:** krishnajaya200003@gmail.com  
**Tools:** Java • Playwright • TestNG • Maven  

---

### 💬 Notes
- This assignment focuses on maintainable automation practices and real-world OTP verification simulation.  
- The code follows modular, reusable patterns to simplify scalability and CI/CD integration.  
