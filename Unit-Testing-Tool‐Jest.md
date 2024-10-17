`Author`:
Samia Alam

# Jest Documentation


## 1. Introduction

### 1.1 What is a Unit Testing Tool?
Unit testing tools are software applications that help developers automate the testing of individual components or functions of a program. They allow for the isolation of specific sections of code to verify their correctness, ensuring that each unit performs as intended. These tools provide features like test case creation, execution, and reporting. Popular examples include Jest, Mocha, and JUnit.

### 1.2 What is Jest?
Jest is a JavaScript testing framework developed by Facebook, primarily used for testing React applications. It provides a simple API for writing and running tests and supports features like mocking, code coverage, and snapshot testing. Jest’s built-in watch mode also allows developers to run tests automatically as they make changes to the code.

### 1.3 Key Features
- **Zero Configuration**: Jest requires minimal setup, allowing for quick integration into projects.
- **Mocking Capabilities**: It provides built-in functions to easily mock modules and functions for isolated testing.
- **Snapshot Testing**: Jest can capture the rendered output of components and track changes over time, helping to identify unexpected UI changes.

For more information, check the official documentation [here](https://jestjs.io/docs/getting-started).

---

## 2. Installation and Usage

### 2.1 Installation

1. Install Node.js if it’s not already installed on your system. You can download it from [here](https://nodejs.org/en/download/package-manager).
2. Install Jest using the following commands:
   ```bash
   npm install --save-dev jest
   yarn add --dev jest
   pnpm add --save-dev jest
