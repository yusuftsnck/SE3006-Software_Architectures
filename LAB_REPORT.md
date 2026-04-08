

# 📝 SE 3006: Software Architecture - Lab 01 Report

### 1. Objective of the Study
The application of **Strict Layering** principles at the code level using pure Java, without utilizing automated frameworks like Spring Boot. The primary goal is to practice the principle of **Separation of Concerns**.

### 2. Layers and Their Functions
Three main layers were designed to ensure a unidirectional, top-to-bottom data flow:
* **Presentation (`OrderController`):** Receives user requests, initiates operations, and forwards errors returned from the Business layer to the user using `try-catch` blocks.
* **Business (`OrderService`):** The brain of the application. It performs stock checks; if stock is insufficient, it halts the process by throwing an `IllegalArgumentException` without reaching the database.
* **Persistence (`ProductRepository`):** Simulates a database by storing data in memory using a `HashMap`. It is completely unaware of any upper layers.

### 3. Dependency Management 
Since no framework was used, class dependencies were resolved manually in the `Main` class using **Constructor Injection**. Objects were created and wired from the bottom layer to the top layer in the following order:
> `ProductRepository` ➔ `OrderService` ➔ `OrderController`

### 4. Conclusion and Testing
Test scenarios were executed successfully. For valid orders, the product stock was correctly deducted; for orders exceeding the stock quantity, the system successfully performed exception handling by providing the expected `ERROR: Insufficient quantity` message without crashing.