# SwiftUI Posts App - Step-by-Step Tutorial

This tutorial will walk you through building a complete SwiftUI app from scratch. You'll learn how each component works and how they all fit together.

---

## Table of Contents
1. [Project Setup](#step-1-project-setup)
2. [Understanding the Architecture](#step-2-understanding-the-architecture)
3. [Creating the Model](#step-3-creating-the-model)
4. [Building the Network Layer](#step-4-building-the-network-layer)
5. [Creating the ViewModel](#step-5-creating-the-viewmodel)
6. [Building the UI](#step-6-building-the-ui)
7. [Testing Your Work](#step-7-testing-your-work)
8. [How It All Works Together](#step-8-how-it-all-works-together)

---

## Step 1: Project Setup

### Create a New Xcode Project

1. Open Xcode
2. File → New → Project
3. Choose "iOS" → "App"
4. Click "Next"
5. Configure your project:
   - **Product Name**: PostsApp
   - **Interface**: SwiftUI
   - **Language**: Swift
   - **Storage**: None
6. Click "Next" and save it wherever you'd like

### Create Folder Structure

We'll organize our code into logical groups. In Xcode's Project Navigator:

1. Right-click on "PostsApp" folder
2. New Group → name it "Models"
3. Repeat for: "Services", "ViewModels", "Views", "Tests"

Your structure should look like:
```
PostsApp/
├── Models/
├── Services/
├── ViewModels/
├── Views/
└── PostsApp.swift (already exists)
```

**Why folders?** Organization makes code easier to find and understand. It follows the MVVM pattern we'll be using.

---

## Step 2: Understanding the Architecture

Before we write code, let's understand **MVVM** (Model-View-ViewModel):

```
┌─────────────┐
│    VIEW     │  ← SwiftUI UI (what user sees)
│  (SwiftUI)  │
└──────┬──────┘
       │ observes
       ↓
┌─────────────┐
│  VIEWMODEL  │  ← Manages state & business logic
│ (@Published │
└──────┬──────┘
       │ uses
       ↓
┌─────────────┐
│   SERVICE   │  ← Makes API calls
│  (Network)  │
└──────┬──────┘
       │ returns
       ↓
┌─────────────┐
│    MODEL    │  ← Data structure
│   (Post)    │
└─────────────┘
```

**Data Flow:**
1. View asks ViewModel to load data
2. ViewModel asks Service to fetch from API
3. Service returns Model (Post objects)
4. ViewModel updates its @Published properties
5. View automatically refreshes (reactive!)

**Why MVVM?**
- **Testable**: You can test ViewModel without UI
- **Reusable**: Same ViewModel works on iPhone/iPad/Mac
- **Clean**: Each layer has one responsibility

---

## Step 3: Creating the Model

### What is a Model?

A **Model** is a simple data structure that represents real-world objects. In our case: a blog post.

### Create Post.swift

1. Right-click "Models" folder → New File
2. Choose "Swift File"
3. Name it `Post.swift`
4. Add this code:

```swift
//
//  Post.swift
//  PostsApp
//

import Foundation

struct Post: Identifiable, Codable {
    let id: Int
    let userId: Int
    let title: String
    let body: String
}
```

### Let's Break This Down

**`struct Post`** - A structure to hold post data

**`Identifiable`** - Required for SwiftUI Lists
- SwiftUI needs to uniquely identify each row
- Our `id` property satisfies this requirement
- Without it: compiler error!

**`Codable`** - Magic protocol for JSON parsing
- Combines `Encodable` + `Decodable`
- Automatically converts JSON ↔ Swift objects
- Property names MUST match JSON keys

**Properties:**
```swift
let id: Int        // Unique identifier
let userId: Int    // Who wrote the post
let title: String  // Post headline
let body: String   // Post content
```

**Why `let` instead of `var`?**
- `let` = immutable (can't change after creation)
- Posts from API shouldn't change
- Safer, prevents bugs

### The API Response

Our model matches this JSON structure:
```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat",
  "body": "quia et suscipit\nsuscipit..."
}
```

When we fetch posts, `Codable` automatically:
1. Reads JSON
2. Creates `Post` objects
3. Populates all properties

**Key Concept:** Property names MUST match JSON keys exactly!

---

## Step 4: Building the Network Layer

The Network Layer handles ALL communication with the API. It's separate from UI and business logic.

### Create NetworkService.swift

1. Right-click "Services" folder → New File
2. Name it `NetworkService.swift`
3. Start with error handling:

```swift
//
//  NetworkService.swift
//  PostsApp
//

import Foundation

enum NetworkError: Error {
    case invalidURL
    case invalidResponse
    case decodingError
    case serverError(statusCode: Int)
    case noData
    
    var errorDescription: String {
        switch self {
        case .invalidURL:
            return "Invalid URL"
        case .invalidResponse:
            return "Invalid server response"
        case .decodingError:
            return "Failed to decode data"
        case .serverError(let statusCode):
            return "Server error: \(statusCode)"
        case .noData:
            return "No data received"
        }
    }
}
```

### Understanding Error Handling

**Why custom errors?**
- Generic errors like "Error" aren't helpful
- Users need to know WHAT went wrong
- Different errors need different UI responses

**`enum NetworkError: Error`**
- Each case represents a specific failure
- Associated values (like `statusCode`) add context
- Computed property `errorDescription` makes user-friendly messages

### Now Add the Service Class

Add this below the error enum:

```swift
class NetworkService {
    static let shared = NetworkService()
    
    private init() {}
    
    func fetchPosts() async throws -> [Post] {
        // Step 1: Create URL
        guard let url = URL(string: "https://jsonplaceholder.typicode.com/posts") else {
            throw NetworkError.invalidURL
        }
        
        // Step 2: Make request
        let (data, response) = try await URLSession.shared.data(from: url)
        
        // Step 3: Validate response
        guard let httpResponse = response as? HTTPURLResponse else {
            throw NetworkError.invalidResponse
        }
        
        guard (200...299).contains(httpResponse.statusCode) else {
            throw NetworkError.serverError(statusCode: httpResponse.statusCode)
        }
        
        // Step 4: Decode JSON
        do {
            let posts = try JSONDecoder().decode([Post].self, from: data)
            return posts
        } catch {
            throw NetworkError.decodingError
        }
    }
}
```

### Deep Dive: Understanding Each Part

#### Singleton Pattern
```swift
static let shared = NetworkService()
private init() {}
```

**What is a Singleton?**
- Only ONE instance exists in your entire app
- Access it via `NetworkService.shared`
- `private init()` prevents creating more instances

**Why use it?**
- NetworkService doesn't need state
- One instance handles all requests
- Common pattern for services

#### Async/Await Function
```swift
func fetchPosts() async throws -> [Post]
```

**Breaking it down:**
- `async` - This function takes time (network call)
- `throws` - It might fail (network issues)
- `-> [Post]` - Returns an array of Posts

**Why async/await?**
- Old way: Completion handlers (callback hell)
- New way: Write async code like sync code
- Easier to read and maintain

#### Step 1: Creating the URL
```swift
guard let url = URL(string: "...") else {
    throw NetworkError.invalidURL
}
```

**What's happening:**
- `URL(string:)` returns `Optional<URL>` (might be nil)
- `guard let` unwraps it safely
- If it fails, throw error and exit function

#### Step 2: Making the Request
```swift
let (data, response) = try await URLSession.shared.data(from: url)
```

**Breaking it down:**
- `URLSession.shared` - System's network manager
- `.data(from:)` - Fetches data from URL
- `await` - Wait for response (async)
- `try` - Might throw errors
- Returns tuple: `(Data, URLResponse)`

**Why `await`?**
- Network calls take time (1-5 seconds)
- `await` pauses HERE without blocking UI
- When data arrives, function resumes

#### Step 3: Validating Response
```swift
guard let httpResponse = response as? HTTPURLResponse else {
    throw NetworkError.invalidResponse
}

guard (200...299).contains(httpResponse.statusCode) else {
    throw NetworkError.serverError(statusCode: httpResponse.statusCode)
}
```

**HTTP Status Codes:**
- 200-299 = Success ✅
- 400-499 = Client errors (bad request)
- 500-599 = Server errors (server crashed)

**What we're checking:**
1. Is response actually HTTP? (cast to `HTTPURLResponse`)
2. Is status code successful? (200-299 range)
3. If not, throw appropriate error

#### Step 4: Decoding JSON
```swift
do {
    let posts = try JSONDecoder().decode([Post].self, from: data)
    return posts
} catch {
    throw NetworkError.decodingError
}
```

**The Magic of Codable:**
- `JSONDecoder()` - Apple's JSON parser
- `.decode([Post].self, from: data)` - Convert JSON to Post array
- `[Post].self` - "I want an array of Post objects"
- If JSON structure doesn't match `Post`, throw error

**Common Decoding Errors:**
- JSON key doesn't match property name
- JSON value type wrong (string vs int)
- Missing required field

---

## Step 5: Creating the ViewModel

The **ViewModel** is the brain of our app. It manages state, calls the network service, and updates the UI.

### Create PostsViewModel.swift

1. Right-click "ViewModels" folder → New File
2. Name it `PostsViewModel.swift`
3. Add this code:

```swift
//
//  PostsViewModel.swift
//  PostsApp
//

import Foundation

@MainActor
class PostsViewModel: ObservableObject {
    @Published var posts: [Post] = []
    @Published var isLoading = false
    @Published var errorMessage: String?
    
    private let networkService: NetworkService
    
    init(networkService: NetworkService = .shared) {
        self.networkService = networkService
    }
    
    func loadPosts() async {
        isLoading = true
        errorMessage = nil
        
        do {
            posts = try await networkService.fetchPosts()
        } catch let error as NetworkError {
            errorMessage = error.errorDescription
        } catch {
            errorMessage = "An unexpected error occurred: \(error.localizedDescription)"
        }
        
        isLoading = false
    }
    
    func refreshPosts() async {
        await loadPosts()
    }
}
```

### Understanding the ViewModel

#### @MainActor
```swift
@MainActor
class PostsViewModel: ObservableObject {
```

**What is @MainActor?**
- Ensures ALL code in this class runs on the main thread
- UI updates MUST happen on main thread
- Swift's way of thread safety

**Why is this important?**
- Without it: Possible crashes
- UI updates from background thread = crash
- `@MainActor` prevents this automatically

#### ObservableObject
```swift
class PostsViewModel: ObservableObject {
```

**What does this do?**
- Tells SwiftUI "watch this object for changes"
- When `@Published` properties change → UI updates
- Required for reactive UI in SwiftUI

#### @Published Properties
```swift
@Published var posts: [Post] = []
@Published var isLoading = false
@Published var errorMessage: String?
```

**What is @Published?**
- Property wrapper that broadcasts changes
- When value changes → SwiftUI knows immediately
- Triggers view refresh automatically

**Our State Properties:**
1. **`posts`** - The actual data to display
2. **`isLoading`** - Show loading spinner?
3. **`errorMessage`** - Show error? (nil = no error)

**Why Optional for errorMessage?**
- `String?` = might be nil
- nil = no error
- Some String = show error message

#### Dependency Injection
```swift
private let networkService: NetworkService

init(networkService: NetworkService = .shared) {
    self.networkService = networkService
}
```

**What is Dependency Injection?**
- Passing dependencies from outside
- Default value: `NetworkService.shared`
- For testing: Pass a mock service

**Why do this?**
- Testing: Inject fake network service
- Flexibility: Easy to swap implementations
- Best practice in iOS development

#### Loading Posts Function
```swift
func loadPosts() async {
    isLoading = true
    errorMessage = nil
    
    do {
        posts = try await networkService.fetchPosts()
    } catch let error as NetworkError {
        errorMessage = error.errorDescription
    } catch {
        errorMessage = "An unexpected error occurred: \(error.localizedDescription)"
    }
    
    isLoading = false
}
```

**Step-by-Step Flow:**

1. **Set isLoading = true**
   - UI shows loading spinner
   - Happens INSTANTLY

2. **Clear previous error**
   - `errorMessage = nil`
   - Hide any old error messages

3. **Try to fetch posts**
   - `await` network call
   - Function pauses here
   - UI stays responsive!

4. **Handle success**
   - `posts = ...` triggers UI update
   - List automatically shows new posts

5. **Handle errors**
   - Catch specific errors (`NetworkError`)
   - Catch generic errors (anything else)
   - Set `errorMessage` → UI shows error

6. **Set isLoading = false**
   - Runs whether success or failure
   - Hide loading spinner

**Key Concept: State Machine**
Our app has these states:
- Loading (isLoading = true)
- Success (posts has data)
- Error (errorMessage has text)
- Initial (posts empty, not loading)

---

## Step 6: Building the UI

Now we create the visual part users interact with. SwiftUI makes this declarative - we describe WHAT we want, not HOW to build it.

### Create PostsListView.swift

1. Right-click "Views" folder → New File
2. Name it `PostsListView.swift`
3. Start with the main view:

```swift
//
//  PostsListView.swift
//  PostsApp
//

import SwiftUI

struct PostsListView: View {
    @StateObject private var viewModel = PostsViewModel()
    
    var body: some View {
        NavigationView {
            Group {
                if viewModel.isLoading {
                    ProgressView("Loading posts...")
                } else if let errorMessage = viewModel.errorMessage {
                    ErrorView(message: errorMessage) {
                        Task {
                            await viewModel.refreshPosts()
                        }
                    }
                } else {
                    List(viewModel.posts) { post in
                        NavigationLink(destination: PostDetailView(post: post)) {
                            PostRowView(post: post)
                        }
                    }
                    .refreshable {
                        await viewModel.refreshPosts()
                    }
                }
            }
            .navigationTitle("Posts")
            .task {
                await viewModel.loadPosts()
            }
        }
    }
}
```

### Understanding the Main View

#### @StateObject
```swift
@StateObject private var viewModel = PostsViewModel()
```

**What is @StateObject?**
- Creates and owns the ViewModel
- SwiftUI manages its lifecycle
- ViewModel survives view updates
- Only created ONCE

**StateObject vs ObservedObject:**
- `@StateObject` - View OWNS the object (creates it)
- `@ObservedObject` - View USES the object (passed in)

#### The Body
```swift
var body: some View {
    NavigationView {
        // content
    }
}
```

**NavigationView:**
- Enables navigation (push/pop screens)
- Adds navigation bar at top
- Required for `NavigationLink` to work

#### Conditional Rendering
```swift
Group {
    if viewModel.isLoading {
        ProgressView("Loading posts...")
    } else if let errorMessage = viewModel.errorMessage {
        ErrorView(message: errorMessage) { ... }
    } else {
        List(viewModel.posts) { post in
            // list content
        }
    }
}
```

**What's happening:**
- Show different UI based on state
- `if` - Check conditions
- `else if let` - Unwrap optional AND check
- `else` - Default case

**The Three States:**
1. **Loading**: Show spinner
2. **Error**: Show error message + retry button
3. **Success**: Show list of posts

**Why Group?**
- Groups multiple views
- Applies modifiers to all children
- Keeps code organized

#### The List
```swift
List(viewModel.posts) { post in
    NavigationLink(destination: PostDetailView(post: post)) {
        PostRowView(post: post)
    }
}
```

**Breaking it down:**

**`List(viewModel.posts)`**
- Creates scrollable list
- Iterates over posts array
- Uses `id` from `Identifiable`

**`{ post in }`**
- Closure - runs for each post
- `post` is the current item

**`NavigationLink`**
- Makes row tappable
- `destination:` where to go when tapped
- Pushes new screen onto navigation stack

**`PostRowView(post: post)`**
- Custom view for each row
- We'll create this next
- Receives the post as parameter

#### Pull-to-Refresh
```swift
.refreshable {
    await viewModel.refreshPosts()
}
```

**What is refreshable?**
- Adds pull-to-refresh gesture
- User pulls down → runs this code
- Closure is `async` - can `await`

#### Loading Data on Appear
```swift
.task {
    await viewModel.loadPosts()
}
```

**What is .task?**
- Runs when view appears
- Automatically cancelled if view disappears
- Perfect for async work on screen load

**Why not onAppear?**
- `onAppear` isn't async-friendly
- `.task` is designed for async/await
- Proper cancellation handling

### Create PostRowView

Add this INSIDE the same file, after PostsListView:

```swift
struct PostRowView: View {
    let post: Post
    
    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            Text(post.title)
                .font(.headline)
                .lineLimit(2)
            
            Text(post.body)
                .font(.subheadline)
                .foregroundColor(.secondary)
                .lineLimit(3)
        }
        .padding(.vertical, 4)
    }
}
```

**Understanding PostRowView:**

**`let post: Post`**
- Receives a post from parent
- Immutable (`let`)
- Required to display data

**`VStack`**
- Vertical stack
- Children arranged top-to-bottom
- `alignment: .leading` = left-aligned
- `spacing: 8` = 8 points between items

**Text Views:**
- `post.title` - The headline
- `post.body` - The content preview

**Modifiers:**
- `.font(.headline)` - Bigger, bold
- `.lineLimit(2)` - Max 2 lines, then "..."
- `.foregroundColor(.secondary)` - Gray text
- `.padding(.vertical, 4)` - Space above/below

### Create ErrorView

Add this after PostRowView:

```swift
struct ErrorView: View {
    let message: String
    let retryAction: () -> Void
    
    var body: some View {
        VStack(spacing: 16) {
            Image(systemName: "exclamationmark.triangle")
                .font(.system(size: 50))
                .foregroundColor(.orange)
            
            Text("Error")
                .font(.title2)
                .fontWeight(.semibold)
            
            Text(message)
                .font(.body)
                .foregroundColor(.secondary)
                .multilineTextAlignment(.center)
                .padding(.horizontal)
            
            Button(action: retryAction) {
                Text("Retry")
                    .fontWeight(.semibold)
                    .padding(.horizontal, 24)
                    .padding(.vertical, 12)
                    .background(Color.blue)
                    .foregroundColor(.white)
                    .cornerRadius(8)
            }
        }
        .padding()
    }
}
```

**Understanding ErrorView:**

**Properties:**
- `message: String` - Error text to display
- `retryAction: () -> Void` - Function to call when retry tapped

**Components:**
1. **Warning icon** - SF Symbol triangle
2. **"Error" title** - Clear heading
3. **Error message** - What went wrong
4. **Retry button** - Let user try again

**Button Styling:**
- Custom appearance (not default blue)
- Padding for touch target
- Background color
- Corner radius for rounded edges

### Create PostDetailView.swift

1. Right-click "Views" folder → New File
2. Name it `PostDetailView.swift`
3. Add this code:

```swift
//
//  PostDetailView.swift
//  PostsApp
//

import SwiftUI

struct PostDetailView: View {
    let post: Post
    
    var body: some View {
        ScrollView {
            VStack(alignment: .leading, spacing: 20) {
                // Post metadata
                HStack {
                    Label("User \(post.userId)", systemImage: "person.circle")
                        .font(.caption)
                        .foregroundColor(.secondary)
                    
                    Spacer()
                    
                    Label("ID: \(post.id)", systemImage: "number")
                        .font(.caption)
                        .foregroundColor(.secondary)
                }
                
                Divider()
                
                // Post title
                Text(post.title)
                    .font(.title2)
                    .fontWeight(.bold)
                
                // Post body
                Text(post.body)
                    .font(.body)
                    .lineSpacing(4)
            }
            .padding()
        }
        .navigationTitle("Post Details")
        .navigationBarTitleDisplayMode(.inline)
    }
}
```

**Understanding PostDetailView:**

**ScrollView:**
- Allows scrolling if content is long
- Wraps all content

**Layout:**
1. Metadata (user ID, post ID)
2. Divider line
3. Title (large)
4. Body text (full content)

**Label Views:**
- Combines icon + text
- `systemName:` uses SF Symbols
- Nice built-in styling

### Update PostsApp.swift

Finally, let's set our main view. Open `PostsApp.swift` and replace it with:

```swift
//
//  PostsApp.swift
//  PostsApp
//

import SwiftUI

@main
struct PostsApp: App {
    var body: some Scene {
        WindowGroup {
            PostsListView()
        }
    }
}
```

**What's @main?**
- App entry point
- First thing that runs
- Creates the window

---

## Step 7: Testing Your Work

### Run the App

1. Select a simulator (iPhone 15 Pro)
2. Click the Play button (or Cmd+R)
3. Wait for build...
4. App should launch!

### What You Should See

**Initial State:**
- "Loading posts..." spinner
- 1-2 seconds delay

**Success State:**
- List of 100 posts
- Scroll through them
- Tap one → see details
- Back button returns to list

**Pull to Refresh:**
- Pull down on list
- See refresh indicator
- Data reloads

### Testing Error Handling

To test errors, temporarily break the URL:

In `NetworkService.swift`, change:
```swift
// Change this:
guard let url = URL(string: "https://jsonplaceholder.typicode.com/posts") else {

// To this (wrong URL):
guard let url = URL(string: "https://jsonplaceholder.typicode.com/WRONG") else {
```

Run again - you should see:
- Error screen
- "Server error: 404" message  
- Retry button

**Remember to change it back!**

### Common Issues & Fixes

**Issue: Blank white screen**
- Check console for errors
- Make sure `PostsApp.swift` shows `PostsListView()`

**Issue: Compiler errors**
- Check all files are in the project
- Build (Cmd+B) to see specific errors

**Issue: App crashes**
- Check crash log in console
- Usually related to force-unwrapping optionals

**Issue: No data loads**
- Check console for network errors
- Ensure simulator has internet
- Verify URL is correct

---

## Step 8: How It All Works Together

Let's trace a complete flow from app launch to displaying data.

### The Complete Data Flow

```
┌─────────────────────────────────────────────────────┐
│ 1. APP LAUNCHES                                     │
│    PostsApp.swift creates PostsListView             │
└────────────────────┬────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────┐
│ 2. VIEW INITIALIZES                                 │
│    @StateObject creates PostsViewModel              │
│    ViewModel creates NetworkService                 │
└────────────────────┬────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────┐
│ 3. VIEW APPEARS                                     │
│    .task { await viewModel.loadPosts() }            │
└────────────────────┬────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────┐
│ 4. VIEWMODEL SETS LOADING STATE                     │
│    isLoading = true                                 │
│    → @Published triggers view update                │
│    → UI shows ProgressView                          │
└────────────────────┬────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────────┐
│ 5. NETWORK REQUEST STARTS                           │
│    await networkService.fetchPosts()                │
│    → Creates URL                                    │
│    → Makes HTTP GET request                         │
│    → Function pauses at 'await'                     │
└────────────────────┬────────────────────────────────┘
                     ↓
         ┌───────────┴────────────┐
         ↓                        ↓
┌──────────────────┐    ┌──────────────────┐
│ 6a. SUCCESS      │    │ 6b. FAILURE      │
│  Server responds │    │  Network error   │
│  Status: 200     │    │  Status: 500     │
└────────┬─────────┘    └────────┬─────────┘
         ↓                        ↓
┌──────────────────┐    ┌──────────────────┐
│ 7a. PARSE JSON   │    │ 7b. CATCH ERROR  │
│  JSONDecoder     │    │  errorMessage =  │
│  creates [Post]  │    │  "Server error"  │
└────────┬─────────┘    └────────┬─────────┘
         ↓                        ↓
┌──────────────────┐    ┌──────────────────┐
│ 8a. UPDATE STATE │    │ 8b. UPDATE STATE │
│  posts = data    │    │  posts = []      │
│  isLoading=false │    │  isLoading=false │
└────────┬─────────┘    └────────┬─────────┘
         ↓                        ↓
┌─────────────────────────────────────────┐
│ 9. VIEW UPDATES                         │
│    @Published triggered update          │
│    SwiftUI re-renders body              │
│    → Success: Shows List                │
│    → Error: Shows ErrorView             │
└─────────────────────────────────────────┘
```

### Understanding Reactive Updates

**Key Concept: @Published is Magic**

When you change a `@Published` property:
```swift
posts = newData  // Assignment happens
```

Behind the scenes:
1. `@Published` wrapper detects change
2. Sends notification to `ObservableObject`
3. `ObservableObject` notifies all observers
4. SwiftUI marks view as "needs update"
5. SwiftUI calls `body` to get new view
6. SwiftUI efficiently updates only what changed

**You never manually refresh the UI!**

### Understanding Async/Await Flow

```swift
func loadPosts() async {
    isLoading = true           // ← Executes immediately
    
    await networkCall()        // ← PAUSES HERE
    //                            UI stays responsive
    //                            Other code runs
    //                            Could be 2 seconds...
    
    isLoading = false          // ← Resumes here after network responds
}
```

**What happens during `await`?**
- Function suspends
- Thread is freed up
- UI remains responsive
- User can scroll, tap, etc.
- When data arrives, function resumes

### Memory Management

**Strong References:**
```swift
@StateObject private var viewModel = PostsViewModel()
```
- View owns ViewModel strongly
- ViewModel lives as long as view lives
- When view disappears → ViewModel deallocates

**Weak References (not in our code, but good to know):**
```swift
weak var delegate: SomeDelegate?
```
- Doesn't prevent deallocation
- Used to avoid retain cycles
- Not needed here (SwiftUI handles it)

### Thread Safety

**@MainActor guarantees:**
- All ViewModel code runs on main thread
- All UI updates happen on main thread
- No crashes from background thread UI updates

**Without @MainActor:**
```swift
// BAD - Could crash!
Task.detached {
    self.posts = newData  // ← Might be on background thread
}
```

**With @MainActor:**
```swift
// GOOD - Always safe
@MainActor
class PostsViewModel {
    @Published var posts = []  // ← Always on main thread
}
```

---

## Key Takeaways

### What You've Learned

1. **MVVM Architecture**
   - Model: Data structure
   - View: UI display
   - ViewModel: Business logic + state

2. **Modern Swift Concurrency**
   - `async/await` for async code
   - `@MainActor` for thread safety
   - `Task { }` to bridge sync/async

3. **SwiftUI Fundamentals**
   - Declarative UI
   - `@StateObject` for ownership
   - `@Published` for reactivity
   - Modifiers for styling

4. **Networking**
   - URLSession for requests
   - Codable for JSON parsing
   - Error handling with enums

5. **Best Practices**
   - Separation of concerns
   - Dependency injection
   - Proper error handling
   - User-friendly error messages

### Common Patterns You'll Use

**Fetching Data:**
```swift
// 1. Set loading
isLoading = true

// 2. Fetch
let data = try await service.fetch()

// 3. Update state
self.data = data
isLoading = false
```

**Error Handling:**
```swift
do {
    let result = try await riskyOperation()
} catch let error as CustomError {
    // Handle specific error
} catch {
    // Handle generic error
}
```

**Conditional UI:**
```swift
if isLoading {
    ProgressView()
} else if let error = errorMessage {
    ErrorView(message: error)
} else {
    ContentView(data: data)
}
```

---

## Next Steps

### Experiment & Learn

Try these modifications to deepen your understanding:

1. **Add Search**
   - Add `@State var searchText = ""`
   - Filter posts by title
   - Use `.searchable(text: $searchText)`

2. **Add Favorites**
   - Track favorite posts
   - Show star icon
   - Filter to show favorites only

3. **Add Caching**
   - Save posts to UserDefaults
   - Load cached data first
   - Update from network in background

4. **Improve Error Handling**
   - Show different messages for different errors
   - Add retry with exponential backoff
   - Add timeout handling

5. **Add Animations**
   - Animate list items appearing
   - Add transitions between screens
   - Animate error/loading states

### Interview Preparation

When discussing this project:

**Explain the "Why":**
- Why MVVM? → Testability, separation
- Why async/await? → Readability, safety
- Why @Published? → Reactive UI

**Discuss Trade-offs:**
- MVVM adds complexity but improves structure
- Singleton is convenient but harder to test
- Codable is easy but less flexible than manual parsing

**Show Improvement Ideas:**
- Pagination for large datasets
- Caching for offline support
- Unit tests for ViewModel
- UI tests for critical flows

### Resources

- [Apple's SwiftUI Tutorials](https://developer.apple.com/tutorials/swiftui)
- [Swift Concurrency](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)
- [MVVM Pattern](https://www.hackingwithswift.com/books/ios-swiftui)

---

## Troubleshooting Guide

### Build Errors

**"Cannot find 'Post' in scope"**
- Ensure Post.swift is in the project
- Check file is in correct target

**"Value of type 'PostsViewModel' has no member 'posts'"**
- Check property names match exactly
- Ensure ViewModel file is included

### Runtime Errors

**App crashes on launch**
- Check console for error message
- Common: Force-unwrapping nil optional
- Common: Missing @StateObject

**No data appears**
- Check network permissions
- Verify URL is correct
- Check console for network errors

**UI doesn't update**
- Ensure @Published on ViewModel properties
- Verify @StateObject on View
- Check ViewModel conforms to ObservableObject

### Best Practices Checklist

- ✅ Properties are `let` unless they need to change
- ✅ Use `@Published` for state that affects UI
- ✅ Use `@MainActor` on ViewModels
- ✅ Handle all error cases
- ✅ Provide user-friendly error messages
- ✅ Use dependency injection for testability
- ✅ Keep views small and focused
- ✅ Extract reusable components

---

**Congratulations!** You've built a complete, production-quality SwiftUI app. You understand how each piece works and how they connect together. This foundation will serve you well in interviews and real-world iOS development.

Good luck with your interview! 🚀
