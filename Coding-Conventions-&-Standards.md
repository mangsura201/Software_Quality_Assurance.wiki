# Coding Conventions & Standards

The first important thing to note is that a coding standards document is not about right and wrong. It's not about good and bad or which method is better. A coding standards document's purpose is to make sure that all code is designed, written, and laid out the same to make it easier for a developer to switch from one person's work to another without the needed change of mentality to read someone else's style. It's all about uniformity, and nothing about "Right and wrong".

With that in mind, some things you should clarify in a coding standards document are:

## Naming Conventions

There are two popular naming conventions used in programming for naming variables, functions, and other identifiers:

1. **Pascal Casing**
    - In Pascal Case, the first letter of each word is capitalized.
    - It is commonly used for naming classes and types in many programming languages.
    - Use noun or noun phrases for classes and structs.
    - Example: MyAccount, CalculateTotalAmount, SavingsAccount

2. **Camel Casing**
    - In Camel Case, the first letter of the first word is in lowercase, and the first letter of each subsequent concatenated word is capitalized.
    - It is often used for naming variables, functions, and methods in many programming languages.
    - Example: myAccount, calculateTotalAmount, savingsAccount

In both cases, spaces and special characters are typically avoided, and the focus is on creating a readable and consistent naming convention.

3. **Snake Casing**
    - Snake case (stylized as snake_case) is the naming convention in which each space is replaced with an underscore (_) character, and words are written in lowercase. 
    - It is a commonly used naming convention in computing.
    - Example: calculate_total_amount, add_customer

- We prefer to use Pascal Casing for classes and Snake Casing for functions as the naming convention in our project.

## Indentation

Indentation is a critical aspect of coding style and plays a significant role in code readability. It involves adding consistent spaces or tabs at the beginning of lines to visually structure and organize the code.

- Indentation should be done with spaces, not tabs.
- Use 2, 3, or 4 spaces for indentation, but keep it consistent throughout your code.
- We prefer to use 3 spaces or a single tab in our project.

## Layout Convention

Layout conventions in coding standards refer to guidelines regarding the visual arrangement and presentation of code. These conventions ensure consistency in how code is formatted, leading to improved readability and maintainability.

- Guidelines for the placement of braces ({}) are important for defining code blocks.
- We prefer to place braces on a new line in our project.
- Maximum line length is 130 characters.
- Add whitespace around operators, like +, -, ==, etc.
- Always add parentheses after keywords if, else, do, while, for, and foreach.

## Member Order

Member order in coding standards refers to the recommended or required order in which various elements or members should appear within a code file, typically within a class or module. Consistent member order enhances code readability and makes it easier for developers to locate specific elements.

Here is the member order that we will follow in our project:

1. Constants: Declare constants, if any, at the beginning of the class.
2. Static Variables (Class Variables): If a class has static variables, they can be declared next.
3. Instance Variables (Non-Static Variables): Declare instance variables next.
4. Constructors: Place constructors next.
5. Methods: Organize methods by grouping them logically.
6. Properties or Getters and Setters: Place them after methods.

## Commenting

Commenting is an integral part of coding standards, providing essential information about the code to developers, maintainers, and other stakeholders.

Here are some common guidelines for commenting in our project:

1. Use Meaningful Comments: Write comments that add value and provide insights into the code.
2. Comment Formatting: Follow a consistent format for comments.

    - Single-Line Comments:
        - Use the ‘#’ character for single-line comments.
        - Place single-line comments on a line of their own or at the end of a line of code.
        - Example:
            ```python
            x = 5  # This is an inline comment
            ```

    - Multi-Line Comments:
        - For multi-line comments, we can use triple single quotes (''') or triple double quotes (""").
        - Multi-line comments are often used for docstrings (documentation strings) to provide information about modules, classes, functions, or methods.
        - Example:
            ```python
            '''
            This is a multi-line comment.
            '''
            """
            other way to write
            multi-line comments.
            """

## Advantages of Coding Conventions & Standards

- Improve code readability and ease of maintenance.
- Ensure uniformity across the codebase for better collaboration.
- Facilitate smoother and more efficient code reviews.
- Minimize common mistakes and typos.
- Support ongoing development and updates.

So, if we follow coding conventions & standards, the new collaborator and developer can get the overview and details about the project easily. Consequently, they can modify according to the future requirements.
