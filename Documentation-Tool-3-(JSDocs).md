# author : 
`Abdus Salam`

# *JSDocs Documentation*

<img src = "https://github.com/user-attachments/assets/6eccc038-75aa-4f51-b3ad-30ff41cc851f" alt = "JS Docs" width = "400" height = "200"/>

## *1 Introduction*
### *1.1 What is JSDocs ?*
JSDoc is a documentation generator for JavaScript that allows developers to create documentation from their JavaScript source code comments. It provides a simple way to add inline documentation that can be extracted to generate HTML files or other formats, which makes it easier for developers and teams to understand, use, and maintain the code.
### *1.2 Key Features*
-	Supports documenting functions, classes, methods, variables, and objects.
-	Works with most modern JavaScript (ES6+) features, including classes and modules.
-	Supports type annotations for better tooling and understanding, helping with type safety.
-	Can generate HTML pages for easy viewing of documentation.

## *2 Installation and Usage*
### 2.1 Installation:
1. Install Node.js if it's not already installed on your system. You can download it from the [Node.js website](https://nodejs.org/).
2. Install JSDoc globally by running the following command in your terminal:
    ```bash
    npm install -g jsdoc
    ```

### 2.2 How JSDoc Works:
JSDoc works by reading special comment blocks in your JavaScript code and then converting these comments into structured documentation.

#### Basic Example:
<img width="297" alt="js" src="https://github.com/user-attachments/assets/bf224140-20d9-4460-ad36-f1a8b71de69f">


- **For see details:** [Click here](https://youtu.be/F9U3GZvjzlU?si=2JFPgzpWXWkHFfwV)

### *2.3 JSDocs Tags*

-	@param - Describes a parameter of a function.
-	@returns - Describes what a function returns.
-	@type - Describes the type of a variable.
-	@class - Marks a comment for a class.
-	@constructor - Marks a constructor method.
-	@throws - Describes exceptions thrown by the function.


## *3 Props And Cons of JSDocs* 
### *3.1 Why JSDocs ?*

- **Improved Code Readability :** Inline comments with standard formats help developers and team members understand the functionality of the code better.
- **Supports Modern JavaScript :** JSDoc can work with ES6+ classes, modules, and other advanced features.
- **Type Checking and Tooling :** When paired with editors like VSCode, JSDoc annotations can provide in-line type checking and autocompletion, making development smoother.
- **Easy Documentation Generation :** Automatically generates well-structured and navigable HTML documentation.
- **Free and Open-Source :** JSDoc is free to use and open-source, which makes it accessible to all developers.

### *3.2 Why not JSDocs*

- **Manual Maintenance :** Developers need to manually update the comments every time the code changes. Otherwise, the generated documentation might become outdated.
- **Limited Beyond JavaScript :** While primarily designed for JavaScript, it doesn't support languages outside of the JavaScript ecosystem as well as tools like Doxygen or Sphinx do.
- **Learning Curve :** For developers not familiar with documenting code, learning all the JSDoc tags can take time, especially in large codebases.

                
