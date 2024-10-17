`Author`:
Samia Alam

# Jest Documentation


## 1. Introduction

### 1.1 What is a Unit Testing Tool?
Unit testing tools are software applications that help developers automate the testing of individual components or functions of a program. These tools allow developers to isolate specific sections of code to verify their correctness, ensuring that each unit performs as intended. They assist in creating, executing, and reporting on test cases, making it easier to detect and fix issues at the component level before they propagate throughout the system. Examples of popular unit testing tools include:
- **Jest**: A JavaScript testing framework developed by Facebook.
- **Mocha**: A flexible JavaScript testing framework running on Node.js.
- **JUnit**: A unit testing framework for Java, commonly used for testing Java applications.

### 1.2 What is Jest?
Jest is a widely used JavaScript testing framework, developed by Facebook, designed primarily for testing React applications but also suitable for other JavaScript projects. Jest simplifies the process of writing, running, and organizing tests. It includes built-in tools for mocking, code coverage, and snapshot testing, making it a powerful tool for unit testing.

#### Features of Jest:
- **Simple API**: Jest provides a simple yet powerful API for writing tests, which is easy to learn and use.
- **Mocking**: Jest includes built-in functionality for mocking functions and modules, enabling isolated testing of individual components.
- **Code Coverage**: Jest can automatically track which parts of your code are covered by tests, generating detailed coverage reports.
- **Snapshot Testing**: Jest allows developers to capture and compare component outputs over time, helping track unexpected UI changes.
- **Watch Mode**: Jest's watch mode allows tests to run automatically whenever code changes, making testing a continuous process.
- **Parallel Test Execution**: Jest runs tests in parallel, improving test execution speed and efficiency.

For more information, check the official [Jest documentation](https://jestjs.io/docs/getting-started).

---

## 2. Installation and Usage

### 2.1 Installation

1. **Install Node.js**:  
   Node.js is required to use Jest. If it's not already installed, download it from the [official Node.js download page](https://nodejs.org/en/download/package-manager).

2. **Install Jest**:  
   After setting up Node.js, you can install Jest using one of the following package managers:
   - Using `npm`:
     ```bash
     npm install --save-dev jest
     ```
   - Using `yarn`:
     ```bash
     yarn add --dev jest
     ```
   - Using `pnpm`:
     ```bash
     pnpm add --save-dev jest
     ```

For a step-by-step guide on how to install Jest, you can watch this [YouTube video](https://www.youtube.com/watch?v=ZnIv8u2-XrA).

### 2.2 How Jest Works
Jest works by executing test files that contain defined test cases and assertions. These test cases compare actual outputs of your code against expected results. If the output matches the expected value, the test passes; otherwise, it fails. Jest uses a test runner to identify and run test cases, generating detailed reports on test success or failure.

#### Key Concepts:
- **Test Cases**: These are the individual pieces of logic that check specific behaviors of a function or component.
- **Assertions**: Assertions are used within test cases to compare the actual output against expected output.
- **Test Runner**: Jest's test runner is responsible for identifying test files, executing tests, and reporting the results.

### 2.3 A Quick Guide to Using Jest for Unit Testing

#### Step 1: Environment Setup
- Install **Node.js** if it's not already installed.

#### Step 2: Initialize Your Project
- Create a new project folder and run the following command to initialize the project:
   ```bash
   npm init

### Step 3: Add Jest to `package.json`
In your `package.json` file, add the following section to define the `"test"` script that will be used to run Jest:

```json
{
  "scripts": {
    "test": "jest"
  }
}
```
### Step 4: Create a `src` Folder
Inside your project directory, create a folder called `src`. This will be the directory of your JavaScript and test files. For example:

```
project/
└── src/
    ├── math.js
    └── math.test.js
```

### Step 5: Install Jest
Install Jest as a development dependency using npm:

```bash
npm install --save-dev jest
```

### Step 7: Install Babel for Jest (Optional)
To integrate Babel with Jest, you need to install the necessary Babel dependencies. Run the following commands:

```bash
npm install --save-dev babel-jest
npm install @babel/preset-env --save-dev

```

### Step 8: Write JavaScript Files and Tests
Create your main JavaScript file and a corresponding test file. For example, if you have a file `math.js` with an `add()` function, your `math.test.js` file would test this function:

**`math.js`:**

```javascript
function add(a, b) {
  return a + b;
}

module.exports = add;
```
```
const add = require('./math');

test('adds 1 + 2 to equal 3', () => {
  expect(add(1, 2)).toBe(3);
});
```


### Step 9: Run Tests
Run your tests by typing the following command in your terminal:

```bash
npm test
```

### After that  we will see the output like below:

![Screenshot 2024-10-15 132216](https://github.com/user-attachments/assets/fde66edd-ad7e-4701-911d-58c33a58d1a9)

 ### 3.2 Advantages
- **Easy Setup:** Jest requires minimal configuration, making it quick to integrate into projects, especially React applications.
- **Snapshot Testing:** It allows developers to capture the rendered output of components, making it easy to track UI changes over time.
- **Built-in Mocking:** Jest provides powerful mocking capabilities to isolate tests, helping to ensure that unit tests remain focused on specific functionality.
- **Rich Reporting:** Jest offers detailed test reports, including coverage statistics, which help identify untested parts of the codebase.
- **Active Community and Ecosystem:** As a popular framework, Jest has extensive documentation, community support, and a range of plugins that enhance its functionality.

---

### 3.3 Disadvantages
- **Performance with Large Codebases:** In very large projects, Jest can become slower compared to some other testing frameworks due to its extensive feature set.
- **Learning Curve for Advanced Features:** While basic usage is straightforward, mastering advanced features like custom matchers and configuration can be challenging for beginners.
- **Compatibility Issues:** Some legacy code or specific configurations may not work seamlessly with Jest, requiring additional setup or workarounds.
