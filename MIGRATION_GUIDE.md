# UIKit to SwiftUI Migration Guide

A comprehensive guide for migrating UIKit code to SwiftUI, including common patterns, gotchas, and best practices.

---

## Table of Contents
1. [Key Differences](#key-differences)
2. [Common UI Components](#common-ui-components)
3. [Navigation Patterns](#navigation-patterns)
4. [Data Binding](#data-binding)
5. [Table/Collection Views](#tablecollection-views)
6. [Delegates to Closures](#delegates-to-closures)
7. [Incremental Migration](#incremental-migration)
8. [Interview Talking Points](#interview-talking-points)

---

## Key Differences

### Paradigm Shift

| Aspect | UIKit | SwiftUI |
|--------|-------|---------|
| **Approach** | Imperative | Declarative |
| **UI Updates** | Manual | Automatic (reactive) |
| **Layout** | Constraints/Autolayout | Stacks & Modifiers |
| **State** | Properties + didSet | @State, @Binding, etc. |
| **Data Flow** | Delegates, Notifications | Combine, @Published |

### Example: Creating a Button

**UIKit (Imperative):**
```swift
let button = UIButton()
button.setTitle("Tap Me", for: .normal)
button.setTitleColor(.white, for: .normal)
button.backgroundColor = .blue
button.layer.cornerRadius = 8
button.addTarget(self, action: #selector(buttonTapped), for: .touchUpInside)
view.addSubview(button)

// Setup constraints
button.translatesAutoresizingMaskIntoConstraints = false
NSLayoutConstraint.activate([
    button.centerXAnchor.constraint(equalTo: view.centerXAnchor),
    button.centerYAnchor.constraint(equalTo: view.centerYAnchor),
    button.widthAnchor.constraint(equalToConstant: 200),
    button.heightAnchor.constraint(equalToConstant: 50)
])

@objc func buttonTapped() {
    print("Button tapped!")
}
```

**SwiftUI (Declarative):**
```swift
Button("Tap Me") {
    print("Button tapped!")
}
.foregroundColor(.white)
.frame(width: 200, height: 50)
.background(Color.blue)
.cornerRadius(8)
```

**Why SwiftUI is Cleaner:**
- 90% less code
- No target-action pattern
- No manual constraint setup
- Closure-based actions

---

## Common UI Components

### UILabel → Text

**UIKit:**
```swift
let label = UILabel()
label.text = "Hello, World!"
label.font = .systemFont(ofSize: 24, weight: .bold)
label.textColor = .blue
label.textAlignment = .center
label.numberOfLines = 2
```

**SwiftUI:**
```swift
Text("Hello, World!")
    .font(.system(size: 24, weight: .bold))
    .foregroundColor(.blue)
    .multilineTextAlignment(.center)
    .lineLimit(2)
```

### UITextField → TextField

**UIKit:**
```swift
class MyViewController: UIViewController, UITextFieldDelegate {
    let textField = UITextField()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        textField.placeholder = "Enter name"
        textField.borderStyle = .roundedRect
        textField.delegate = self
        textField.addTarget(self, action: #selector(textChanged), for: .editingChanged)
    }
    
    @objc func textChanged() {
        print("Text: \(textField.text ?? "")")
    }
    
    func textFieldShouldReturn(_ textField: UITextField) -> Bool {
        textField.resignFirstResponder()
        return true
    }
}
```

**SwiftUI:**
```swift
struct ContentView: View {
    @State private var name = ""
    
    var body: some View {
        TextField("Enter name", text: $name)
            .textFieldStyle(.roundedBorder)
            .onChange(of: name) { newValue in
                print("Text: \(newValue)")
            }
    }
}
```

**Key Differences:**
- No delegate needed
- Two-way binding with `$name`
- Automatic UI updates
- Much simpler!

### UISwitch → Toggle

**UIKit:**
```swift
let toggle = UISwitch()
toggle.isOn = false
toggle.addTarget(self, action: #selector(toggleChanged), for: .valueChanged)

@objc func toggleChanged(_ sender: UISwitch) {
    print("Toggle is now: \(sender.isOn)")
}
```

**SwiftUI:**
```swift
@State private var isOn = false

Toggle("Enable Feature", isOn: $isOn)
    .onChange(of: isOn) { newValue in
        print("Toggle is now: \(newValue)")
    }
```

### UIImageView → Image

**UIKit:**
```swift
let imageView = UIImageView()
imageView.image = UIImage(named: "photo")
imageView.contentMode = .scaleAspectFit
imageView.clipsToBounds = true
imageView.layer.cornerRadius = 10
```

**SwiftUI:**
```swift
Image("photo")
    .resizable()
    .aspectRatio(contentMode: .fit)
    .cornerRadius(10)
    .clipped()
```

---

## Navigation Patterns

### UINavigationController → NavigationView

**UIKit:**
```swift
// In SceneDelegate or AppDelegate
let homeVC = HomeViewController()
let navController = UINavigationController(rootViewController: homeVC)
window?.rootViewController = navController

// Pushing a new view
let detailVC = DetailViewController()
navigationController?.pushViewController(detailVC, animated: true)

// Setting title
self.title = "Home"
navigationItem.rightBarButtonItem = UIBarButtonItem(
    barButtonSystemItem: .add,
    target: self,
    action: #selector(addTapped)
)
```

**SwiftUI:**
```swift
NavigationView {
    List(items) { item in
        NavigationLink(destination: DetailView(item: item)) {
            Text(item.name)
        }
    }
    .navigationTitle("Home")
    .toolbar {
        ToolbarItem(placement: .navigationBarTrailing) {
            Button(action: addTapped) {
                Image(systemName: "plus")
            }
        }
    }
}

func addTapped() {
    // Handle add action
}
```

### Modal Presentation

**UIKit:**
```swift
let modalVC = ModalViewController()
modalVC.modalPresentationStyle = .pageSheet
present(modalVC, animated: true)

// Dismissing
dismiss(animated: true)
```

**SwiftUI:**
```swift
@State private var showingModal = false

var body: some View {
    Button("Show Modal") {
        showingModal = true
    }
    .sheet(isPresented: $showingModal) {
        ModalView()
    }
}

// In ModalView, dismiss with:
@Environment(\.dismiss) var dismiss

Button("Close") {
    dismiss()
}
```

---

## Data Binding

### Property Updates → @State

**UIKit:**
```swift
class CounterViewController: UIViewController {
    let countLabel = UILabel()
    var count = 0 {
        didSet {
            countLabel.text = "Count: \(count)"
        }
    }
    
    @objc func incrementTapped() {
        count += 1
    }
}
```

**SwiftUI:**
```swift
struct CounterView: View {
    @State private var count = 0
    
    var body: some View {
        VStack {
            Text("Count: \(count)")
            
            Button("Increment") {
                count += 1
            }
        }
    }
}
```

**Key Point:** SwiftUI automatically updates UI when `@State` changes!

### Passing Data → @Binding

**UIKit:**
```swift
// Parent
class ParentViewController: UIViewController {
    var username = ""
    
    func showEditor() {
        let editor = EditorViewController()
        editor.username = username
        editor.delegate = self
        present(editor, animated: true)
    }
}

extension ParentViewController: EditorDelegate {
    func didUpdateUsername(_ newUsername: String) {
        username = newUsername
    }
}

// Child
protocol EditorDelegate: AnyObject {
    func didUpdateUsername(_ newUsername: String)
}

class EditorViewController: UIViewController {
    weak var delegate: EditorDelegate?
    var username = ""
    
    @objc func saveTapped() {
        delegate?.didUpdateUsername(username)
        dismiss(animated: true)
    }
}
```

**SwiftUI:**
```swift
// Parent
struct ParentView: View {
    @State private var username = ""
    @State private var showingEditor = false
    
    var body: some View {
        VStack {
            Text("Username: \(username)")
            
            Button("Edit") {
                showingEditor = true
            }
        }
        .sheet(isPresented: $showingEditor) {
            EditorView(username: $username)
        }
    }
}

// Child
struct EditorView: View {
    @Binding var username: String
    @Environment(\.dismiss) var dismiss
    
    var body: some View {
        TextField("Username", text: $username)
        
        Button("Save") {
            dismiss()
        }
    }
}
```

**Much simpler!** No delegate protocol needed.

---

## Table/Collection Views

### UITableView → List

**UIKit:**
```swift
class ItemsViewController: UIViewController {
    let tableView = UITableView()
    var items = ["Item 1", "Item 2", "Item 3"]
    
    override func viewDidLoad() {
        super.viewDidLoad()
        tableView.dataSource = self
        tableView.delegate = self
        tableView.register(UITableViewCell.self, forCellReuseIdentifier: "cell")
    }
}

extension ItemsViewController: UITableViewDataSource {
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return items.count
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(withIdentifier: "cell", for: indexPath)
        cell.textLabel?.text = items[indexPath.row]
        return cell
    }
}

extension ItemsViewController: UITableViewDelegate {
    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        print("Selected: \(items[indexPath.row])")
        tableView.deselectRow(at: indexPath, animated: true)
    }
}
```

**SwiftUI:**
```swift
struct ItemsView: View {
    let items = ["Item 1", "Item 2", "Item 3"]
    
    var body: some View {
        List(items, id: \.self) { item in
            Text(item)
                .onTapGesture {
                    print("Selected: \(item)")
                }
        }
    }
}
```

### Custom Cells

**UIKit:**
```swift
class CustomCell: UITableViewCell {
    let titleLabel = UILabel()
    let subtitleLabel = UILabel()
    
    override init(style: UITableViewCell.CellStyle, reuseIdentifier: String?) {
        super.init(style: style, reuseIdentifier: reuseIdentifier)
        setupUI()
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    func setupUI() {
        contentView.addSubview(titleLabel)
        contentView.addSubview(subtitleLabel)
        
        titleLabel.translatesAutoresizingMaskIntoConstraints = false
        subtitleLabel.translatesAutoresizingMaskIntoConstraints = false
        
        NSLayoutConstraint.activate([
            titleLabel.topAnchor.constraint(equalTo: contentView.topAnchor, constant: 8),
            titleLabel.leadingAnchor.constraint(equalTo: contentView.leadingAnchor, constant: 16),
            titleLabel.trailingAnchor.constraint(equalTo: contentView.trailingAnchor, constant: -16),
            
            subtitleLabel.topAnchor.constraint(equalTo: titleLabel.bottomAnchor, constant: 4),
            subtitleLabel.leadingAnchor.constraint(equalTo: titleLabel.leadingAnchor),
            subtitleLabel.trailingAnchor.constraint(equalTo: titleLabel.trailingAnchor),
            subtitleLabel.bottomAnchor.constraint(equalTo: contentView.bottomAnchor, constant: -8)
        ])
        
        titleLabel.font = .boldSystemFont(ofSize: 16)
        subtitleLabel.font = .systemFont(ofSize: 14)
        subtitleLabel.textColor = .gray
    }
    
    func configure(title: String, subtitle: String) {
        titleLabel.text = title
        subtitleLabel.text = subtitle
    }
}

// Usage
tableView.register(CustomCell.self, forCellReuseIdentifier: "customCell")

func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    let cell = tableView.dequeueReusableCell(withIdentifier: "customCell", for: indexPath) as! CustomCell
    cell.configure(title: "Title", subtitle: "Subtitle")
    return cell
}
```

**SwiftUI:**
```swift
struct CustomRowView: View {
    let title: String
    let subtitle: String
    
    var body: some View {
        VStack(alignment: .leading, spacing: 4) {
            Text(title)
                .font(.system(size: 16, weight: .bold))
            
            Text(subtitle)
                .font(.system(size: 14))
                .foregroundColor(.gray)
        }
        .padding(.vertical, 8)
    }
}

// Usage
List(items) { item in
    CustomRowView(title: item.title, subtitle: item.subtitle)
}
```

**70% less code in SwiftUI!**

---

## Delegates to Closures

### Delegate Pattern

**UIKit:**
```swift
protocol DataFetcherDelegate: AnyObject {
    func dataFetcher(_ fetcher: DataFetcher, didFetchData data: [String])
    func dataFetcher(_ fetcher: DataFetcher, didFailWithError error: Error)
}

class DataFetcher {
    weak var delegate: DataFetcherDelegate?
    
    func fetchData() {
        // Simulate fetch
        DispatchQueue.main.asyncAfter(deadline: .now() + 2) {
            let data = ["Item 1", "Item 2"]
            self.delegate?.dataFetcher(self, didFetchData: data)
        }
    }
}

// Usage
class ViewController: UIViewController, DataFetcherDelegate {
    let fetcher = DataFetcher()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        fetcher.delegate = self
        fetcher.fetchData()
    }
    
    func dataFetcher(_ fetcher: DataFetcher, didFetchData data: [String]) {
        print("Got data: \(data)")
    }
    
    func dataFetcher(_ fetcher: DataFetcher, didFailWithError error: Error) {
        print("Error: \(error)")
    }
}
```

**SwiftUI (Combine + Async/Await):**
```swift
class DataFetcher: ObservableObject {
    @Published var data: [String] = []
    @Published var error: Error?
    
    func fetchData() async {
        do {
            // Simulate fetch
            try await Task.sleep(nanoseconds: 2_000_000_000)
            data = ["Item 1", "Item 2"]
        } catch {
            self.error = error
        }
    }
}

// Usage
struct ContentView: View {
    @StateObject private var fetcher = DataFetcher()
    
    var body: some View {
        List(fetcher.data, id: \.self) { item in
            Text(item)
        }
        .task {
            await fetcher.fetchData()
        }
    }
}
```

**No delegate protocol needed!** Just observe @Published properties.

---

## Incremental Migration

You don't have to rewrite everything at once. Use **UIHostingController** and **UIViewRepresentable**.

### Embedding SwiftUI in UIKit

**Use UIHostingController:**
```swift
// UIKit View Controller
class MainViewController: UIViewController {
    
    func showSwiftUIView() {
        let swiftUIView = MySwiftUIView()
        let hostingController = UIHostingController(rootView: swiftUIView)
        
        // Present as modal
        present(hostingController, animated: true)
        
        // OR push onto navigation stack
        navigationController?.pushViewController(hostingController, animated: true)
        
        // OR embed as child
        addChild(hostingController)
        view.addSubview(hostingController.view)
        hostingController.didMove(toParent: self)
        
        // Setup constraints for embedded view
        hostingController.view.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            hostingController.view.topAnchor.constraint(equalTo: view.topAnchor),
            hostingController.view.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            hostingController.view.trailingAnchor.constraint(equalTo: view.trailingAnchor),
            hostingController.view.bottomAnchor.constraint(equalTo: view.bottomAnchor)
        ])
    }
}
```

### Embedding UIKit in SwiftUI

**Use UIViewRepresentable:**
```swift
struct MapViewRepresentable: UIViewRepresentable {
    @Binding var region: MKCoordinateRegion
    
    func makeUIView(context: Context) -> MKMapView {
        let mapView = MKMapView()
        mapView.delegate = context.coordinator
        return mapView
    }
    
    func updateUIView(_ uiView: MKMapView, context: Context) {
        uiView.setRegion(region, animated: true)
    }
    
    func makeCoordinator() -> Coordinator {
        Coordinator(self)
    }
    
    class Coordinator: NSObject, MKMapViewDelegate {
        var parent: MapViewRepresentable
        
        init(_ parent: MapViewRepresentable) {
            self.parent = parent
        }
        
        func mapView(_ mapView: MKMapView, regionDidChangeAnimated animated: Bool) {
            parent.region = mapView.region
        }
    }
}

// Usage in SwiftUI
struct ContentView: View {
    @State private var region = MKCoordinateRegion(
        center: CLLocationCoordinate2D(latitude: 37.7749, longitude: -122.4194),
        span: MKCoordinateSpan(latitudeDelta: 0.1, longitudeDelta: 0.1)
    )
    
    var body: some View {
        MapViewRepresentable(region: $region)
    }
}
```

### Migration Strategy

**1. Start with New Features**
- Write new screens in SwiftUI
- Keep existing UIKit code unchanged

**2. Convert Simple Views First**
- Static content views
- Settings screens
- About pages

**3. Migrate Complex Views Later**
- Table views with complex cells
- Custom animations
- Heavy UIKit dependencies

**4. Keep Core UIKit (for now)**
- Navigation structure
- Tab bar controller
- Complex custom controls

**Example: Gradual Migration**
```swift
// App Structure (UIKit base)
class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?
    
    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        guard let windowScene = (scene as? UIWindowScene) else { return }
        
        window = UIWindow(windowScene: windowScene)
        
        // UIKit tab bar
        let tabBar = UITabBarController()
        
        // Tab 1: Pure SwiftUI
        let homeView = HomeView()
        let homeVC = UIHostingController(rootView: homeView)
        homeVC.tabBarItem = UITabBarItem(title: "Home", image: UIImage(systemName: "house"), tag: 0)
        
        // Tab 2: Still UIKit (legacy code)
        let settingsVC = SettingsViewController()
        settingsVC.tabBarItem = UITabBarItem(title: "Settings", image: UIImage(systemName: "gear"), tag: 1)
        
        tabBar.viewControllers = [homeVC, settingsVC]
        window?.rootViewController = tabBar
        window?.makeKeyAndVisible()
    }
}
```

---

## Interview Talking Points

### When Asked: "UIKit vs SwiftUI?"

**Pros of SwiftUI:**
- Less code (60-70% reduction)
- Automatic UI updates (reactive)
- Cross-platform (iOS, macOS, watchOS)
- Modern, declarative syntax
- Built-in dark mode support
- Easier animations

**Cons of SwiftUI:**
- iOS 13+ only (not for older devices)
- Less control in some cases
- Smaller community (fewer Stack Overflow answers)
- Some UIKit features not available yet
- Debugging can be harder

**When to Use UIKit:**
- Supporting iOS 12 and below
- Complex custom UI that needs fine control
- Heavy use of UIKit-only features
- Large existing codebase

**When to Use SwiftUI:**
- New apps (iOS 13+)
- Simple to moderate complexity
- Rapid prototyping
- Cross-platform apps

### Common Interview Questions

**Q: How do you handle two-way data binding?**
A: Use `@Binding` in child views and `$` syntax to pass binding from parent.

**Q: What's the equivalent of viewDidLoad?**
A: Use `.onAppear()` modifier or `.task()` for async work.

**Q: How do you manage complex state?**
A: Use `@StateObject` for owned objects, `@ObservedObject` for injected objects, `@EnvironmentObject` for global state.

**Q: Can you use UIKit and SwiftUI together?**
A: Yes! Use `UIHostingController` to embed SwiftUI in UIKit, and `UIViewRepresentable`/`UIViewControllerRepresentable` to embed UIKit in SwiftUI.

**Q: What's the learning curve?**
A: SwiftUI is easier for beginners (simpler syntax) but requires understanding of reactive programming. UIKit has more resources and examples available.

---

## Quick Reference Cheat Sheet

| UIKit Component | SwiftUI Equivalent |
|----------------|-------------------|
| UIView | View |
| UILabel | Text |
| UIImageView | Image |
| UIButton | Button |
| UITextField | TextField |
| UITextView | TextEditor |
| UISwitch | Toggle |
| UISlider | Slider |
| UIProgressView | ProgressView |
| UIActivityIndicatorView | ProgressView() |
| UITableView | List |
| UICollectionView | LazyVGrid/LazyHGrid |
| UINavigationController | NavigationView |
| UITabBarController | TabView |
| UIStackView | VStack/HStack/ZStack |
| UIScrollView | ScrollView |
| UIAlertController | .alert() modifier |

---

## Next Steps

### Practice Migration

Try converting this UIKit view controller to SwiftUI:

```swift
class ProfileViewController: UIViewController {
    let nameLabel = UILabel()
    let emailLabel = UILabel()
    let profileImageView = UIImageView()
    let editButton = UIButton()
    
    var user: User? {
        didSet {
            updateUI()
        }
    }
    
    override func viewDidLoad() {
        super.viewDidLoad()
        setupUI()
    }
    
    func setupUI() {
        // Layout code...
    }
    
    func updateUI() {
        guard let user = user else { return }
        nameLabel.text = user.name
        emailLabel.text = user.email
        profileImageView.image = UIImage(named: user.imageName)
    }
    
    @objc func editTapped() {
        // Show edit screen
    }
}
```

**Challenge:** Convert this to SwiftUI with proper state management!

**Solution on next page...**

---

## Practice Solution

```swift
struct ProfileView: View {
    let user: User
    @State private var showingEditSheet = false
    
    var body: some View {
        VStack(spacing: 20) {
            Image(user.imageName)
                .resizable()
                .frame(width: 100, height: 100)
                .clipShape(Circle())
            
            Text(user.name)
                .font(.title)
                .fontWeight(.bold)
            
            Text(user.email)
                .font(.subheadline)
                .foregroundColor(.secondary)
            
            Button("Edit Profile") {
                showingEditSheet = true
            }
            .buttonStyle(.borderedProminent)
        }
        .padding()
        .sheet(isPresented: $showingEditSheet) {
            EditProfileView(user: user)
        }
    }
}
```

**80% less code, automatic updates, and cleaner!**

---

## Resources

- [Apple's SwiftUI Tutorials](https://developer.apple.com/tutorials/swiftui)
- [Hacking with SwiftUI](https://www.hackingwithswift.com/quick-start/swiftui)
- [SwiftUI Lab](https://swiftui-lab.com/)
- [Migration Guide](https://developer.apple.com/documentation/swiftui/migrating-from-uikit-to-swiftui)
