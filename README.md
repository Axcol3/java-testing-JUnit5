# JUnit 5 & Mockito Mastery Project

This project is a comprehensive practical guide to modern Java testing. It covers everything from basic assertions to advanced features like dependency injection, parallel execution, and mocking with Mockito.

---

##  Overview

The goal of this repository is to demonstrate the full capabilities of **JUnit 5 (Jupiter)** and **Mockito** through practical examples. It serves as a reference for writing clean, maintainable, and efficient unit tests for Java applications.

##  Tech Stack

* **Java 11+**
* **Maven** (Build & Dependency Management)
* **JUnit 5 (Jupiter)** (Core Testing Framework)
* **Mockito** (Mocking Framework)

---

##  Project Structure

The project follows the standard Maven directory layout:

* **`src/main/java/org/example`**: Contains the business logic.
    * `BankAccount.java`: Core logic for account operations.
    * `CalculateMethods.java`: Utility methods for mathematical operations.
    * `BankAccountParameterResolver.java`: Custom JUnit 5 extension for Dependency Injection.
      
###  Full Test Suite (`src/test/java`)
The project includes **16 test classes**, each focusing on a specific testing capability:

| Test Class | Feature Demonstrated |
| :--- | :--- |
| **`BankAccountTest`** | Basic assertions and core functionality. |
| **`BankAccountBaforeAndAfterTest`** | Lifecycle hooks (`@BeforeEach`, `@AfterEach`). |
| **`BankAccountDITest`** | Dependency Injection with custom `ParameterResolver`. |
| **`BankAccountParameterizedTestTest`** | Data-driven tests via `@ValueSource` and CSV. |
| **`BankAccountParallelExecutionTest`** | Concurrent test execution performance. |
| **`BankAccountNestedTest`** | Hierarchical organization using `@Nested`. |
| **`BankAccountAssumptionTest`** | Programmatic test skipping via `Assumptions`. |
| **`BankAccountConditionalTest`** | Running tests based on OS, JRE, or System Props. |
| **`BankAccountTimeoutTest`** | Asserting execution time limits. |
| **`BankAccountOrderedExecutionTest`** | Controlling test order with `@TestMethodOrder`. |
| **`BankAccountRepeatedTestTest`** | Running the same test multiple times for stability. |
| **`BankAccountDisabledTest`** | Proper way to ignore tests using `@Disabled`. |
| **`CalculateMethodMockitoTest`** | Advanced mocking and verification with Mockito. |
| **`CalculateMethodsTest`** | Unit tests for utility calculation logic. |
| **`CodeTest`** | Standard unit testing for general logic. |
| **`preparingCode/TestableCodeTest`** | Testing code specifically refactored for testability. |
---

##  Key Testing Concepts Covered

### 1. JUnit 5 Lifecycle & Basics
* **Lifecycle Hooks**: Efficient use of `@BeforeEach`, `@AfterEach`, `@BeforeAll`, and `@AfterAll`.
* **Assertions**: Standard, grouped (`assertAll`), and exception testing (`assertThrows`).
* **Assumptions**: Dynamically skipping tests based on specific conditions using `Assumptions`.

### 2. Advanced Testing Techniques
* **Nested Tests**: Organizing tests into logical hierarchies using `@Nested`.
* **Dependency Injection**: Using custom `ParameterResolver` to inject test data.
* **Parameterized Tests**: Running a single test with multiple data sets (`@ValueSource`, `@CsvFileSource`).
* **Timeouts & Repetitions**: Testing for performance limits and flaky behavior.

### 3. Execution & Control
* **Parallel Execution**: Configured via `junit-platform.properties` to reduce total test time.
* **Ordered Execution**: Controlling the sequence of test methods when state matters.
* **Conditional Testing**: Enabling or disabling tests based on OS, JRE, or custom conditions.

### 4. Mocking with Mockito
* Isolating classes by mocking external dependencies.
* Verifying method interactions and stubbing complex return values.

---

## 💻 How to Run

To execute the entire test suite, use the following Maven command:

```bash
mvn clean test
