# XCTest - Complete Testing Guide

Comprehensive guide to writing unit tests, UI tests, and testing best practices for iOS development.

---

## Table of Contents
1. [Testing Fundamentals](#testing-fundamentals)
2. [Unit Testing](#unit-testing)
3. [Testing Async Code](#testing-async-code)
4. [Mocking & Dependency Injection](#mocking--dependency-injection)
5. [UI Testing](#ui-testing)
6. [Test-Driven Development (TDD)](#test-driven-development-tdd)
7. [Code Coverage](#code-coverage)
8. [Best Practices](#best-practices)
9. [Interview Questions](#interview-questions)

---

## Testing Fundamentals

### Why Test?

**Benefits:**
- Catch bugs early
- Refactor with confidence
- Document code behavior
- Improve code design
- Reduce debugging time

**Types of Tests:**
1. **Unit Tests** - Test individual functions/classes
2. **Integration Tests** - Test components working together
3. **UI Tests** - Test user interface and interactions
4. **Performance Tests** - Measure execution time

### AAA Pattern

Every test follows this structure:

```swift
func testExample() {
    // Arrange - Setup test data and dependencies
    let sut = Calculator()
    
    // Act - Execute the code being tested
    let result = sut.add(2, 3)
    
    // Assert - Verify the result
    XCTAssertEqual(result, 5)
}
```

**Key Terms:**
- **SUT** - System Under Test (what you're testing)
- **Arrange** - Set up preconditions
- **Act** - Perform the action
- **Assert** - Verify the outcome

---

## Unit Testing

### Creating a Test Target

1. File → New → Target
2. Choose "Unit Testing Bundle"
3. Name it: YourAppTests

**File Structure:**
```
YourApp/
├── YourApp/
│   ├── Models/
│   ├── Services/
│   └── ViewModels/
└── YourAppTests/
    ├── ModelTests/
    ├── ServiceTests/
    └── ViewModelTests/
```

### Basic Test Example

```swift
import XCTest
@testable import YourApp

class CalculatorTests: XCTestCase {
    
    var sut: Calculator!
    
    // Runs before each test
    override func setUp() {
        super.setUp()
        sut = Calculator()
    }
    
    // Runs after each test
    override func tearDown() {
        sut = nil
        super.tearDown()
    }
    
    // MARK: - Addition Tests
    
    func testAdd_PositiveNumbers_ReturnsCorrectSum() {
        // Arrange
        let a = 5
        let b = 3
        
        // Act
        let result = sut.add(a, b)
        
        // Assert
        XCTAssertEqual(result, 8)
    }
    
    func testAdd_NegativeNumbers_ReturnsCorrectSum() {
        // Arrange
        let a = -5
        let b = -3
        
        // Act
        let result = sut.add(a, b)
        
        // Assert
        XCTAssertEqual(result, -8)
    }
    
    func testAdd_ZeroValues_ReturnsZero() {
        // Act
        let result = sut.add(0, 0)
        
        // Assert
        XCTAssertEqual(result, 0)
    }
}
```

### Common Assertions

```swift
// Equality
XCTAssertEqual(actual, expected)
XCTAssertNotEqual(actual, unexpected)

// Boolean
XCTAssertTrue(condition)
XCTAssertFalse(condition)

// Nil checks
XCTAssertNil(value)
XCTAssertNotNil(value)

// Numeric comparisons
XCTAssertGreaterThan(value1, value2)
XCTAssertLessThan(value1, value2)
XCTAssertGreaterThanOrEqual(value1, value2)
XCTAssertLessThanOrEqual(value1, value2)

// Error throwing
XCTAssertThrowsError(try riskyFunction())
XCTAssertNoThrow(try safeFunction())

// Custom messages
XCTAssertEqual(actual, expected, "Values should be equal")
```

---

## Testing Async Code

### Testing Async/Await Functions

**Modern Approach (iOS 13+):**
```swift
func testFetchPosts_Success_ReturnsPosts() async throws {
    // Arrange
    let service = NetworkService()
    
    // Act
    let posts = try await service.fetchPosts()
    
    // Assert
    XCTAssertFalse(posts.isEmpty)
    XCTAssertEqual(posts.count, 100)
}
```

### Testing with Expectations

**For completion handlers:**
```swift
func testFetchData_Success_CallsCompletionWithData() {
    // Arrange
    let sut = DataFetcher()
    let expectation = expectation(description: "Fetch completes")
    
    // Act
    sut.fetchData { result in
        // Assert
        switch result {
        case .success(let data):
            XCTAssertFalse(data.isEmpty)
        case .failure:
            XCTFail("Expected success")
        }
        expectation.fulfill()
    }
    
    // Wait for async work
    waitForExpectations(timeout: 5)
}
```

### Testing Publishers (Combine)

```swift
import Combine

func testViewModel_LoadPosts_UpdatesPostsProperty() {
    // Arrange
    let sut = PostsViewModel()
    let expectation = expectation(description: "Posts loaded")
    var cancellables = Set<AnyCancellable>()
    
    // Act & Assert
    sut.$posts
        .dropFirst() // Skip initial value
        .sink { posts in
            XCTAssertFalse(posts.isEmpty)
            expectation.fulfill()
        }
        .store(in: &cancellables)
    
    Task {
        await sut.loadPosts()
    }
    
    waitForExpectations(timeout: 5)
}
```

---

## Mocking & Dependency Injection

### Why Mock?

- Test in isolation
- Avoid real network calls
- Control test conditions
- Test error scenarios

### Creating a Mock

**Original Protocol:**
```swift
protocol NetworkServiceProtocol {
    func fetchPosts() async throws -> [Post]
    func fetchPost(id: Int) async throws -> Post
}

class NetworkService: NetworkServiceProtocol {
    func fetchPosts() async throws -> [Post] {
        // Real network call
        let url = URL(string: "https://api.example.com/posts")!
        let (data, _) = try await URLSession.shared.data(from: url)
        return try JSONDecoder().decode([Post].self, from: data)
    }
    
    func fetchPost(id: Int) async throws -> Post {
        // Real network call
        let url = URL(string: "https://api.example.com/posts/\(id)")!
        let (data, _) = try await URLSession.shared.data(from: url)
        return try JSONDecoder().decode(Post.self, from: data)
    }
}
```

**Mock Implementation:**
```swift
class MockNetworkService: NetworkServiceProtocol {
    var shouldFail = false
    var mockPosts: [Post] = []
    var mockPost: Post?
    var errorToThrow: Error?
    
    // Track method calls
    var fetchPostsCallCount = 0
    var fetchPostCallCount = 0
    var lastFetchedPostId: Int?
    
    func fetchPosts() async throws -> [Post] {
        fetchPostsCallCount += 1
        
        if let error = errorToThrow {
            throw error
        }
        
        if shouldFail {
            throw NetworkError.serverError
        }
        
        return mockPosts
    }
    
    func fetchPost(id: Int) async throws -> Post {
        fetchPostCallCount += 1
        lastFetchedPostId = id
        
        if let error = errorToThrow {
            throw error
        }
        
        guard let post = mockPost else {
            throw NetworkError.notFound
        }
        
        return post
    }
}
```

### Using Mocks in Tests

```swift
@MainActor
class PostsViewModelTests: XCTestCase {
    
    var sut: PostsViewModel!
    var mockService: MockNetworkService!
    
    override func setUp() {
        super.setUp()
        mockService = MockNetworkService()
        sut = PostsViewModel(networkService: mockService)
    }
    
    override func tearDown() {
        sut = nil
        mockService = nil
        super.tearDown()
    }
    
    func testLoadPosts_Success_UpdatesPostsArray() async {
        // Arrange
        let expectedPosts = [
            Post(id: 1, userId: 1, title: "Test", body: "Body")
        ]
        mockService.mockPosts = expectedPosts
        
        // Act
        await sut.loadPosts()
        
        // Assert
        XCTAssertEqual(sut.posts.count, 1)
        XCTAssertEqual(sut.posts[0].title, "Test")
        XCTAssertFalse(sut.isLoading)
        XCTAssertNil(sut.errorMessage)
    }
    
    func testLoadPosts_NetworkError_SetsErrorMessage() async {
        // Arrange
        mockService.shouldFail = true
        
        // Act
        await sut.loadPosts()
        
        // Assert
        XCTAssertTrue(sut.posts.isEmpty)
        XCTAssertNotNil(sut.errorMessage)
        XCTAssertFalse(sut.isLoading)
    }
    
    func testLoadPosts_CallsNetworkService() async {
        // Arrange
        mockService.mockPosts = []
        
        // Act
        await sut.loadPosts()
        
        // Assert
        XCTAssertEqual(mockService.fetchPostsCallCount, 1)
    }
}
```

### Dependency Injection Pattern

**Constructor Injection (Preferred):**
```swift
class PostsViewModel {
    private let networkService: NetworkServiceProtocol
    
    init(networkService: NetworkServiceProtocol = NetworkService()) {
        self.networkService = networkService
    }
}

// In tests
let mock = MockNetworkService()
let viewModel = PostsViewModel(networkService: mock)

// In production
let viewModel = PostsViewModel() // Uses default
```

---

## UI Testing

### Setting Up UI Tests

1. File → New → Target
2. Choose "UI Testing Bundle"
3. Name it: YourAppUITests

### Basic UI Test

```swift
import XCTest

class LoginUITests: XCTestCase {
    
    var app: XCUIApplication!
    
    override func setUp() {
        super.setUp()
        continueAfterFailure = false
        app = XCUIApplication()
        app.launch()
    }
    
    func testLogin_ValidCredentials_NavigatesToHome() {
        // Arrange
        let usernameField = app.textFields["usernameTextField"]
        let passwordField = app.secureTextFields["passwordTextField"]
        let loginButton = app.buttons["loginButton"]
        
        // Act
        usernameField.tap()
        usernameField.typeText("testuser")
        
        passwordField.tap()
        passwordField.typeText("password123")
        
        loginButton.tap()
        
        // Assert
        let homeTitle = app.navigationBars["Home"]
        XCTAssertTrue(homeTitle.waitForExistence(timeout: 5))
    }
    
    func testLogin_EmptyFields_ShowsError() {
        // Arrange
        let loginButton = app.buttons["loginButton"]
        
        // Act
        loginButton.tap()
        
        // Assert
        let errorAlert = app.alerts["Error"]
        XCTAssertTrue(errorAlert.exists)
        XCTAssertTrue(errorAlert.staticTexts["Please enter username and password"].exists)
    }
}
```

### UI Element Queries

```swift
// Buttons
app.buttons["Login"]
app.buttons.element(boundBy: 0)

// Text Fields
app.textFields["Email"]
app.secureTextFields["Password"]

// Labels
app.staticTexts["Welcome"]

// Images
app.images["profileImage"]

// Navigation
app.navigationBars["Settings"]

// Tables
app.tables.cells.element(boundBy: 0)
app.tables.cells.containing(.staticText, identifier: "Title").element

// Switches
app.switches["notificationsToggle"]

// Alerts
app.alerts["Error Message"]
```

### Interactions

```swift
// Tap
element.tap()
element.doubleTap()
element.twoFingerTap()
element.press(forDuration: 2.0)

// Type
textField.tap()
textField.typeText("Hello World")

// Swipe
element.swipeUp()
element.swipeDown()
element.swipeLeft()
element.swipeRight()

// Scroll
app.tables.element.swipeUp() // Scroll down
app.scrollViews.element.swipeDown() // Scroll up
```

### Waiting for Elements

```swift
// Wait for existence
let element = app.buttons["Login"]
XCTAssertTrue(element.waitForExistence(timeout: 5))

// Custom wait
let predicate = NSPredicate(format: "exists == true")
expectation(for: predicate, evaluatedWith: element, handler: nil)
waitForExpectations(timeout: 5)
```

---

## Test-Driven Development (TDD)

### TDD Cycle: Red-Green-Refactor

**1. Red - Write a failing test**
```swift
func testCalculator_MultiplyTwoNumbers_ReturnsProduct() {
    // Arrange
    let sut = Calculator()
    
    // Act
    let result = sut.multiply(3, 4) // This method doesn't exist yet
    
    // Assert
    XCTAssertEqual(result, 12)
}
// TEST FAILS ❌
```

**2. Green - Write minimal code to pass**
```swift
class Calculator {
    func multiply(_ a: Int, _ b: Int) -> Int {
        return a * b
    }
}
// TEST PASSES ✅
```

**3. Refactor - Improve the code**
```swift
class Calculator {
    func multiply(_ numbers: Int...) -> Int {
        return numbers.reduce(1, *)
    }
}
// TEST STILL PASSES ✅
```

### TDD Example: User Validator

**Step 1: Write Test**
```swift
class UserValidatorTests: XCTestCase {
    var sut: UserValidator!
    
    override func setUp() {
        super.setUp()
        sut = UserValidator()
    }
    
    func testValidateEmail_ValidEmail_ReturnsTrue() {
        XCTAssertTrue(sut.isValidEmail("user@example.com"))
    }
    
    func testValidateEmail_InvalidEmail_ReturnsFalse() {
        XCTAssertFalse(sut.isValidEmail("invalid-email"))
    }
    
    func testValidateEmail_EmptyString_ReturnsFalse() {
        XCTAssertFalse(sut.isValidEmail(""))
    }
}
```

**Step 2: Implement**
```swift
class UserValidator {
    func isValidEmail(_ email: String) -> Bool {
        let emailRegex = "[A-Z0-9a-z._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,64}"
        let emailPredicate = NSPredicate(format: "SELF MATCHES %@", emailRegex)
        return emailPredicate.evaluate(with: email)
    }
}
```

**Step 3: More Tests, More Implementation**
```swift
// Test
func testValidatePassword_ValidPassword_ReturnsTrue() {
    XCTAssertTrue(sut.isValidPassword("SecurePass123!"))
}

func testValidatePassword_TooShort_ReturnsFalse() {
    XCTAssertFalse(sut.isValidPassword("short"))
}

// Implementation
func isValidPassword(_ password: String) -> Bool {
    return password.count >= 8 &&
           password.contains(where: { $0.isUppercase }) &&
           password.contains(where: { $0.isNumber })
}
```

---

## Code Coverage

### Viewing Coverage

1. Edit Scheme → Test
2. Check "Gather coverage for..."
3. Run tests (Cmd+U)
4. View coverage: Show Report Navigator → Coverage tab

### Understanding Coverage Metrics

**Line Coverage:**
- % of code lines executed during tests
- Target: 70-80% for most projects

**Function Coverage:**
- % of functions called during tests
- Should be near 100% for critical paths

**Branch Coverage:**
- % of decision branches tested
- Example: Both `if` and `else` branches

### Example: Improving Coverage

**Initial Code:**
```swift
func processPayment(amount: Double, method: PaymentMethod) -> Result<String, PaymentError> {
    guard amount > 0 else {
        return .failure(.invalidAmount)
    }
    
    switch method {
    case .creditCard:
        return .success("Processed via credit card")
    case .paypal:
        return .success("Processed via PayPal")
    case .applePay:
        return .success("Processed via Apple Pay")
    }
}
```

**Tests to Achieve Full Coverage:**
```swift
func testProcessPayment_ZeroAmount_ReturnsError() {
    let result = sut.processPayment(amount: 0, method: .creditCard)
    XCTAssertEqual(result, .failure(.invalidAmount))
}

func testProcessPayment_NegativeAmount_ReturnsError() {
    let result = sut.processPayment(amount: -10, method: .creditCard)
    XCTAssertEqual(result, .failure(.invalidAmount))
}

func testProcessPayment_CreditCard_ReturnsSuccess() {
    let result = sut.processPayment(amount: 100, method: .creditCard)
    XCTAssertTrue(result.isSuccess)
}

func testProcessPayment_PayPal_ReturnsSuccess() {
    let result = sut.processPayment(amount: 100, method: .paypal)
    XCTAssertTrue(result.isSuccess)
}

func testProcessPayment_ApplePay_ReturnsSuccess() {
    let result = sut.processPayment(amount: 100, method: .applePay)
    XCTAssertTrue(result.isSuccess)
}
```

**Coverage: 100% ✅**

---

## Best Practices

### 1. Test Naming

**Good:**
```swift
func testFetchPosts_ServerReturns500_ThrowsServerError()
func testValidateEmail_EmptyString_ReturnsFalse()
func testAddToCart_DuplicateItem_IncreasesQuantity()
```

**Bad:**
```swift
func test1()
func testFetch()
func testEmail()
```

**Pattern:** `test[Method]_[Condition]_[ExpectedResult]`

### 2. One Assertion Per Test (Usually)

**Good:**
```swift
func testAdd_TwoPositives_ReturnsSum() {
    XCTAssertEqual(calculator.add(2, 3), 5)
}

func testAdd_TwoNegatives_ReturnsSum() {
    XCTAssertEqual(calculator.add(-2, -3), -5)
}
```

**Bad:**
```swift
func testAdd() {
    XCTAssertEqual(calculator.add(2, 3), 5)
    XCTAssertEqual(calculator.add(-2, -3), -5)
    XCTAssertEqual(calculator.add(0, 0), 0)
    XCTAssertEqual(calculator.add(100, 200), 300)
}
```

### 3. Test Edge Cases

```swift
func testDivide_DivideByZero_ThrowsError() {
    XCTAssertThrowsError(try calculator.divide(10, by: 0))
}

func testArrayAccess_NegativeIndex_ThrowsError() {
    XCTAssertThrowsError(try array.element(at: -1))
}

func testStringParsing_EmptyString_ReturnsNil() {
    XCTAssertNil(parser.parse(""))
}
```

### 4. Keep Tests Independent

**Good:**
```swift
func testA() {
    let sut = Calculator()
    // Test A
}

func testB() {
    let sut = Calculator()
    // Test B
}
```

**Bad:**
```swift
var sharedCalculator: Calculator! // Shared state

func testA() {
    sharedCalculator.add(5, 3)
    // Test A affects test B!
}

func testB() {
    // Depends on test A's state
}
```

### 5. Use setUp/tearDown Wisely

```swift
class ViewModelTests: XCTestCase {
    var sut: ViewModel!
    var mockService: MockService!
    
    override func setUp() {
        super.setUp()
        // Setup common dependencies
        mockService = MockService()
        sut = ViewModel(service: mockService)
    }
    
    override func tearDown() {
        // Clean up
        sut = nil
        mockService = nil
        super.tearDown()
    }
    
    func testFeature() {
        // Test uses clean instance every time
    }
}
```

### 6. Fast Tests

**Good:**
- Mock network calls
- Use in-memory databases
- Avoid Thread.sleep()

**Bad:**
- Real API calls (slow, flaky)
- Real database writes
- Waiting for arbitrary time

### 7. Descriptive Failure Messages

```swift
XCTAssertEqual(actual, expected, "User count should be 5 after adding user")
XCTAssertTrue(array.contains(item), "Array should contain \(item)")
XCTAssertNil(error, "No error expected when input is valid")
```

---

## Interview Questions

### Q1: What's the difference between Unit and UI tests?

**Answer:**
- **Unit Tests:** Test individual methods/classes in isolation, fast, no UI
- **UI Tests:** Test user interface and interactions, slower, end-to-end
- **When to use:** Unit tests for logic, UI tests for critical user flows

### Q2: How do you test async/await code?

**Answer:**
```swift
func testAsync() async throws {
    let result = try await service.fetchData()
    XCTAssertNotNil(result)
}
```

Or use expectations for completion handlers:
```swift
func testCompletion() {
    let exp = expectation(description: "Completes")
    service.fetch { result in
        XCTAssertNotNil(result)
        exp.fulfill()
    }
    waitForExpectations(timeout: 5)
}
```

### Q3: What is dependency injection and why use it?

**Answer:**
Passing dependencies from outside rather than creating them inside.

**Why:**
- Easier testing (inject mocks)
- Loose coupling
- Better testability

**Example:**
```swift
// Good - Dependency injection
class ViewModel {
    init(service: ServiceProtocol) { }
}

// Bad - Hard dependency
class ViewModel {
    let service = NetworkService() // Can't mock!
}
```

### Q4: How do you achieve high code coverage?

**Answer:**
1. Test all public methods
2. Test edge cases (empty, nil, zero, negative)
3. Test error paths
4. Test different branches (if/else, switch)
5. Use code coverage tools to find gaps

**Not 100% coverage though** - focus on important code.

### Q5: What is TDD?

**Answer:**
Test-Driven Development:
1. Write test (fails)
2. Write minimal code (passes)
3. Refactor

**Benefits:**
- Better design
- Catches bugs early
- Documentation

### Q6: How do you test ViewModels in SwiftUI?

**Answer:**
```swift
@MainActor
class Tests: XCTestCase {
    func testViewModel() async {
        let vm = ViewModel()
        await vm.loadData()
        XCTAssertFalse(vm.items.isEmpty)
    }
}
```

Use `@MainActor` because ViewModels update UI.

### Q7: What's a mock vs stub vs fake?

**Answer:**
- **Mock:** Tracks calls, verifies interactions
- **Stub:** Returns predefined responses
- **Fake:** Working implementation (in-memory DB)

```swift
// Mock - tracks calls
class MockService {
    var fetchCallCount = 0
    func fetch() { fetchCallCount += 1 }
}

// Stub - returns data
class StubService {
    func fetch() -> [Item] { return mockData }
}

// Fake - real implementation
class FakeDatabase {
    private var items: [Item] = []
    func save(_ item: Item) { items.append(item) }
}
```

### Q8: How do you test private methods?

**Answer:**
**Don't test private methods directly!** Test them through public APIs.

If a private method is complex enough to need testing, it should probably be:
1. Made internal and tested with `@testable import`
2. Extracted to a separate class
3. Tested indirectly through public methods

---

## Quick Reference

### Common Assertions

| Assertion | Purpose |
|-----------|---------|
| `XCTAssertEqual(a, b)` | Values equal |
| `XCTAssertTrue(condition)` | Condition true |
| `XCTAssertNil(value)` | Value is nil |
| `XCTAssertThrowsError(code)` | Code throws |
| `XCTFail("message")` | Force failure |

### Async Testing

```swift
// Modern async/await
func testAsync() async throws {
    let result = try await asyncFunction()
    XCTAssertNotNil(result)
}

// Expectations
let exp = expectation(description: "...")
// do work
exp.fulfill()
waitForExpectations(timeout: 5)
```

### Running Tests

- **All tests:** Cmd+U
- **Single test:** Click diamond icon
- **Coverage:** Edit Scheme → Test → Coverage

---

## Practice Exercises

### Exercise 1: Test a Shopping Cart

```swift
class ShoppingCart {
    private var items: [Item] = []
    
    func add(_ item: Item) {
        items.append(item)
    }
    
    func remove(_ item: Item) {
        items.removeAll { $0.id == item.id }
    }
    
    var total: Double {
        items.reduce(0) { $0 + $1.price }
    }
    
    var itemCount: Int {
        items.count
    }
}
```

**Write tests for:**
1. Adding items
2. Removing items
3. Calculating total
4. Edge cases (empty cart, duplicate items)

### Exercise 2: Test User Authentication

```swift
class AuthService {
    func login(email: String, password: String) async throws -> User {
        // Implementation
    }
    
    func logout() async {
        // Implementation
    }
    
    var isLoggedIn: Bool {
        // Implementation
    }
}
```

**Write tests for:**
1. Successful login
2. Failed login (wrong password)
3. Invalid email format
4. Logout functionality
5. isLoggedIn state

---

## Resources

- [Apple's Testing Documentation](https://developer.apple.com/documentation/xctest)
- [Testing with Xcode](https://developer.apple.com/library/archive/documentation/DeveloperTools/Conceptual/testing_with_xcode/)
- [Quality Coding](https://qualitycoding.org/)
