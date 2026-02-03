# Refactoring & Legacy Code - Best Practices

Complete guide to refactoring techniques, dealing with legacy code, and writing maintainable Swift/iOS code.

---

## Table of Contents
1. [Refactoring Fundamentals](#refactoring-fundamentals)
2. [Code Smells](#code-smells)
3. [Refactoring Techniques](#refactoring-techniques)
4. [SOLID Principles](#solid-principles)
5. [Design Patterns](#design-patterns)
6. [Legacy Code Strategies](#legacy-code-strategies)
7. [Testing Legacy Code](#testing-legacy-code)
8. [Clean Code Practices](#clean-code-practices)
9. [Interview Questions](#interview-questions)

---

## Refactoring Fundamentals

### What is Refactoring?

**Refactoring:** Improving code structure WITHOUT changing behavior

**Why Refactor?**
- Improve readability
- Reduce complexity
- Easier to maintain
- Facilitate future changes
- Remove duplication

### When to Refactor?

1. **Before adding features** - Clean up first
2. **During code review** - Improve as you read
3. **When you see duplication** - DRY principle
4. **When changing code** - Leave it better than you found it

### Golden Rule

> Always have tests before refactoring! If no tests exist, write them first.

---

## Code Smells

### 1. Long Method

**Bad:**
```swift
func processUserData() {
    // 200 lines of code...
    // Validation logic
    // Business logic
    // Database operations
    // UI updates
    // Error handling
    // Logging
    // etc...
}
```

**Good:**
```swift
func processUserData() {
    guard validateUserData() else { return }
    
    let processedData = applyBusinessLogic()
    saveToDatabase(processedData)
    updateUI(with: processedData)
    logSuccess()
}

private func validateUserData() -> Bool { /* ... */ }
private func applyBusinessLogic() -> Data { /* ... */ }
private func saveToDatabase(_ data: Data) { /* ... */ }
private func updateUI(with data: Data) { /* ... */ }
private func logSuccess() { /* ... */ }
```

### 2. Large Class

**Bad:**
```swift
class UserViewController: UIViewController {
    // Network calls
    // Database operations
    // Business logic
    // UI updates
    // Validation
    // Error handling
    // 2000+ lines of code
}
```

**Good:**
```swift
class UserViewController: UIViewController {
    private let viewModel: UserViewModel
    private let networkService: NetworkService
    
    // Only UI and view logic here (~200 lines)
}

class UserViewModel {
    private let networkService: NetworkService
    
    // Business logic and state management
}

class NetworkService {
    // Network operations only
}
```

### 3. Duplicate Code

**Bad:**
```swift
func fetchUsers() {
    guard let url = URL(string: "https://api.com/users") else { return }
    URLSession.shared.dataTask(with: url) { data, response, error in
        // Parse JSON
        // Handle errors
        // Update UI
    }.resume()
}

func fetchPosts() {
    guard let url = URL(string: "https://api.com/posts") else { return }
    URLSession.shared.dataTask(with: url) { data, response, error in
        // Parse JSON (duplicate!)
        // Handle errors (duplicate!)
        // Update UI (duplicate!)
    }.resume()
}
```

**Good:**
```swift
class NetworkService {
    func fetch<T: Decodable>(endpoint: String) async throws -> T {
        guard let url = URL(string: baseURL + endpoint) else {
            throw NetworkError.invalidURL
        }
        
        let (data, _) = try await URLSession.shared.data(from: url)
        return try JSONDecoder().decode(T.self, from: data)
    }
}

// Usage
let users: [User] = try await networkService.fetch(endpoint: "/users")
let posts: [Post] = try await networkService.fetch(endpoint: "/posts")
```

### 4. Magic Numbers/Strings

**Bad:**
```swift
func isValidPassword(_ password: String) -> Bool {
    return password.count >= 8 && password.count <= 20
}

func createButton() {
    let button = UIButton(frame: CGRect(x: 0, y: 0, width: 200, height: 50))
    button.backgroundColor = UIColor(red: 0.2, green: 0.5, blue: 0.8, alpha: 1.0)
}
```

**Good:**
```swift
struct PasswordRequirements {
    static let minLength = 8
    static let maxLength = 20
}

struct ButtonConstants {
    static let defaultWidth: CGFloat = 200
    static let defaultHeight: CGFloat = 50
    static let primaryColor = UIColor(red: 0.2, green: 0.5, blue: 0.8, alpha: 1.0)
}

func isValidPassword(_ password: String) -> Bool {
    return password.count >= PasswordRequirements.minLength && 
           password.count <= PasswordRequirements.maxLength
}

func createButton() {
    let button = UIButton(frame: CGRect(
        x: 0, 
        y: 0, 
        width: ButtonConstants.defaultWidth, 
        height: ButtonConstants.defaultHeight
    ))
    button.backgroundColor = ButtonConstants.primaryColor
}
```

### 5. Long Parameter List

**Bad:**
```swift
func createUser(
    firstName: String,
    lastName: String,
    email: String,
    phone: String,
    address: String,
    city: String,
    state: String,
    zip: String,
    country: String
) {
    // ...
}
```

**Good:**
```swift
struct UserInfo {
    let firstName: String
    let lastName: String
    let email: String
    let phone: String
    let address: Address
}

struct Address {
    let street: String
    let city: String
    let state: String
    let zip: String
    let country: String
}

func createUser(_ info: UserInfo) {
    // ...
}
```

### 6. Nested Conditionals

**Bad:**
```swift
func processOrder(_ order: Order) {
    if order.isValid {
        if order.hasStock {
            if order.customer.hasCredit {
                if order.canShipToLocation {
                    // Process order
                } else {
                    // Handle shipping error
                }
            } else {
                // Handle credit error
            }
        } else {
            // Handle stock error
        }
    } else {
        // Handle validation error
    }
}
```

**Good:**
```swift
func processOrder(_ order: Order) throws {
    guard order.isValid else {
        throw OrderError.invalid
    }
    
    guard order.hasStock else {
        throw OrderError.outOfStock
    }
    
    guard order.customer.hasCredit else {
        throw OrderError.insufficientCredit
    }
    
    guard order.canShipToLocation else {
        throw OrderError.unshippableLocation
    }
    
    // Process order
}
```

---

## Refactoring Techniques

### 1. Extract Method

**Before:**
```swift
func displayUserInfo() {
    let fullName = user.firstName + " " + user.lastName
    let formattedPhone = "(" + user.phone.prefix(3) + ") " + 
                         user.phone.dropFirst(3).prefix(3) + "-" + 
                         user.phone.dropFirst(6)
    
    nameLabel.text = fullName
    phoneLabel.text = formattedPhone
}
```

**After:**
```swift
func displayUserInfo() {
    nameLabel.text = formatFullName(user)
    phoneLabel.text = formatPhoneNumber(user.phone)
}

private func formatFullName(_ user: User) -> String {
    return "\(user.firstName) \(user.lastName)"
}

private func formatPhoneNumber(_ phone: String) -> String {
    let area = phone.prefix(3)
    let middle = phone.dropFirst(3).prefix(3)
    let last = phone.dropFirst(6)
    return "(\(area)) \(middle)-\(last)"
}
```

### 2. Extract Class

**Before:**
```swift
class Order {
    var items: [Item] = []
    var discount: Double = 0
    
    // Order logic
    func addItem(_ item: Item) { /* ... */ }
    func removeItem(_ item: Item) { /* ... */ }
    
    // Price calculation logic
    func calculateSubtotal() -> Double { /* ... */ }
    func calculateTax() -> Double { /* ... */ }
    func calculateTotal() -> Double { /* ... */ }
    func applyDiscount(_ amount: Double) { /* ... */ }
}
```

**After:**
```swift
class Order {
    var items: [Item] = []
    let priceCalculator: PriceCalculator
    
    func addItem(_ item: Item) { /* ... */ }
    func removeItem(_ item: Item) { /* ... */ }
    
    func total() -> Double {
        return priceCalculator.calculateTotal(for: items)
    }
}

class PriceCalculator {
    private var discount: Double = 0
    
    func calculateSubtotal(for items: [Item]) -> Double { /* ... */ }
    func calculateTax(for amount: Double) -> Double { /* ... */ }
    func calculateTotal(for items: [Item]) -> Double { /* ... */ }
    func applyDiscount(_ amount: Double) { /* ... */ }
}
```

### 3. Replace Conditional with Polymorphism

**Before:**
```swift
enum PaymentMethod {
    case creditCard, paypal, applePay
}

func processPayment(amount: Double, method: PaymentMethod) {
    switch method {
    case .creditCard:
        // Credit card processing logic
        print("Processing credit card payment")
    case .paypal:
        // PayPal processing logic
        print("Processing PayPal payment")
    case .applePay:
        // Apple Pay processing logic
        print("Processing Apple Pay payment")
    }
}
```

**After:**
```swift
protocol PaymentProcessor {
    func process(amount: Double)
}

class CreditCardProcessor: PaymentProcessor {
    func process(amount: Double) {
        print("Processing credit card payment: $\(amount)")
    }
}

class PayPalProcessor: PaymentProcessor {
    func process(amount: Double) {
        print("Processing PayPal payment: $\(amount)")
    }
}

class ApplePayProcessor: PaymentProcessor {
    func process(amount: Double) {
        print("Processing Apple Pay payment: $\(amount)")
    }
}

// Usage
let processor: PaymentProcessor = CreditCardProcessor()
processor.process(amount: 100.0)
```

### 4. Introduce Parameter Object

**Before:**
```swift
func createInvoice(
    customerName: String,
    customerEmail: String,
    items: [Item],
    subtotal: Double,
    tax: Double,
    total: Double,
    date: Date
) {
    // ...
}
```

**After:**
```swift
struct InvoiceData {
    let customer: Customer
    let items: [Item]
    let pricing: PricingInfo
    let date: Date
}

struct Customer {
    let name: String
    let email: String
}

struct PricingInfo {
    let subtotal: Double
    let tax: Double
    let total: Double
}

func createInvoice(data: InvoiceData) {
    // ...
}
```

### 5. Replace Magic Number with Constant

**Before:**
```swift
func calculateDiscount(price: Double) -> Double {
    if price > 100 {
        return price * 0.1
    } else if price > 50 {
        return price * 0.05
    }
    return 0
}
```

**After:**
```swift
struct DiscountPolicy {
    static let premiumThreshold: Double = 100
    static let standardThreshold: Double = 50
    static let premiumRate: Double = 0.1
    static let standardRate: Double = 0.05
}

func calculateDiscount(price: Double) -> Double {
    if price > DiscountPolicy.premiumThreshold {
        return price * DiscountPolicy.premiumRate
    } else if price > DiscountPolicy.standardThreshold {
        return price * DiscountPolicy.standardRate
    }
    return 0
}
```

---

## SOLID Principles

### S - Single Responsibility Principle

Each class should have one reason to change.

**Bad:**
```swift
class User {
    var name: String
    var email: String
    
    // Multiple responsibilities!
    func save() { /* Database logic */ }
    func sendEmail() { /* Email logic */ }
    func validateData() -> Bool { /* Validation logic */ }
}
```

**Good:**
```swift
struct User {
    let name: String
    let email: String
}

class UserRepository {
    func save(_ user: User) { /* Database logic */ }
}

class EmailService {
    func sendEmail(to user: User) { /* Email logic */ }
}

class UserValidator {
    func validate(_ user: User) -> Bool { /* Validation logic */ }
}
```

### O - Open/Closed Principle

Open for extension, closed for modification.

**Bad:**
```swift
class ReportGenerator {
    func generate(type: String) -> String {
        if type == "PDF" {
            return "PDF Report"
        } else if type == "Excel" {
            return "Excel Report"
        }
        return ""
    }
}
```

**Good:**
```swift
protocol ReportGenerator {
    func generate() -> String
}

class PDFReportGenerator: ReportGenerator {
    func generate() -> String {
        return "PDF Report"
    }
}

class ExcelReportGenerator: ReportGenerator {
    func generate() -> String {
        return "Excel Report"
    }
}

// Easy to add new types without modifying existing code
class HTMLReportGenerator: ReportGenerator {
    func generate() -> String {
        return "HTML Report"
    }
}
```

### L - Liskov Substitution Principle

Subclasses should be substitutable for their base classes.

**Bad:**
```swift
class Bird {
    func fly() {
        print("Flying")
    }
}

class Penguin: Bird {
    override func fly() {
        fatalError("Penguins can't fly!")
    }
}
```

**Good:**
```swift
protocol Bird {
    func move()
}

class FlyingBird: Bird {
    func move() {
        fly()
    }
    
    private func fly() {
        print("Flying")
    }
}

class Penguin: Bird {
    func move() {
        swim()
    }
    
    private func swim() {
        print("Swimming")
    }
}
```

### I - Interface Segregation Principle

Clients shouldn't depend on interfaces they don't use.

**Bad:**
```swift
protocol Worker {
    func work()
    func eat()
    func sleep()
}

class Robot: Worker {
    func work() { print("Working") }
    func eat() { /* Robots don't eat! */ }
    func sleep() { /* Robots don't sleep! */ }
}
```

**Good:**
```swift
protocol Workable {
    func work()
}

protocol Eatable {
    func eat()
}

protocol Sleepable {
    func sleep()
}

class Human: Workable, Eatable, Sleepable {
    func work() { print("Working") }
    func eat() { print("Eating") }
    func sleep() { print("Sleeping") }
}

class Robot: Workable {
    func work() { print("Working") }
}
```

### D - Dependency Inversion Principle

Depend on abstractions, not concretions.

**Bad:**
```swift
class EmailService {
    func sendEmail() { /* ... */ }
}

class NotificationManager {
    let emailService = EmailService() // Hard dependency!
    
    func notify() {
        emailService.sendEmail()
    }
}
```

**Good:**
```swift
protocol NotificationService {
    func send()
}

class EmailService: NotificationService {
    func send() { /* Send email */ }
}

class SMSService: NotificationService {
    func send() { /* Send SMS */ }
}

class NotificationManager {
    let service: NotificationService
    
    init(service: NotificationService) {
        self.service = service
    }
    
    func notify() {
        service.send()
    }
}

// Usage
let manager1 = NotificationManager(service: EmailService())
let manager2 = NotificationManager(service: SMSService())
```

---

## Design Patterns

### 1. Strategy Pattern

Encapsulate algorithms and make them interchangeable.

```swift
protocol SortStrategy {
    func sort<T: Comparable>(_ array: [T]) -> [T]
}

class BubbleSortStrategy: SortStrategy {
    func sort<T: Comparable>(_ array: [T]) -> [T] {
        // Bubble sort implementation
        return array.sorted()
    }
}

class QuickSortStrategy: SortStrategy {
    func sort<T: Comparable>(_ array: [T]) -> [T] {
        // Quick sort implementation
        return array.sorted()
    }
}

class Sorter {
    private var strategy: SortStrategy
    
    init(strategy: SortStrategy) {
        self.strategy = strategy
    }
    
    func setStrategy(_ strategy: SortStrategy) {
        self.strategy = strategy
    }
    
    func sort<T: Comparable>(_ array: [T]) -> [T] {
        return strategy.sort(array)
    }
}

// Usage
let sorter = Sorter(strategy: BubbleSortStrategy())
let sorted = sorter.sort([3, 1, 2])

sorter.setStrategy(QuickSortStrategy())
let sorted2 = sorter.sort([5, 2, 8])
```

### 2. Factory Pattern

Create objects without specifying exact class.

```swift
protocol Vehicle {
    func drive()
}

class Car: Vehicle {
    func drive() { print("Driving car") }
}

class Truck: Vehicle {
    func drive() { print("Driving truck") }
}

class VehicleFactory {
    enum VehicleType {
        case car, truck
    }
    
    static func createVehicle(type: VehicleType) -> Vehicle {
        switch type {
        case .car:
            return Car()
        case .truck:
            return Truck()
        }
    }
}

// Usage
let vehicle = VehicleFactory.createVehicle(type: .car)
vehicle.drive()
```

### 3. Observer Pattern (Delegation)

```swift
protocol DownloadDelegate: AnyObject {
    func downloadDidComplete(data: Data)
    func downloadDidFail(error: Error)
}

class Downloader {
    weak var delegate: DownloadDelegate?
    
    func download(from url: URL) {
        // Download logic
        // On success:
        // delegate?.downloadDidComplete(data: data)
        // On failure:
        // delegate?.downloadDidFail(error: error)
    }
}

class ViewController: DownloadDelegate {
    let downloader = Downloader()
    
    func startDownload() {
        downloader.delegate = self
        downloader.download(from: someURL)
    }
    
    func downloadDidComplete(data: Data) {
        print("Download complete")
    }
    
    func downloadDidFail(error: Error) {
        print("Download failed")
    }
}
```

---

## Legacy Code Strategies

### 1. Characterization Tests

When no tests exist, write tests that document current behavior.

```swift
// Legacy code - no tests
class OrderProcessor {
    func processOrder(_ order: Order) -> Bool {
        // Complex logic, no one knows what it does
        // ...
        return true
    }
}

// Write characterization tests
class OrderProcessorTests: XCTestCase {
    func testProcessOrder_ValidOrder_ReturnsTrue() {
        // Document what it DOES do (not what it SHOULD do)
        let processor = OrderProcessor()
        let order = Order(/* ... */)
        
        let result = processor.processOrder(order)
        
        XCTAssertTrue(result) // Whatever it returns, document it
    }
}
```

### 2. Strangler Fig Pattern

Gradually replace old system with new system.

```swift
// Old legacy class
class LegacyUserManager {
    func getUser(id: Int) -> User? {
        // Old, messy code
        return nil
    }
}

// New interface
protocol UserRepository {
    func fetchUser(id: Int) async throws -> User
}

// Adapter wraps legacy code
class LegacyUserAdapter: UserRepository {
    private let legacyManager = LegacyUserManager()
    
    func fetchUser(id: Int) async throws -> User {
        guard let user = legacyManager.getUser(id: id) else {
            throw UserError.notFound
        }
        return user
    }
}

// New implementation
class ModernUserRepository: UserRepository {
    func fetchUser(id: Int) async throws -> User {
        // Clean, new code
        return User()
    }
}

// Usage - can switch implementations
class ViewModel {
    let repository: UserRepository
    
    init(repository: UserRepository = ModernUserRepository()) {
        self.repository = repository
    }
}
```

### 3. Seam Technique

Find seams where you can inject test doubles.

**Before (No seams):**
```swift
class UserService {
    func fetchUser() {
        let data = URLSession.shared.dataTask(/* ... */) // Can't mock!
    }
}
```

**After (With seam):**
```swift
protocol NetworkClient {
    func request(url: URL) async throws -> Data
}

class URLSessionClient: NetworkClient {
    func request(url: URL) async throws -> Data {
        let (data, _) = try await URLSession.shared.data(from: url)
        return data
    }
}

class UserService {
    let client: NetworkClient
    
    init(client: NetworkClient = URLSessionClient()) {
        self.client = client
    }
    
    func fetchUser() async throws -> User {
        let data = try await client.request(url: userURL)
        return try JSONDecoder().decode(User.self, from: data)
    }
}

// Now testable!
class MockNetworkClient: NetworkClient {
    func request(url: URL) async throws -> Data {
        return mockData
    }
}
```

---

## Testing Legacy Code

### Sprout Method

Add new functionality as a separate method, test it in isolation.

```swift
// Legacy method - hard to test
func processPayment() {
    // 500 lines of untested code
    // ...
    
    // Need to add new feature here
}

// Sprout new method (testable!)
func calculateLateFee(days: Int) -> Double {
    return Double(days) * 10.0
}

// Modified legacy method
func processPayment() {
    // 500 lines of untested code
    // ...
    
    // Call new method
    let fee = calculateLateFee(days: daysPastDue)
    
    // ...
}

// Tests for new method
func testCalculateLateFeee_10Days_Returns100() {
    XCTAssertEqual(calculateLateFee(days: 10), 100.0)
}
```

### Wrap Method

Wrap existing method and add new functionality.

```swift
// Legacy method
func save() {
    // Saves to database
}

// Wrap it
func saveAndLog() {
    save() // Call original
    log("Saved") // Add new functionality
}

private func log(_ message: String) {
    print(message)
}
```

---

## Clean Code Practices

### 1. Meaningful Names

```swift
// Bad
let d = 86400
let x = getUserData()
func calc() { }

// Good
let secondsInDay = 86400
let userData = fetchUserProfile()
func calculateMonthlyPayment() { }
```

### 2. Small Functions

```swift
// One responsibility per function
func validateEmail(_ email: String) -> Bool {
    return email.contains("@") && email.contains(".")
}

func saveUser(_ user: User) {
    database.save(user)
}

func sendWelcomeEmail(to user: User) {
    emailService.send(to: user.email, template: .welcome)
}
```

### 3. Comments

```swift
// Bad - Comments that explain WHAT code does
// Increment counter by 1
counter += 1

// Check if user is admin
if user.role == "admin" {
    // ...
}

// Good - Comments that explain WHY
// User count must be cached because API rate limits
let cachedUserCount = cache.getUserCount()

// iOS 13 workaround for navigation bar bug
if #available(iOS 13, *) {
    navigationController?.navigationBar.setNeedsLayout()
}
```

### 4. Error Handling

```swift
// Bad - Silent failures
func fetchUser() -> User? {
    do {
        return try database.fetch()
    } catch {
        return nil // Lost error information!
    }
}

// Good - Propagate errors
func fetchUser() throws -> User {
    return try database.fetch()
}

// OR return Result
func fetchUser() -> Result<User, Error> {
    do {
        let user = try database.fetch()
        return .success(user)
    } catch {
        return .failure(error)
    }
}
```

### 5. DRY (Don't Repeat Yourself)

```swift
// Bad
let user1 = User(name: name1, email: email1, age: age1)
database.save(user1)
cache.store(user1)
analytics.track("user_created", user1)

let user2 = User(name: name2, email: email2, age: age2)
database.save(user2)
cache.store(user2)
analytics.track("user_created", user2)

// Good
func createAndSaveUser(name: String, email: String, age: Int) -> User {
    let user = User(name: name, email: email, age: age)
    database.save(user)
    cache.store(user)
    analytics.track("user_created", user)
    return user
}

let user1 = createAndSaveUser(name: name1, email: email1, age: age1)
let user2 = createAndSaveUser(name: name2, email: email2, age: age2)
```

---

## Interview Questions

### Q1: What is refactoring?

**Answer:** Improving code structure without changing its external behavior. Goal is to make code more maintainable, readable, and flexible.

### Q2: When should you refactor?

**Answer:**
- Before adding new features (clean first)
- When you see duplication
- During code review
- When code becomes hard to understand
- Red-Green-Refactor (TDD)

### Q3: What are code smells?

**Answer:** Signs that code might need refactoring:
- Long methods
- Large classes
- Duplicate code
- Long parameter lists
- Deep nesting

### Q4: Explain SOLID principles

**Answer:**
- **S**ingle Responsibility - One reason to change
- **O**pen/Closed - Open for extension, closed for modification
- **L**iskov Substitution - Subtypes must be substitutable
- **I**nterface Segregation - No fat interfaces
- **D**ependency Inversion - Depend on abstractions

### Q5: How do you test legacy code?

**Answer:**
1. Write characterization tests (document current behavior)
2. Find seams (places to inject dependencies)
3. Extract and test new methods (sprout method)
4. Gradually refactor with test coverage

### Q6: What's the difference between refactoring and rewriting?

**Answer:**
- **Refactoring:** Small, incremental improvements
- **Rewriting:** Starting from scratch

Refactoring is safer - always have working code.

### Q7: How do you handle a massive class?

**Answer:**
1. Extract related methods into new classes
2. Identify and separate responsibilities
3. Use composition over inheritance
4. Apply SOLID principles

---

## Refactoring Checklist

### Before Refactoring
- [ ] Tests exist (or write them)
- [ ] Understand current behavior
- [ ] Have version control backup
- [ ] Small, incremental changes

### During Refactoring
- [ ] Run tests after each change
- [ ] One refactoring at a time
- [ ] Commit frequently
- [ ] Keep code working

### After Refactoring
- [ ] All tests still pass
- [ ] Code is more readable
- [ ] Less duplication
- [ ] Simpler structure

---

## Resources

- **Books:**
  - "Refactoring" by Martin Fowler
  - "Clean Code" by Robert Martin
  - "Working Effectively with Legacy Code" by Michael Feathers

- **Tools:**
  - SwiftLint - Enforce style
  - SonarQube - Code quality
  - Xcode Refactoring Tools

---

This guide gives you the tools to handle any legacy code and write clean, maintainable Swift!
