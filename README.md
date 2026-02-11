# Assignment-Day-27

## 📌 Unit Testing & Exception Handling

### 🧪 Testing Tools
- JUnit 5
- Mockito
- Spring Boot Test
- JaCoCo Coverage

### 🧠 Test Coverage Scope
Test difokuskan pada business logic (service layer).  
Package berikut dikecualikan dari coverage (mengandung logic eksternal atau framework):
- controller
- security
- exception
- dto
- entity
- main application class

### 📊 Coverage Result
- **Service Coverage:** 92%
- **Branch Coverage:** 100%
- **Overall Coverage:** 92%

### 📌 Tested Scenarios

#### AuthService
- Register success
- Login success
- Login fail (wrong password)

#### ProductService
- Create product
- Get all products
- Sell product (stock enough)
- Sell product (stock not enough)
- Delete product

### 📍 How to Run Tests
