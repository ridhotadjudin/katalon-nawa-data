![Katalon Studio](https://img.shields.io/badge/Katalon_Studio-00796B?style=flat-square&logo=katalon&logoColor=white)
![Groovy](https://img.shields.io/badge/Groovy-4298B8?style=flat-square&logo=apachegroovy&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

# 🧪 Katalon Studio — Nawa Data Web Testing

Automated WEBUI test project built with **Katalon Studio** for the **Nawa Data** mock website. The project leverages Katalon's Object Repository, Data Files, and multiple execution profiles for comprehensive web application testing. Migrated to Katalon v5.9.0 with Gradle build support for CLI execution.

---

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Getting Started](#-getting-started)
- [Test Scenarios](#-test-scenarios)
- [Design Patterns](#-design-patterns)
- [CI/CD](#-cicd)
- [Author](#-author)

---

## ✨ Features

- **Object Repository** — Centralized element locator management for maintainable test objects
- **Data Files** — Parameterized testing with external data sources for flexible test execution
- **Multiple Profiles** — Environment-specific execution profiles for different testing stages
- **Test Suites** — Organized test execution grouping for targeted and regression testing
- **Gradle Integration** — CLI-based execution via Gradle for CI/CD pipeline compatibility
- **Console Properties** — Pre-configured CLI execution settings for headless and remote runs

---

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| Katalon Studio v5.9.0 | Integrated test automation platform |
| Groovy | Test scripting language |
| Selenium WebDriver | Browser automation engine (embedded) |
| Gradle | Build automation and CLI execution |
| Object Repository | Web element management |
| Data Files | Test data parameterization |

---

## 📁 Project Structure

```
katalon-nawa-data/
├── Test Cases/                     # Test case definitions
│   └── ...                         # Individual test case folders
├── Test Suites/                    # Test suite configurations
│   └── ...                         # Suite execution definitions
├── Scripts/                        # Groovy test scripts
│   └── ...                         # Script implementations
├── Keywords/                       # Custom keyword definitions
│   └── ...                         # Reusable keyword libraries
├── Data Files/                     # External test data
│   └── ...                         # CSV, Excel data files
├── Object Repository/              # Web element locators
│   └── ...                         # Page-organized objects
├── Profiles/                       # Execution profiles
│   └── ...                         # Environment configurations
├── console.properties              # CLI execution configuration
├── build.gradle                    # Gradle build script
├── katalonNawaData.prj             # Katalon project file
└── README.md
```

---

## 📋 Prerequisites

- **Katalon Studio** v5.9.0 or higher
- **Java JDK** 8+
- **Google Chrome** / **Mozilla Firefox** browser
- **Gradle** 4.x+ (for CLI execution)

---

## 🚀 Getting Started

### Opening the Project

1. Launch **Katalon Studio**
2. Select **File → Open Project**
3. Navigate to the project directory and select `katalonNawaData.prj`
4. Wait for the project to fully load and resolve dependencies

### Running Tests via Katalon Studio

1. Open the **Test Suites** panel in the sidebar
2. Double-click the desired test suite
3. Click the **Run** button and select the target browser
4. View results in the built-in **Log Viewer** and **Report** tabs

### Running Tests via CLI (Gradle)

```bash
# Execute tests using console properties
katalonc -projectPath="katalonNawaData.prj" \
         -retry=0 \
         -statusDelay=15 \
         -browserType="Chrome" \
         -propertiesFile="console.properties"

# Execute via Gradle
gradle katalonExecute
```

---

## 🧪 Test Scenarios

| Scenario Name | Type | Description |
|---|---|---|
| Website Navigation | Functional | Validates navigation across all main pages and verifies correct page loading |
| Form Submission | Functional | Tests form input fields, validation rules, and successful data submission |
| Data Validation | Data-Driven | Verifies application behavior against multiple data sets from Data Files |
| Element Interaction | UI | Validates clicks, hover actions, dropdowns, and dynamic element interactions |
| Profile-Based Execution | Configuration | Runs test suites under different execution profiles to verify environment-specific behavior |
| Suite Execution | Regression | Executes the full test suite collection to validate end-to-end application integrity |

---

## 🏗 Design Patterns

### Object Repository Pattern

All web element locators are managed centrally in the Object Repository, organized by page. When the application UI changes, only the repository entries need updating — test scripts remain untouched. This single-source-of-truth approach drastically reduces maintenance overhead.

### Data-Driven Testing

Test data is separated from test logic using Katalon's Data Files feature. Test cases bind to external CSV or Excel data, enabling the same test flow to run against dozens of input combinations without duplicating scripts.

### Profile-Based Configuration

Execution profiles store environment-specific variables such as URLs, credentials, and feature flags. Switching between development, staging, and production environments requires only selecting a different profile — no code changes needed.

### Keyword Abstraction

Custom keywords encapsulate complex multi-step actions into single reusable units. This promotes the DRY principle and allows test cases to read like high-level business workflows rather than low-level automation scripts.

---

## 🔄 CI/CD

The project supports headless CLI execution through `console.properties`, making it ready for integration with CI/CD pipelines:

```yaml
# Example GitHub Actions step
- name: Run Katalon Tests
  run: |
    katalonc -projectPath="katalonNawaData.prj" \
             -retry=0 \
             -statusDelay=15 \
             -browserType="Chrome (headless)" \
             -propertiesFile="console.properties"
```

| Configuration | Description |
|---|---|
| `console.properties` | Pre-configured CLI execution parameters |
| Gradle build | Enables `gradle katalonExecute` for pipeline-friendly execution |
| Headless mode | Supports `Chrome (headless)` for server environments without a display |

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Ridho Tadjudin**

[![Website](https://img.shields.io/badge/Website-ridhotadjudin.id-blue?style=flat-square&logo=google-chrome&logoColor=white)](https://ridhotadjudin.id)
[![GitHub](https://img.shields.io/badge/GitHub-ridhotadjudin-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ridhotadjudin)

