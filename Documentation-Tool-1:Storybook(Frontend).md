# Storybook Documentation
## Author
`Samia Alam`
## Introduction

### What is Storybook?

Storybook is a frontend workshop for building UI components and pages in isolation. It allows developers to create, view, and test UI components independently of the main app, enabling better management of UI states and edge cases. It is widely used for UI development, testing, and documentation. Storybook is open source and free, used by thousands of teams to streamline their UI workflow.

For official documentation, visit:  
[Storybook Documentation](https://storybook.js.org/docs)

## Installation

1. **How to Install Storybook**  
  ### For NPM
 `npx storybook@latest init`
  ### For PNPM
 `pnpm dlx storybook@latest init`

 ### For YARN
`yarn dlx storybook@latest init`
## After installation the folder like below(example):

![image](https://github.com/user-attachments/assets/ec1f58ca-7047-497b-92bd-98aa485081cc)
![image](https://github.com/user-attachments/assets/0ecb9ee6-653f-411f-a0df-5a0a9d8f7503)


## Basic Information

For a basic introduction to Storybook, you can follow this [YouTube tutorial](https://www.youtube.com/watch?v=BySFuXgG-ow&list=PLC3y8-rFHvwhC-j3x3t9la8-GQJGViDQk).

## Creating Documentation with Storybook

To learn how to create documentation using Storybook, check out this [video tutorial](https://www.youtube.com/watch?v=XfaVRPKXw0w).

## Example

Let's walk through an example of creating a component and its Storybook story.

### Step 1: Create the Component

Create a `Logo` component in `src/components/Logo.jsx`:

![image](https://github.com/user-attachments/assets/6a5d0ce9-5fc3-42f5-ab47-2954bed32dff)

### Step 2: Add Storybook


Create the Storybook file for the `LOgo` component in `src/components/Logo.stories.jsx`:
![image](https://github.com/user-attachments/assets/51fd5b56-0f32-47eb-8222-bf3b307063e8)
## Output:

![image](https://github.com/user-attachments/assets/3ba9bf1a-5975-47b7-ab21-80b5a3a7648f)

## Advantages and Disadvantages of Storybook



### Advantages

- **Isolated Development**: Develop and test UI components in isolation without needing to run the entire application.
- **Documentation**: Automatically generates a UI component library for documentation.
- **Collaboration**: Makes it easier for developers and designers to collaborate on UI design.
- **Testing**: Helps in visual and interaction testing of components.
- **Cross-browser Testing**: Facilitates checking components in different browsers with ease.

### Disadvantages

- **Setup Time**: Initial setup and configuration may take time, especially for large projects.
- **Maintenance**: Requires regular updates to keep the Storybook environment in sync with your codebase.
- **Resource-Intensive**: Running Storybook in development mode can consume a significant amount of memory and CPU.

