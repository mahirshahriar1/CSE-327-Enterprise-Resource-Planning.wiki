# Coding Standards for - ERP System

**Programming Language:** Golang (Backend), HTML/CSS/JS (Frontend)  
**Architecture:** Model-View-Controller (MVC)

---

## Backend (Golang) Coding Standards

### 1. Project Structure
We follow a clear, organized project structure to maintain modularity and scalability:
- **`/controllers`**: Houses all the controller logic for handling requests and responses.
- **`/models`**: Contains the database schema and business logic.
- **`/views`**: Stores HTML templates (if using server-side rendering).
- **`/services`**: Service-layer logic that connects controllers to models.
- **`/config`**: Configuration files (e.g., environment settings, database URLs).
- **`/routes`**: Routing logic to map URLs to controllers.
- **`/middlewares`**: Custom middleware for request handling, validation, and authentication.
- **`/utils`**: Helper functions, constants, and reusable utilities.

### 2. Code Style
- **Use `gofmt`:** Enforce consistent formatting using `gofmt`. Integrate it into your development workflow to auto-format code on save.
- **Function Naming:** Use `PascalCase` for public functions and `camelCase` for private ones.
- **Struct Naming:** Use `PascalCase` for struct types and abbreviations (e.g., `type CustomerInfo struct`).
- **Prefer Short Names:** Golang encourages concise naming, but names should remain descriptive. Avoid one-letter variables unless in very short contexts (e.g., loops).
- **Avoid Naked Returns:** Prefer explicit return statements for better readability.
- **Error Handling:** Always handle errors explicitly, using idiomatic error patterns like:
    ```go
    if err != nil {
        return nil, fmt.Errorf("description: %w", err)
    }
    ```

### 3. Error Handling
- Use Go’s built-in error interface. Return errors to the calling function rather than logging them directly inside business logic.
- Wrap errors with context for easier debugging (e.g., using `fmt.Errorf` with `%w` to chain errors).

### 4. Environment Configurations
- Use `.env` or config files for all environment-dependent variables:
  - `DB_URL`
  - `PORT`
  - `SECRET_KEY`
- Leverage Go's `os.Getenv` and `github.com/joho/godotenv` for environment management.
- Do not hard-code secrets or keys; use environment variables for better security.

### 5. Concurrency
- Use Goroutines and channels carefully to avoid race conditions. Always use Go's `sync` package for synchronization needs (e.g., `WaitGroup`, `Mutex`).
- Avoid global state as much as possible. Prefer dependency injection to pass around instances.

### 6. Logging
- Use a structured logger like `logrus` or `zap` for all logging. Ensure logs are JSON structured for easier parsing in production environments.
- Log at appropriate levels (`info`, `debug`, `error`, etc.).

---

## Frontend (HTML, CSS, JS) Coding Standards

### 1. HTML Structure and Practices
- Follow **semantic HTML5** principles (e.g., use `header`, `footer`, `nav`, `article`).
- Ensure proper nesting and indentation for better readability.
- Keep views modular: split reusable HTML components into partials for easier maintenance.

### 2. CSS Practices
- Use **BEM (Block Element Modifier)** naming convention to maintain consistent CSS structure. Example:
  ```css
  .button { ... }
  .button--primary { ... }
  .button__icon { ... }
- Minimize CSS specificity to avoid deep nesting. Keep it flat for better performance.
- Utilize a global CSS file for base styles `(global.css)`, with component-specific styles in separate files `(e.g., CustomerList.css)`.

## JavaScript/TypeScript Practices

### 1. Variable Declaration
- **Use `const`**: Prefer `const` for variables that won't be reassigned and `let` for those that will. Avoid using `var`.
- **Naming Conventions**:
  - Use `camelCase` for variables and functions.
  - For class names, use `PascalCase` (e.g., `class UserService`).

### 2. Modular Code
- **Split Large Files**: Break down large files into smaller, more manageable modules and functions.
- **Organize by Feature**: Group related scripts together in a single folder to keep the structure feature-oriented.
- **ES6 Features**:
  - Always use **arrow functions** for consistency and to maintain lexical scoping.
  - Use **template literals** instead of string concatenation for cleaner and more readable code:
    ```js
    const greeting = `Hello, ${name}`;
    ```

### 3. Event Handling
- **Avoid Inline Event Handlers**: Do not add event handlers directly in HTML. Instead, use `addEventListener` in JavaScript to manage events.
- **Prefer Delegation**: Use event delegation for handling events, especially when dealing with dynamically generated elements.

### 4. Naming Conventions
- **Files**: Use `camelCase` for JavaScript files and `PascalCase` for React components (if applicable).
- **Functions**: Follow `camelCase` for function and method names.
- **CSS Classes**: Use descriptive names and follow the **BEM (Block, Element, Modifier)** convention for consistency.

## 3. JavaScript Practices

### Variable Declaration
- Prefer `const` over `let` and avoid `var` altogether.
- Use `camelCase` for variables and functions.
- For class names, use `PascalCase` (e.g., `class UserService`).

### Modular Code
- Split large files into smaller modules and functions.
- Organize by feature, grouping related scripts together under a single folder.

### Use ES6 Features
- Always use arrow functions for consistency and lexical scoping.
- Use template literals instead of string concatenation for cleaner code:
  
  ```js
  const greeting = `Hello, ${name}`;

### 4. Event Handling
- Avoid inline event handlers in HTML. Instead, add event listeners in JavaScript.
- Prefer delegation for event handling, especially for dynamically generated elements.

### 5. Naming Conventions
- **Files**: Use `camelCase` for JavaScript files, and `PascalCase` for React components (if React is used).
- **Functions**: Follow `camelCase` for function and method names.
- **CSS Classes**: Use descriptive names and follow the BEM (Block, Element, Modifier) methodology for consistency.

### 6. Async Code
- Use `async/await` for handling asynchronous operations.
  
  ```js
  async function fetchData() {
      try {
          const response = await fetch('/api/data');
          const data = await response.json();
          // handle data
      } catch (error) {
          console.error('Error fetching data:', error);
      }
  }

### 7. Frontend Security

- **Input Validation**: Always validate user input both client-side and server-side.
- **Sanitize Inputs**: Prevent XSS (Cross-Site Scripting) attacks by sanitizing any user inputs that could be used to manipulate the DOM.
- **Use HTTPS**: Ensure all API calls and data exchanges happen over HTTPS.

# Testing  Guide

Ensuring robust and reliable functionality is essential. Testing in both backend and frontend helps maintain code quality and catch potential issues early. This guide outlines testing strategies and best practices for this project.

### 1.1 Unit Testing

- **Objective**: Validate each module (e.g., models, controllers, services) to confirm they perform as expected.
- **Structure**: 
  - Place unit tests alongside their respective modules.
  - Use the `_test.go` suffix for Go test files to differentiate them from production code.

- Example:
    ```go
    // user_test.go
    func TestGetUserByID(t *testing.T) {
        result := GetUserByID(1)
        if result.Name != "John Doe" {
            t.Errorf("Expected 'John Doe', got %v", result.Name);
        }
    }

### 1.2 Backend Testing

- **Framework**: Use Golang’s `testing` package for comprehensive backend tests.
- **Naming Conventions**: Name test files to correspond with the modules being tested (e.g., `user_service_test.go` for the `UserService` module).

### 1.3 Frontend Testing

- **Framework**: Utilize Jest for unit tests in JavaScript to validate frontend logic.
- **File Organization**: Structure test files similarly to their corresponding components (e.g., `UserList.test.js` for `UserList.js`).

## Version Control

Version control is essential for managing changes to the ERP system codebase. Using a version control system, such as Git, allows the development team to collaborate effectively, track changes, and maintain a history of the code.

### Commit Message Standards

Adopting a clear and consistent commit message format enhances collaboration and code review processes. For instance, it is common in large organizations to use prefixes to categorize commit types. Here’s a standard format to follow:

- **[ADD]**: Use this prefix when adding new features or functionality.
- **[DEL]**: Use this prefix when removing functionality or files.
- **[FIX]**: Use this prefix for bug fixes.
- **[REF]**: Use this prefix for refactoring code without changing functionality.
- **[DOC]**: Use this prefix when updating documentation.

### Example Commit Messages
- `[ADD] Implement user authentication`
- `[DEL] Remove deprecated API endpoint`
- `[FIX] Resolve race condition in data processing`
- `[REF] Refactor invoice generation logic for clarity`
- `[DOC] Update README with installation instructions`

### Best Practices for Version Control

1. **Frequent Commits**: Make commits frequently with meaningful changes. Smaller, frequent commits are easier to understand and help track the evolution of the project.

2. **Branching Strategy**: Adopt a branching strategy such as Git Flow or Feature Branching. Use branches to develop features, fix bugs, or experiment without affecting the main codebase.

   - **Main Branch (main/master)**: Always maintain a stable version of the code.
   - **Feature Branches**: Create a new branch for each feature or bug fix, merging it back into the main branch only after thorough testing.

3. **Pull Requests (PR)**: Use pull requests to facilitate code reviews before merging changes into the main branch. This encourages collaboration and helps catch potential issues early.

4. **Tagging Releases**: Use tags to mark significant points in your repository's history, such as releases or major milestones. Tags provide a simple way to reference specific versions of your code.

5. **Conflict Resolution**: When conflicts arise, communicate with team members to resolve them collaboratively. Use tools like `git diff` to understand changes and `git merge` to resolve conflicts.

6. **Documentation of Changes**: Consider maintaining a `CHANGELOG.md` file to document changes between releases. This helps stakeholders understand what has changed in each version.

7. **Backup and Security**: Regularly push code to a remote repository (e.g., GitHub, GitLab, Bitbucket) to ensure your work is backed up and accessible. Use proper access controls to maintain the security of your codebase.

### Conclusion

Using version control effectively is crucial for the development of the ERP system. By following best practices and maintaining clear commit messages, the team can enhance collaboration, ensure code quality, and streamline the development process.


# Code Documentation Guidelines

Effective documentation is critical for ERP software as it often involves complex business logic and a multi-module structure. Use these guidelines to create clear and maintainable documentation.

## 1. Go Backend

### 1.1 Function and Method Documentation
- **Purpose**: Document all public functions, methods, and structs.
- **Format**: Use GoDoc format. Start comments with the function name to allow GoDoc to parse and generate documentation.
- Example:
    ```go
        // CreateInvoice creates a new invoice for a given client ID.
        // Params:
        // - clientID: unique identifier for the client
        // - amount: total invoice amount
        // Returns:
        // - Invoice struct with details of the created invoice
        // - Error, if creation fails
        func CreateInvoice(clientID int, amount float64) (Invoice, error) {
            // Function implementation
        }

### 1.2 Struct Documentation
- **Purpose**: Document fields within complex structs, especially for models or entities that represent ERP components (e.g., Inventory, Invoice).

- Example:
    ```go
    // Invoice represents the billing structure within the ERP system.
    type Invoice struct {
        ID          int       // Unique invoice identifier
        ClientID    int       // Associated client identifier
        Amount      float64   // Total billed amount
        CreatedDate time.Time // Date when invoice was created
    }

## 2. Frontend (HTML, CSS, JavaScript)

### 2.1 HTML Structure Documentation
- **Comment Blocks**: Add comments to outline major sections, forms, or components within the ERP’s user interface.

- Example:
    ```html
    <!-- Invoice Creation Form -->
    <section id="invoice-form">
        <!-- Client Selection -->
        <div class="client-selection">...</div>
    </section>

### 2.2 JavaScript Function Documentation
- **Function Purpose and Parameters**: Use JSDoc format for documenting JavaScript functions handling ERP UI logic.

- Example:
    ```javascript
    /**
    * fetchInvoiceData retrieves invoice data from the server.
    * @param {number} invoiceId - Unique identifier for the invoice
    * @returns {Promise<Object>} - Resolves to invoice data object
    */
    async function fetchInvoiceData(invoiceId) {
        // Implementation
    }

### 2.3 CSS/SCSS Comments
- **Component and Section Headers**: Use comments to group styles related to specific ERP components (e.g., `.client-info`, `.invoice-summary`).

- Example:
    ```css
    /* === Invoice Form Styles === */
    #invoice-form {
        margin: 20px;
    }

## Conclusion

Following the coding standards and documentation guidelines outlined in this document is essential for ensuring the quality, maintainability, and scalability of the ERP system. By adhering to these practices, the development team can effectively collaborate, reduce technical debt, and create a robust software solution that meets business needs.

### Key Takeaways:
- **Maintain Structure**: An organized project structure enhances collaboration and ease of navigation within the codebase.
- **Consistent Code Style**: Uniformity in code style aids in readability and reduces cognitive load for developers.
- **Thorough Documentation**: Well-documented code and functions provide clarity and facilitate onboarding for new developers.
- **Effective Testing**: Implementing comprehensive testing strategies ensures the reliability of both the backend and frontend, helping to catch issues early in the development process.
- **Security Awareness**: Prioritize frontend security to protect user data and maintain the integrity of the application.













