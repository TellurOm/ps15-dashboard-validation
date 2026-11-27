# PS 15 — Dashboard Widget Validation

A **Software Testing Mini-Project** built with **Selenium WebDriver 4**, **TestNG 7**, and **Maven**.  
Tests the [OrangeHRM Demo](https://opensource-demo.orangehrmlive.com) HR application using the **Page Object Model (POM)** design pattern.

**Author:** Aryan Singh  
**Framework:** Selenium 4 + TestNG 7 + ExtentReports 5  
**Pattern:** Page Object Model (POM)

---

## 🧪 Test Cases (7 Total)

### Dashboard Widget Visibility (4 tests)
Verifies that the following widgets are visible on the Dashboard:
- Time at Work
- My Actions
- Quick Launch
- Buzz Latest Posts

### Quick Launch Navigation (3 tests)
Clicks each shortcut and verifies the browser navigates to the correct route:
- **Assign Leave** → `/leave/assignLeave`
- **Leave List** → `/leave/viewLeaveList`
- **Timesheets** → `/time/viewEmployeeTimesheet`

> Tests do **not** submit any forms or modify employee data.

---

## 🏗️ Project Structure

```
src/test/java/
├── base/BaseTest.java                  # Browser setup & teardown
├── pages/
│   ├── LoginPage.java                  # Admin login
│   ├── NavigationBar.java              # Dashboard nav link
│   ├── DashboardPage.java              # Heading & URL route check
│   ├── WidgetSectionPage.java          # Widget title verification
│   └── QuickLaunchPage.java           # Shortcut button clicks
├── tests/DashboardValidationTest.java  # All 7 test methods
└── utils/
    ├── DriverFactory.java              # Chrome browser factory
    └── ExtentManager.java             # HTML report listener
```

---

## 🚀 How to Run

**Prerequisites:** Java 17+, Maven, Google Chrome. Selenium Manager auto-downloads ChromeDriver.

```sh
# Run tests (headless by default)
mvn test

# Run with browser window visible
mvn test -Dheadless=false

# Run with auto-retry on flaky network
mvn test -Dsurefire.rerunFailingTestsCount=2
```

Use `-DbaseUrl`, `-Dusername`, and `-Dpassword` to target a different test instance.

---

## 📊 Reports

- **Extent HTML Report:** `target/extent-report.html`
- **Surefire Raw Results:** `target/surefire-reports/`

```sh
open target/extent-report.html
```
