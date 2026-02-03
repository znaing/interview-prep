# Swift Concurrency - Complete Guide

Deep dive into Swift's modern concurrency features: async/await, actors, task groups, and more.

---

## Table of Contents
1. [Concurrency Fundamentals](#concurrency-fundamentals)
2. [Async/Await Deep Dive](#asyncawait-deep-dive)
3. [Tasks & Task Groups](#tasks--task-groups)
4. [Actors](#actors)
5. [Sendable Protocol](#sendable-protocol)
6. [AsyncSequence & AsyncStream](#asyncsequence--asyncstream)
7. [MainActor & Global Actors](#mainactor--global-actors)
8. [Structured Concurrency](#structured-concurrency)
9. [Common Patterns](#common-patterns)
10. [Interview Questions](#interview-questions)

---

## Concurrency Fundamentals

### Old Way vs New Way

**Old (GCD - Grand Central Dispatch):**
```swift
DispatchQueue.global().async {
    // Background work
    let data = fetchData()
    
    DispatchQueue.main.async {
        // Update UI
        self.updateUI(with: data)
    }
}
```

**Problems:**
- Easy to get wrong
- Callback hell
- Memory leaks (strong self references)
- No automatic thread switching

**New (Swift Concurrency):**
```swift
Task {
    let data = await fetchData()
    await updateUI(with: data) // Automatically on main thread if needed
}
```

**Benefits:**
- Cleaner syntax
- Compiler-enforced safety
- Automatic thread management
- Better cancellation support

---

## Async/Await Deep Dive

### Basic Async Function

```swift
func fetchUserData(id: Int) async throws -> User {
    let url = URL(string: "https://api.example.com/users/\(id)")!
    let (data, _) = try await URLSession.shared.data(from: url)
    return try JSONDecoder().decode(User.self, from: data)
}
```

**Key Points:**
- `async` - Function takes time, can suspend
- `await` - Suspension point, thread released
- `throws` - Can fail with errors

### Calling Async Functions

**From Another Async Function:**
```swift
func loadUserProfile(id: Int) async throws -> Profile {
    let user = try await fetchUserData(id: id)
    let posts = try await fetchUserPosts(userId: id)
    return Profile(user: user, posts: posts)
}
```

**From Sync Context (SwiftUI):**
```swift
struct ContentView: View {
    @State private var user: User?
    
    var body: some View {
        Text(user?.name ?? "Loading...")
            .task {
                user = try? await fetchUserData(id: 1)
            }
    }
}
```

**From Sync Context (UIKit):**
```swift
class ViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        
        Task {
            let user = try await fetchUserData(id: 1)
            updateUI(with: user)
        }
    }
}
```

### Async Let - Parallel Execution

**Sequential (Slow):**
```swift
func loadDashboard() async throws -> Dashboard {
    let user = try await fetchUser()      // Wait 1 second
    let posts = try await fetchPosts()    // Wait 1 second
    let friends = try await fetchFriends() // Wait 1 second
    // Total: 3 seconds
    
    return Dashboard(user: user, posts: posts, friends: friends)
}
```

**Parallel (Fast):**
```swift
func loadDashboard() async throws -> Dashboard {
    async let user = fetchUser()      // Start immediately
    async let posts = fetchPosts()    // Start immediately
    async let friends = fetchFriends() // Start immediately
    
    // Wait for all three (runs in parallel)
    let results = try await (user, posts, friends)
    // Total: 1 second (max of the three)
    
    return Dashboard(user: results.0, posts: results.1, friends: results.2)
}
```

**When to use:**
- Independent tasks
- Can run in parallel
- All results needed

---

## Tasks & Task Groups

### Unstructured Tasks

**Task - Fire and Forget:**
```swift
Task {
    await doSomething()
}

// OR store for cancellation
let task = Task {
    await longRunningWork()
}

// Later...
task.cancel()
```

**Task Priority:**
```swift
Task(priority: .high) {
    await urgentWork()
}

Task(priority: .low) {
    await backgroundWork()
}
```

**Priorities:**
- `.high` - User-initiated
- `.medium` - Default
- `.low` - Background work
- `.background` - Lowest priority

### Detached Tasks

**Regular Task (Inherits Context):**
```swift
@MainActor
func doWork() {
    Task {
        // Still on MainActor!
        print(Thread.isMainThread) // true
    }
}
```

**Detached Task (Fresh Context):**
```swift
@MainActor
func doWork() {
    Task.detached {
        // NOT on MainActor
        print(Thread.isMainThread) // false
    }
}
```

**When to use detached:**
- Heavy computation
- Don't want to inherit actor context
- Background processing

### Task Groups

**Dynamic Number of Tasks:**
```swift
func fetchAllUsers(ids: [Int]) async throws -> [User] {
    try await withThrowingTaskGroup(of: User.self) { group in
        // Add tasks dynamically
        for id in ids {
            group.addTask {
                try await fetchUser(id: id)
            }
        }
        
        // Collect results
        var users: [User] = []
        for try await user in group {
            users.append(user)
        }
        return users
    }
}
```

**Example: Download Images in Parallel:**
```swift
func downloadImages(urls: [URL]) async throws -> [UIImage] {
    try await withThrowingTaskGroup(of: (Int, UIImage).self) { group in
        for (index, url) in urls.enumerated() {
            group.addTask {
                let (data, _) = try await URLSession.shared.data(from: url)
                guard let image = UIImage(data: data) else {
                    throw ImageError.invalidData
                }
                return (index, image)
            }
        }
        
        // Preserve order
        var images: [Int: UIImage] = [:]
        for try await (index, image) in group {
            images[index] = image
        }
        
        return urls.indices.map { images[$0]! }
    }
}
```

**Non-Throwing Version:**
```swift
func processItems(_ items: [String]) async -> [Result<String, Error>] {
    await withTaskGroup(of: Result<String, Error>.self) { group in
        for item in items {
            group.addTask {
                do {
                    let result = try await process(item)
                    return .success(result)
                } catch {
                    return .failure(error)
                }
            }
        }
        
        var results: [Result<String, Error>] = []
        for await result in group {
            results.append(result)
        }
        return results
    }
}
```

---

## Actors

### What are Actors?

Actors prevent data races by ensuring only one task accesses their state at a time.

**Problem (Class - Not Thread Safe):**
```swift
class Counter {
    var count = 0
    
    func increment() {
        count += 1 // RACE CONDITION!
    }
}

// Multiple threads calling increment simultaneously = CRASH or wrong count
```

**Solution (Actor - Thread Safe):**
```swift
actor Counter {
    var count = 0
    
    func increment() {
        count += 1 // Safe! Only one task at a time
    }
}

// Usage
let counter = Counter()

await counter.increment() // Must use await!
let value = await counter.count // Must use await!
```

### Actor Example: Bank Account

```swift
actor BankAccount {
    private var balance: Double
    
    init(initialBalance: Double) {
        self.balance = initialBalance
    }
    
    func deposit(amount: Double) {
        balance += amount
    }
    
    func withdraw(amount: Double) throws {
        guard balance >= amount else {
            throw BankError.insufficientFunds
        }
        balance -= amount
    }
    
    func getBalance() -> Double {
        return balance
    }
}

// Safe concurrent usage
let account = BankAccount(initialBalance: 1000)

Task {
    await account.deposit(amount: 100)
}

Task {
    try await account.withdraw(amount: 50)
}

// No data races!
```

### Actor Isolation

**Isolated Properties (Private by Default):**
```swift
actor DataManager {
    private var data: [String] = [] // Isolated
    
    func add(_ item: String) {
        data.append(item) // Safe - inside actor
    }
    
    nonisolated func publicInfo() -> String {
        // Can't access data here!
        return "Data Manager"
    }
}
```

### Actor Reentrancy

**Important Concept:**
```swift
actor ImageCache {
    private var images: [String: UIImage] = [:]
    
    func image(for key: String) async -> UIImage? {
        // Check cache
        if let cached = images[key] {
            return cached
        }
        
        // Download (suspension point!)
        let image = await downloadImage(key)
        
        // DANGER: State might have changed during await!
        // Another task might have added this image
        if images[key] == nil {
            images[key] = image
        }
        
        return image
    }
}
```

**Why?** After `await`, another task might have run!

**Better Approach:**
```swift
actor ImageCache {
    private var images: [String: UIImage] = [:]
    private var inProgress: [String: Task<UIImage, Error>] = [:]
    
    func image(for key: String) async throws -> UIImage {
        // Check cache
        if let cached = images[key] {
            return cached
        }
        
        // Check in-progress
        if let task = inProgress[key] {
            return try await task.value
        }
        
        // Start new download
        let task = Task {
            try await downloadImage(key)
        }
        inProgress[key] = task
        
        do {
            let image = try await task.value
            images[key] = image
            inProgress[key] = nil
            return image
        } catch {
            inProgress[key] = nil
            throw error
        }
    }
}
```

---

## Sendable Protocol

### What is Sendable?

Protocol indicating a type is safe to send across concurrency boundaries.

**Value Types (Structs/Enums) - Automatically Sendable:**
```swift
struct User: Sendable {
    let id: Int
    let name: String
}

// Safe to send between actors
actor UserManager {
    func update(_ user: User) { // OK!
        // ...
    }
}
```

**Classes - Must Explicitly Conform:**
```swift
// ❌ Bad - Not thread safe
class UserSettings {
    var theme: String = "light"
}

// ✅ Good - Immutable, thread safe
final class UserSettings: Sendable {
    let theme: String
    init(theme: String) { self.theme = theme }
}

// ✅ Good - Uses actor for mutable state
actor UserSettings {
    var theme: String = "light"
}
```

**@Sendable Closures:**
```swift
func performWork(completion: @Sendable @escaping () -> Void) {
    Task {
        // Work...
        completion() // Safe to call from any context
    }
}
```

---

## AsyncSequence & AsyncStream

### AsyncSequence

Like `Sequence` but async.

**Example: Async Array Processing:**
```swift
let numbers = [1, 2, 3, 4, 5]

for await number in numbers.async {
    print(number)
}
```

**Custom AsyncSequence:**
```swift
struct Countdown: AsyncSequence {
    typealias Element = Int
    let start: Int
    
    func makeAsyncIterator() -> AsyncIterator {
        AsyncIterator(count: start)
    }
    
    struct AsyncIterator: AsyncIteratorProtocol {
        var count: Int
        
        mutating func next() async -> Int? {
            guard count > 0 else { return nil }
            try? await Task.sleep(nanoseconds: 1_000_000_000)
            defer { count -= 1 }
            return count
        }
    }
}

// Usage
for await number in Countdown(start: 5) {
    print(number) // 5, 4, 3, 2, 1 (one per second)
}
```

### AsyncStream

Easy way to create AsyncSequence.

**Example: Location Updates:**
```swift
import CoreLocation

class LocationManager: NSObject, ObservableObject, CLLocationManagerDelegate {
    private let manager = CLLocationManager()
    
    var locationStream: AsyncStream<CLLocation> {
        AsyncStream { continuation in
            // Store continuation for later use
            self.locationContinuation = continuation
            
            manager.delegate = self
            manager.requestWhenInUseAuthorization()
            manager.startUpdatingLocation()
            
            continuation.onTermination = { @Sendable _ in
                self.manager.stopUpdatingLocation()
            }
        }
    }
    
    private var locationContinuation: AsyncStream<CLLocation>.Continuation?
    
    func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
        for location in locations {
            locationContinuation?.yield(location)
        }
    }
}

// Usage
let locationManager = LocationManager()

Task {
    for await location in locationManager.locationStream {
        print("Location: \(location.coordinate)")
    }
}
```

**Example: Timer:**
```swift
func timer(interval: TimeInterval) -> AsyncStream<Date> {
    AsyncStream { continuation in
        let timer = Timer.scheduledTimer(withTimeInterval: interval, repeats: true) { _ in
            continuation.yield(Date())
        }
        
        continuation.onTermination = { @Sendable _ in
            timer.invalidate()
        }
    }
}

// Usage
for await date in timer(interval: 1.0) {
    print("Tick: \(date)")
}
```

---

## MainActor & Global Actors

### MainActor

Ensures code runs on main thread.

**Class Level:**
```swift
@MainActor
class ViewModel: ObservableObject {
    @Published var data: [Item] = []
    
    func loadData() async {
        // All code here runs on main thread
        let items = await fetchItems()
        self.data = items // Safe UI update
    }
}
```

**Method Level:**
```swift
class DataManager {
    var items: [Item] = []
    
    @MainActor
    func updateUI(with items: [Item]) {
        self.items = items // Runs on main thread
    }
    
    func fetchData() async {
        let items = await downloadItems()
        await updateUI(with: items) // Switches to main thread
    }
}
```

**Property Level:**
```swift
class ViewModel {
    @MainActor var displayName: String = ""
    
    func updateName() async {
        await MainActor.run {
            displayName = "New Name"
        }
    }
}
```

### Custom Global Actors

**Example: Database Actor:**
```swift
@globalActor
struct DatabaseActor {
    actor ActorType { }
    static let shared = ActorType()
}

@DatabaseActor
class DatabaseManager {
    private var connection: DatabaseConnection?
    
    func query(_ sql: String) -> [Row] {
        // All queries serialized through actor
        return connection?.execute(sql) ?? []
    }
}

// Usage
let db = DatabaseManager()
await db.query("SELECT * FROM users")
```

---

## Structured Concurrency

### Task Tree

```swift
func processData() async {
    await withTaskGroup(of: Void.self) { group in
        // Parent task
        group.addTask {
            // Child task 1
            await processChunk1()
        }
        
        group.addTask {
            // Child task 2
            await processChunk2()
        }
        
        // Parent waits for all children
    }
    // All children complete before continuing
}
```

### Cancellation

**Checking Cancellation:**
```swift
func longRunningWork() async throws {
    for i in 0..<1000 {
        // Check if cancelled
        try Task.checkCancellation()
        
        await processItem(i)
    }
}

// OR
func work() async {
    while !Task.isCancelled {
        await doSomething()
    }
}
```

**Handling Cancellation:**
```swift
let task = Task {
    defer {
        print("Cleaning up...")
    }
    
    do {
        try await longWork()
    } catch is CancellationError {
        print("Task was cancelled")
    }
}

// Cancel from outside
task.cancel()
```

**Automatic Cancellation:**
```swift
await withTaskGroup(of: Void.self) { group in
    group.addTask { await task1() }
    group.addTask { await task2() }
    group.addTask { await task3() }
    
    // If any task throws, all are cancelled
}
```

---

## Common Patterns

### 1. Retry with Backoff

```swift
func fetchWithRetry<T>(
    maxAttempts: Int = 3,
    operation: () async throws -> T
) async throws -> T {
    var attempt = 0
    var delay: TimeInterval = 1.0
    
    while attempt < maxAttempts {
        do {
            return try await operation()
        } catch {
            attempt += 1
            if attempt >= maxAttempts {
                throw error
            }
            
            try await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
            delay *= 2 // Exponential backoff
        }
    }
    
    fatalError("Should not reach here")
}

// Usage
let data = try await fetchWithRetry {
    try await networkService.fetchData()
}
```

### 2. Timeout

```swift
func withTimeout<T>(
    seconds: TimeInterval,
    operation: @escaping () async throws -> T
) async throws -> T {
    try await withThrowingTaskGroup(of: T.self) { group in
        // Actual operation
        group.addTask {
            try await operation()
        }
        
        // Timeout task
        group.addTask {
            try await Task.sleep(nanoseconds: UInt64(seconds * 1_000_000_000))
            throw TimeoutError()
        }
        
        // Return first result
        let result = try await group.next()!
        group.cancelAll()
        return result
    }
}

// Usage
let data = try await withTimeout(seconds: 5) {
    try await slowNetworkCall()
}
```

### 3. Debounce

```swift
actor Debouncer {
    private var task: Task<Void, Never>?
    
    func submit(delay: TimeInterval, action: @escaping () async -> Void) {
        task?.cancel()
        
        task = Task {
            do {
                try await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
                await action()
            } catch {}
        }
    }
}

// Usage
let debouncer = Debouncer()

// In search field
func searchTextChanged(_ text: String) {
    Task {
        await debouncer.submit(delay: 0.3) {
            await performSearch(text)
        }
    }
}
```

### 4. Progress Tracking

```swift
func downloadFiles(_ urls: [URL]) async throws -> [Data] {
    try await withThrowingTaskGroup(of: (Int, Data).self) { group in
        for (index, url) in urls.enumerated() {
            group.addTask {
                let (data, _) = try await URLSession.shared.data(from: url)
                return (index, data)
            }
        }
        
        var completed = 0
        var results: [Int: Data] = [:]
        
        for try await (index, data) in group {
            results[index] = data
            completed += 1
            print("Progress: \(completed)/\(urls.count)")
        }
        
        return urls.indices.map { results[$0]! }
    }
}
```

---

## Interview Questions

### Q1: What's the difference between Task and Task.detached?

**Answer:**
- **Task:** Inherits priority and actor context from parent
- **Task.detached:** Creates independent task with fresh context

```swift
@MainActor
func example() {
    Task {
        print(Thread.isMainThread) // true - inherits MainActor
    }
    
    Task.detached {
        print(Thread.isMainThread) // false - independent
    }
}
```

### Q2: What are actors and why use them?

**Answer:**
Actors prevent data races by serializing access to mutable state.

**Problem:** Classes aren't thread-safe
**Solution:** Actors ensure only one task accesses state at a time

```swift
actor SafeCounter {
    var count = 0
    func increment() { count += 1 }
}
```

### Q3: What is actor reentrancy?

**Answer:**
After `await`, state might have changed because other tasks could run.

```swift
actor Cache {
    var data: [String: Int] = [:]
    
    func getValue(_ key: String) async -> Int {
        if let value = data[key] {
            return value
        }
        
        let value = await compute() // Suspension point!
        // WARNING: data might have changed here!
        
        data[key] = value
        return value
    }
}
```

### Q4: async let vs Task Group?

**Answer:**
- **async let:** Fixed number of known tasks at compile time
- **Task Group:** Dynamic number of tasks at runtime

```swift
// async let - 3 known tasks
async let a = fetch1()
async let b = fetch2()
async let c = fetch3()
let results = await (a, b, c)

// Task Group - unknown number
await withTaskGroup(of: Int.self) { group in
    for id in userIds { // Runtime count
        group.addTask { await fetch(id) }
    }
}
```

### Q5: What's @MainActor?

**Answer:**
Global actor ensuring code runs on main thread (for UI updates).

```swift
@MainActor
class ViewModel {
    var data = [] // Always accessed on main thread
}
```

### Q6: How do you cancel tasks?

**Answer:**
```swift
let task = Task {
    try Task.checkCancellation() // Throws if cancelled
    // OR
    if Task.isCancelled { return }
}

task.cancel() // Cancel from outside
```

### Q7: What's Sendable?

**Answer:**
Protocol indicating a type is safe to pass across actors/tasks.

- Value types (structs) are automatically Sendable
- Classes must be immutable or use actors
- Closures can be @Sendable

---

## Quick Reference

### Task Creation

```swift
Task { await work() }                    // Unstructured
Task(priority: .high) { await work() }   // With priority
Task.detached { await work() }           // Independent
```

### Parallel Execution

```swift
// Fixed tasks
async let a = fetch1()
async let b = fetch2()
await (a, b)

// Dynamic tasks
await withTaskGroup(of: T.self) { group in
    group.addTask { await work() }
}
```

### Actors

```swift
actor MyActor {
    var state = 0
    func update() { state += 1 }
}

let actor = MyActor()
await actor.update() // Must await
```

### Main Thread

```swift
@MainActor
func updateUI() { /* runs on main */ }

await MainActor.run {
    /* runs on main */
}
```

---

## Resources

- [Swift Concurrency Documentation](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)
- [WWDC Videos on Concurrency](https://developer.apple.com/videos/play/wwdc2021/10132/)
- [Swift Evolution Proposals](https://github.com/apple/swift-evolution)
