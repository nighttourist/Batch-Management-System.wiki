# Author:
`Rakibul Haq`

## 1.Coding Standards React.js (Frontend)

***

### 1.1 File Structure
Maintain a clear and consistent folder structure. A commonly used structure is:



![rakkib1](https://github.com/user-attachments/assets/72f080f7-8cf1-4d76-b786-833db58ce57c)

***

### 1.2 File Naming Conventions
Use PascalCase for React components: MyComponent.js.
Use camelCase for hooks, utility functions, and variables: `useAuth.js, calculateAge.js`.

***

### 1.3 Component Structure
Always use functional components with React Hooks over class components, unless there is a specific need for class components.
Keep your components small and reusable. A good rule of thumb is the single responsibility principle—each component should have one responsibility.
Example  code:

![rakib2](https://github.com/user-attachments/assets/6f984a76-c4bb-4069-92a3-d7307102f1f8)

***

### 1.4 JSX Formatting
Always wrap JSX code inside parentheses when it spans multiple lines.
Close tags for all elements, even those like `<img /> or <input />`.
Avoid inline styles unless necessary. Prefer CSS or styled-components.
Example  code:



![rakib3](https://github.com/user-attachments/assets/a1ad9d7e-9050-45b6-9a3f-5f6bc5af922d)

***

### 1.5 Destructuring Props
  Always destructure props to improve readability and avoid accessing props multiple times.



![rakib4](https://github.com/user-attachments/assets/838d2798-f930-48b2-bbbd-85a9ff79c0ed)

***

### 1.6 Error Boundaries
Use error boundaries to catch and handle runtime errors in React components gracefully.
![rakib5](https://github.com/user-attachments/assets/be625773-7816-4ad7-8265-747ebf61d1f4)

***
###  1.7 Avoid Anonymous Functions
Avoid passing anonymous functions in props as it creates a new function on every render.


![rakib6](https://github.com/user-attachments/assets/fbe152f9-114a-4c53-b5fe-e624b89dab76)

***

### 1.8 Styling
Global Styling

***

## 2. Coding Standards for Node.js (Backend)

***

### 2.1 Project Structure
A good project structure for a Node.js app (with Express.js) could look like this,

 
![rakib7](https://github.com/user-attachments/assets/2e271b13-5a04-4cbd-b1fd-360b649f3770)

 
***

### 2.2 Environment Variables
Never hard-code sensitive information (e.g., database credentials, API keys). Use environment variables stored in .env files and access them via process.env.
Example code

![rakib8](https://github.com/user-attachments/assets/41f65fc1-78d4-4d45-ad8f-9782f2b64481)

***

### 2.3 Linting and Code Formatting
Use ESLint for code linting and Prettier for consistent formatting.
For Node.js, you can use an ESLint configuration
 like `eslint-config-airbnb-base`.

***
### 2.4 Security Best Practices
Use helmet to set HTTP headers for security.
Use express-rate-limit to prevent brute-force attacks.
Always sanitize inputs to prevent SQL injection and other malicious attacks.
Example  code:

![rakib9](https://github.com/user-attachments/assets/25201bc4-b68f-4581-9d5c-c9389ef748df)

***

### 2.5 Use Consistent Error Codes
Standardize HTTP response codes (200, 400, 404, 500) and return meaningful messages.
Example code:

![rakib10](https://github.com/user-attachments/assets/c673cf90-ef7e-4964-84c0-dd63f93aabd7)

***


