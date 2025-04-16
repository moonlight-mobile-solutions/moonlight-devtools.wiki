How to contribute to our repositories:

Here’s a structured guide to contributing to our Flutter projects, focusing on unit testing, accessibility, commit conventions, code review, and SOLID principles:

---

### **1. Unit and Widget Testing**  
- **Test Coverage**:  
  - Write unit tests (`test` package) and widget tests (`flutter_test`) for new/modified features.  
  - Mock dependencies using `mocktail`.  
  - Aim for high coverage (70-80%+) and verify with `flutter test --coverage`.  

- **Best Practices**:  
  - Test success, failure, and edge cases.  
  - Use descriptive test names (e.g., `"should return null when email is invalid"`).  

---

### **2. Accessibility (a11y)**  
- **Semantics in Flutter**:  
  - Add `Semantics` to interactive widgets (buttons, text fields).  
  - Provide `label` and `hint` for screen readers.  

- **Tools**:  
  - Validate with **Accessibility Scanner** (Android) or **Xcode Accessibility Inspector** (iOS).  
  - Test screen readers (TalkBack/VoiceOver).  

- **Example**:  
  ```dart
  ElevatedButton(
    onPressed: () {},
    child: const Text('Save'),
    semanticLabel: 'Button to save the form',
  )
  ```

---

### **3. Commit Conventions**  
- Follow **Conventional Commits**:  
  - `feat: add dark mode toggle` (new feature)  
  - `fix: resolve null user crash` (bug fix)  
  - `docs: update README.md` (documentation)  
  - `test: add login bloc tests` (tests)  
  - `refactor: improve auth service` (refactoring)  
  - `chore: update dependencies` (maintenance)  

- **Tip**: Use tools like `commitlint` or IDE plugins to enforce conventions.  

---

### **4. Code Review Practices**  
- **Before Submitting a PR**:  
  - Run all tests (`flutter test`).  
  - Ensure SOLID compliance (see below).  
  - Document complex changes in the PR description.  

- **During Review**:  
  - Provide constructive feedback (e.g., *"Consider extracting this logic to a separate class to follow SRP"*).  
  - Check for:  
    - Test quality.  
    - Accessibility impact.  
    - Consistency with the project’s design system.  

---

### **5. SOLID Principles**  
- **Single Responsibility (SRP)**:  
  - Each class should have one purpose (e.g., `UserRepository` handles only user data).  

- **Open/Closed**:  
  - Extend behavior via composition/inheritance, not by modifying existing classes.  

- **Liskov Substitution**:  
  - Subtypes should be replaceable for their base types (e.g., `Animal animal = Dog()` should work).  

- **Interface Segregation**:  
  - Avoid "fat" interfaces (e.g., split `AuthService` into `LoginService` and `LogoutService`).  

- **Dependency Inversion**:  
  - Depend on abstractions (interfaces), not concretions:  
    ```dart
    class AuthService {
      final AuthRepository repository; // Injected via constructor
      AuthService(this.repository);
    }
    ```

---

### **Example Workflow**:  
1. Create a descriptive branch: `feat/add-login-validation`.  
2. Implement features with tests and a11y in mind.  
3. Use semantic commits:  
   ```bash
   git commit -m "feat: add email validation on login"  
   git commit -m "test: add login validation unit tests"  
   ```  
4. Open a PR and request review, highlighting specific concerns (e.g., *"Need feedback on button semantics"*).  

These practices will ensure maintainable, accessible, and collaborative code! 🚀  

--- 
