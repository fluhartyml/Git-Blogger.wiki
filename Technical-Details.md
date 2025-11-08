# Technical Details

This document provides in-depth technical information about Git-Blogger's architecture, implementation, and design decisions.

## Table of Contents

1. [Technology Stack](#technology-stack)
2. [Architecture](#architecture)
3. [Data Models](#data-models)
4. [Git Integration](#git-integration)
5. [Markdown Processing](#markdown-processing)
6. [File System Operations](#file-system-operations)
7. [Performance Optimizations](#performance-optimizations)
8. [Security Considerations](#security-considerations)
9. [Platform Integration](#platform-integration)
10. [Future Technical Roadmap](#future-technical-roadmap)

## Technology Stack

### Languages and Frameworks

- **Swift 5.9+**: Primary programming language
- **SwiftUI**: User interface framework
- **Combine**: Reactive programming framework
- **Foundation**: Core system services

### Key Dependencies

#### Core Frameworks

- **AppKit**: macOS-specific UI components
- **UniformTypeIdentifiers**: File type handling
- **CoreData**: Optional local database (for caching)
- **Network**: Networking operations

#### Third-Party Libraries

- **Down/Ink**: Markdown parsing and rendering
- **Highlightr**: Syntax highlighting
- **KeychainAccess**: Secure credential storage
- **SwiftFormat**: Code formatting (development)
- **SwiftLint**: Code linting (development)

### Build System

- **Xcode 14+**: IDE and build system
- **Swift Package Manager**: Dependency management
- **xcodebuild**: Command-line build tool

### Minimum Requirements

- **macOS**: 11.0 (Big Sur) or later
- **Swift Runtime**: Included with macOS
- **Git**: 2.30 or later (bundled or system)
- **Disk Space**: 50MB for app, variable for repositories

## Architecture

### Design Pattern: MVVM

Git-Blogger follows Model-View-ViewModel architecture:

```
┌─────────────────────────────────────────┐
│              View Layer                 │
│        (SwiftUI Views)                  │
│  - Declarative UI                       │
│  - Reactive to state changes            │
└────────────┬────────────────────────────┘
             │ Bindings (@Published)
             │
┌────────────▼────────────────────────────┐
│          ViewModel Layer                │
│        (Business Logic)                 │
│  - State management                     │
│  - User action handling                 │
│  - Data transformation                  │
└────────────┬────────────────────────────┘
             │ Method calls
             │
┌────────────▼────────────────────────────┐
│           Service Layer                 │
│        (Core Operations)                │
│  - Git operations                       │
│  - File I/O                             │
│  - Markdown processing                  │
└────────────┬────────────────────────────┘
             │
┌────────────▼────────────────────────────┐
│           Model Layer                   │
│          (Data Models)                  │
│  - Post, Repository, Commit             │
│  - Codable structs                      │
└─────────────────────────────────────────┘
```

### Component Overview

#### View Layer

**Purpose**: User interface and interaction

**Key Components**:
- `MainWindowView`: Primary application window
- `EditorView`: Markdown editor with syntax highlighting
- `PreviewView`: Live markdown preview
- `SidebarView`: Post list and navigation
- `RepositoryView`: Repository management
- `SettingsView`: Application preferences

**Characteristics**:
- Declarative SwiftUI code
- No business logic
- Reactive to ViewModel state
- Reusable components

#### ViewModel Layer

**Purpose**: Business logic and state management

**Key Components**:
- `PostViewModel`: Post editing logic
- `RepositoryViewModel`: Repository state
- `EditorViewModel`: Editor state and operations
- `GitViewModel`: Git operation coordination

**Characteristics**:
- Conforms to `ObservableObject`
- Publishes state via `@Published` properties
- Coordinates between View and Service layers
- Platform-independent logic

#### Service Layer

**Purpose**: Core functionality and external interactions

**Key Components**:
- `GitService`: Git command execution
- `MarkdownService`: Markdown parsing/rendering
- `FileService`: File system operations
- `MetadataService`: Front matter parsing
- `SearchService`: Full-text search

**Characteristics**:
- Stateless operations
- Throws errors for fault handling
- Testable in isolation
- Reusable across ViewModels

#### Model Layer

**Purpose**: Data structures and types

**Key Models**:
- `Post`: Blog post representation
- `Repository`: Git repository
- `GitCommit`: Commit information
- `BlogMetadata`: Front matter data
- `GitBranch`: Branch information

**Characteristics**:
- Pure Swift structs/classes
- Conform to `Codable` for serialization
- Value types preferred (structs)
- No business logic

### Data Flow

#### Read Operation Flow

```
User taps post in list
    ↓
SidebarView receives tap
    ↓
SidebarView calls ViewModel.selectPost()
    ↓
ViewModel calls FileService.read()
    ↓
FileService reads file from disk
    ↓
FileService returns String content
    ↓
ViewModel calls MarkdownService.parse()
    ↓
MarkdownService returns structured data
    ↓
ViewModel updates @Published properties
    ↓
SwiftUI automatically re-renders views
    ↓
User sees post in editor
```

#### Write Operation Flow

```
User edits text in EditorView
    ↓
EditorView updates @Binding
    ↓
ViewModel observes change
    ↓
ViewModel marks post as dirty
    ↓
User saves (⌘S)
    ↓
ViewModel calls FileService.write()
    ↓
FileService writes to disk
    ↓
ViewModel updates modification date
    ↓
Status bar reflects saved state
```

### Dependency Injection

Services are injected via SwiftUI Environment:

```swift
@main
struct GitBloggerApp: App {
    // Create services
    let gitService = GitService()
    let fileService = FileService()
    let markdownService = MarkdownService()

    var body: some Scene {
        WindowGroup {
            MainWindowView()
                .environmentObject(gitService)
                .environmentObject(fileService)
                .environmentObject(markdownService)
        }
    }
}

// Views access via @EnvironmentObject
struct EditorView: View {
    @EnvironmentObject var markdownService: MarkdownService

    var body: some View {
        // Use markdownService
    }
}
```

**Benefits**:
- Loose coupling
- Easy testing (inject mocks)
- Service sharing across views
- Clean initialization

## Data Models

### Post Model

```swift
struct Post: Identifiable, Codable, Equatable {
    // MARK: - Identity
    let id: UUID

    // MARK: - Content
    var title: String
    var content: String
    var metadata: BlogMetadata

    // MARK: - File Information
    var filePath: URL
    var fileName: String

    // MARK: - Timestamps
    var createdDate: Date
    var modifiedDate: Date
    var publishedDate: Date?

    // MARK: - Status
    var isDraft: Bool
    var isPublished: Bool

    // MARK: - Computed Properties
    var wordCount: Int {
        content.split(separator: " ").count
    }

    var readingTime: TimeInterval {
        Double(wordCount) / 200.0 * 60.0 // 200 words/min
    }

    var slug: String {
        title.lowercased()
            .replacingOccurrences(of: " ", with: "-")
            .components(separatedBy: CharacterSet.alphanumerics.inverted)
            .filter { !$0.isEmpty }
            .joined(separator: "-")
    }
}
```

### BlogMetadata Model

Front matter representation:

```swift
struct BlogMetadata: Codable, Equatable {
    var title: String?
    var date: Date?
    var author: String?
    var categories: [String]
    var tags: [String]
    var slug: String?
    var draft: Bool?
    var description: String?
    var image: String?

    // Custom fields
    var customFields: [String: String]

    enum CodingKeys: String, CodingKey {
        case title, date, author, categories, tags
        case slug, draft, description, image
    }

    // Support multiple formats
    static func parse(from string: String, format: FrontMatterFormat) throws -> BlogMetadata {
        switch format {
        case .yaml:
            return try parseYAML(string)
        case .toml:
            return try parseTOML(string)
        case .json:
            return try parseJSON(string)
        }
    }
}
```

### Repository Model

```swift
class Repository: ObservableObject, Identifiable {
    let id: UUID
    let url: URL

    @Published var name: String
    @Published var posts: [Post]
    @Published var branches: [GitBranch]
    @Published var currentBranch: GitBranch
    @Published var status: RepositoryStatus

    init(url: URL) {
        self.id = UUID()
        self.url = url
        self.name = url.lastPathComponent
        self.posts = []
        self.branches = []
        self.currentBranch = GitBranch(name: "main")
        self.status = .clean
    }

    func refresh() async throws {
        posts = try await scanForPosts()
        branches = try await fetchBranches()
        status = try await getStatus()
    }
}
```

### Git Models

```swift
struct GitCommit: Identifiable, Codable {
    let id: String // SHA hash
    let message: String
    let author: GitAuthor
    let date: Date
    let files: [GitFile]
}

struct GitAuthor: Codable {
    let name: String
    let email: String
}

struct GitBranch: Identifiable, Codable {
    let id: UUID
    let name: String
    let isRemote: Bool
    let upstream: String?
}

struct GitFile: Codable {
    let path: String
    let status: GitFileStatus
}

enum GitFileStatus: String, Codable {
    case added = "A"
    case modified = "M"
    case deleted = "D"
    case renamed = "R"
    case copied = "C"
    case untracked = "?"
}
```

## Git Integration

### Git Command Execution

Git-Blogger executes git commands via shell:

```swift
class GitService {
    private let repositoryURL: URL

    func executeGitCommand(_ arguments: String...) throws -> String {
        let process = Process()
        process.executableURL = URL(fileURLWithPath: "/usr/bin/git")
        process.arguments = arguments
        process.currentDirectoryURL = repositoryURL

        let pipe = Pipe()
        process.standardOutput = pipe
        process.standardError = pipe

        try process.run()
        process.waitUntilExit()

        let data = pipe.fileHandleForReading.readDataToEndOfFile()
        let output = String(data: data, encoding: .utf8) ?? ""

        guard process.terminationStatus == 0 else {
            throw GitError.commandFailed(output)
        }

        return output
    }
}
```

### Common Git Operations

#### Commit

```swift
func commit(message: String, files: [URL]) throws {
    // Stage files
    for file in files {
        try executeGitCommand("add", file.path)
    }

    // Create commit
    try executeGitCommand("commit", "-m", message)
}
```

#### Push

```swift
func push(remote: String = "origin", branch: String) throws {
    try executeGitCommand("push", remote, branch)
}
```

#### Pull

```swift
func pull(remote: String = "origin", branch: String) throws {
    try executeGitCommand("pull", remote, branch)
}
```

#### Branch Operations

```swift
func createBranch(name: String) throws {
    try executeGitCommand("branch", name)
}

func switchBranch(name: String) throws {
    try executeGitCommand("checkout", name)
}

func mergeBranch(name: String) throws {
    try executeGitCommand("merge", name)
}
```

#### Status

```swift
func status() throws -> [GitFile] {
    let output = try executeGitCommand("status", "--porcelain")
    return parseStatusOutput(output)
}

private func parseStatusOutput(_ output: String) -> [GitFile] {
    output.split(separator: "\n").compactMap { line in
        guard line.count > 3 else { return nil }
        let statusCode = String(line.prefix(2)).trimmingCharacters(in: .whitespaces)
        let path = String(line.dropFirst(3))

        let status: GitFileStatus
        switch statusCode {
        case "A", "AM": status = .added
        case "M", "MM": status = .modified
        case "D": status = .deleted
        case "R": status = .renamed
        case "??": status = .untracked
        default: return nil
        }

        return GitFile(path: path, status: status)
    }
}
```

#### Log

```swift
func log(limit: Int = 50) throws -> [GitCommit] {
    let format = "%H%n%an%n%ae%n%at%n%s%n%b%n---END---"
    let output = try executeGitCommand("log", "--format=\(format)", "-n", "\(limit)")
    return parseLogOutput(output)
}
```

### Authentication

#### HTTPS

Credentials stored in macOS Keychain:

```swift
func setCredentials(username: String, password: String, for url: URL) throws {
    let query: [String: Any] = [
        kSecClass as String: kSecClassInternetPassword,
        kSecAttrServer as String: url.host ?? "",
        kSecAttrAccount as String: username,
        kSecValueData as String: password.data(using: .utf8)!
    ]

    SecItemDelete(query as CFDictionary)
    let status = SecItemAdd(query as CFDictionary, nil)

    guard status == errSecSuccess else {
        throw GitError.authenticationFailed
    }
}
```

#### SSH

Uses system SSH configuration:

```swift
func setupSSH() throws {
    let sshPath = FileManager.default.homeDirectoryForCurrentUser
        .appendingPathComponent(".ssh")

    // Check for SSH keys
    let keyPaths = [
        sshPath.appendingPathComponent("id_ed25519"),
        sshPath.appendingPathComponent("id_rsa")
    ]

    guard keyPaths.contains(where: { FileManager.default.fileExists(atPath: $0.path) }) else {
        throw GitError.sshKeyNotFound
    }

    // SSH key handling is delegated to system git/ssh
}
```

## Markdown Processing

### Parser

Git-Blogger uses a custom markdown parser built on CommonMark:

```swift
class MarkdownService {
    func parse(_ markdown: String) -> AttributedString {
        let parser = MarkdownParser()
        let ast = parser.parse(markdown)
        return AttributedStringRenderer().render(ast)
    }

    func render(_ markdown: String) -> String {
        let parser = MarkdownParser()
        let ast = parser.parse(markdown)
        return HTMLRenderer().render(ast)
    }
}
```

### Syntax Highlighting

Code blocks are highlighted using Highlightr:

```swift
class SyntaxHighlighter {
    private let highlightr = Highlightr()

    func highlight(code: String, language: String) -> AttributedString {
        highlightr.setTheme(to: "xcode")

        guard let highlighted = highlightr.highlight(code, as: language) else {
            return AttributedString(code)
        }

        return AttributedString(highlighted)
    }
}
```

### Front Matter Extraction

```swift
class MetadataService {
    func extractFrontMatter(from content: String) -> (metadata: BlogMetadata?, body: String) {
        let pattern = #"^---\n(.*?)\n---\n(.*)$"#

        guard let regex = try? NSRegularExpression(pattern: pattern, options: [.dotMatchesLineSeparators]),
              let match = regex.firstMatch(in: content, range: NSRange(content.startIndex..., in: content)),
              let frontMatterRange = Range(match.range(at: 1), in: content),
              let bodyRange = Range(match.range(at: 2), in: content) else {
            return (nil, content)
        }

        let frontMatter = String(content[frontMatterRange])
        let body = String(content[bodyRange])

        let metadata = try? parseYAML(frontMatter)
        return (metadata, body)
    }

    private func parseYAML(_ yaml: String) throws -> BlogMetadata {
        // YAML parsing implementation
        // Uses Yams library or custom parser
    }
}
```

### Live Preview

Real-time rendering with debouncing:

```swift
class EditorViewModel: ObservableObject {
    @Published var content: String = ""
    @Published var preview: String = ""

    private var cancellables = Set<AnyCancellable>()
    private let markdownService: MarkdownService

    init(markdownService: MarkdownService) {
        self.markdownService = markdownService

        // Debounce content changes
        $content
            .debounce(for: .milliseconds(300), scheduler: DispatchQueue.main)
            .sink { [weak self] newContent in
                self?.updatePreview(newContent)
            }
            .store(in: &cancellables)
    }

    private func updatePreview(_ content: String) {
        preview = markdownService.render(content)
    }
}
```

## File System Operations

### File Watching

Monitor file changes using `FileManager`:

```swift
class FileWatcher {
    private var fileDescriptor: CInt = -1
    private var source: DispatchSourceFileSystemObject?

    func watch(url: URL, handler: @escaping () -> Void) {
        let fd = open(url.path, O_EVTONLY)
        guard fd >= 0 else { return }

        fileDescriptor = fd

        source = DispatchSource.makeFileSystemObjectSource(
            fileDescriptor: fd,
            eventMask: [.write, .delete, .rename],
            queue: DispatchQueue.global()
        )

        source?.setEventHandler {
            handler()
        }

        source?.resume()
    }

    func stopWatching() {
        source?.cancel()
        if fileDescriptor >= 0 {
            close(fileDescriptor)
        }
    }
}
```

### Auto-Save

Periodic saves with dirty tracking:

```swift
class AutoSaveManager {
    private var timer: Timer?
    private let interval: TimeInterval = 30 // seconds

    func start(saveClosure: @escaping () -> Void) {
        timer = Timer.scheduledTimer(withTimeInterval: interval, repeats: true) { _ in
            saveClosure()
        }
    }

    func stop() {
        timer?.invalidate()
        timer = nil
    }
}
```

### Atomic Writes

Safe file writing to prevent corruption:

```swift
func atomicWrite(content: String, to url: URL) throws {
    let tempURL = url.deletingLastPathComponent()
        .appendingPathComponent(UUID().uuidString)

    try content.write(to: tempURL, atomically: true, encoding: .utf8)

    do {
        // Replace original file
        _ = try FileManager.default.replaceItemAt(url, withItemAt: tempURL)
    } catch {
        // Clean up temp file on failure
        try? FileManager.default.removeItem(at: tempURL)
        throw error
    }
}
```

## Performance Optimizations

### Lazy Loading

Posts loaded on-demand:

```swift
class RepositoryViewModel: ObservableObject {
    @Published var visiblePosts: [Post] = []
    private var allPostURLs: [URL] = []

    func loadInitialPosts() {
        // Scan for post files (fast)
        allPostURLs = scanForPostFiles()

        // Load only first 50 posts
        visiblePosts = loadPosts(urls: Array(allPostURLs.prefix(50)))
    }

    func loadMorePosts() {
        let startIndex = visiblePosts.count
        let endIndex = min(startIndex + 50, allPostURLs.count)
        let nextBatch = loadPosts(urls: Array(allPostURLs[startIndex..<endIndex]))
        visiblePosts.append(contentsOf: nextBatch)
    }
}
```

### Caching

Markdown rendering cached:

```swift
class MarkdownCache {
    private var cache: [String: String] = [:]
    private let maxSize = 100

    func render(_ markdown: String, using service: MarkdownService) -> String {
        let hash = markdown.hashValue.description

        if let cached = cache[hash] {
            return cached
        }

        let rendered = service.render(markdown)

        // Evict oldest if cache full
        if cache.count >= maxSize {
            cache.removeValue(forKey: cache.keys.first!)
        }

        cache[hash] = rendered
        return rendered
    }
}
```

### Background Processing

Heavy operations on background queue:

```swift
class PostProcessor {
    private let queue = DispatchQueue(label: "com.fluharty.git-blogger.processing",
                                      qos: .userInitiated)

    func processPost(_ post: Post, completion: @escaping (Post) -> Void) {
        queue.async {
            var processed = post

            // Expensive operations
            processed.wordCount = self.calculateWordCount(post.content)
            processed.readingTime = self.calculateReadingTime(post.content)
            processed.links = self.extractLinks(post.content)

            DispatchQueue.main.async {
                completion(processed)
            }
        }
    }
}
```

### Memory Management

Weak references to prevent retain cycles:

```swift
class PostViewModel: ObservableObject {
    @Published var post: Post
    private weak var repository: Repository?  // Weak to avoid cycle

    private var cancellables = Set<AnyCancellable>()

    func observeChanges() {
        repository?.objectWillChange
            .sink { [weak self] _ in
                self?.refresh()
            }
            .store(in: &cancellables)
    }
}
```

## Security Considerations

### Credential Storage

Sensitive data stored in Keychain:

```swift
class SecureStorage {
    func store(password: String, for account: String) throws {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: account,
            kSecValueData as String: password.data(using: .utf8)!,
            kSecAttrAccessible as String: kSecAttrAccessibleWhenUnlocked
        ]

        let status = SecItemAdd(query as CFDictionary, nil)
        guard status == errSecSuccess else {
            throw StorageError.saveFailed
        }
    }

    func retrieve(for account: String) throws -> String {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: account,
            kSecReturnData as String: true
        ]

        var result: AnyObject?
        let status = SecItemCopyMatching(query as CFDictionary, &result)

        guard status == errSecSuccess,
              let data = result as? Data,
              let password = String(data: data, encoding: .utf8) else {
            throw StorageError.notFound
        }

        return password
    }
}
```

### Sandboxing

App is sandboxed for security:

```xml
<key>com.apple.security.app-sandbox</key>
<true/>
<key>com.apple.security.files.user-selected.read-write</key>
<true/>
<key>com.apple.security.network.client</key>
<true/>
```

### Input Validation

All user input validated:

```swift
func validateCommitMessage(_ message: String) throws {
    guard !message.isEmpty else {
        throw ValidationError.emptyMessage
    }

    guard message.count <= 1000 else {
        throw ValidationError.messageTooLong
    }

    // Prevent command injection
    let forbidden = [";", "|", "&", "`", "$"]
    guard !forbidden.contains(where: message.contains) else {
        throw ValidationError.invalidCharacters
    }
}
```

## Platform Integration

### macOS Features

#### Touch Bar Support

```swift
extension NSApplication {
    func setupTouchBar() {
        NSTouchBar.isAutomaticCustomizeTouchBarMenuItemEnabled = true
    }
}

extension EditorView {
    var touchBar: NSTouchBar? {
        let bar = NSTouchBar()
        bar.defaultItemIdentifiers = [.bold, .italic, .code]
        bar.customizationIdentifier = .editorBar
        return bar
    }
}
```

#### Spotlight Integration

Index posts for Spotlight search:

```swift
import CoreSpotlight

class SpotlightIndexer {
    func indexPost(_ post: Post) {
        let attributes = CSSearchableItemAttributeSet(itemContentType: kUTTypeText as String)
        attributes.title = post.title
        attributes.contentDescription = post.metadata.description
        attributes.keywords = post.metadata.tags

        let item = CSSearchableItem(
            uniqueIdentifier: post.id.uuidString,
            domainIdentifier: "com.fluharty.git-blogger.post",
            attributeSet: attributes
        )

        CSSearchableIndex.default().indexSearchableItems([item]) { error in
            if let error = error {
                print("Indexing error: \(error)")
            }
        }
    }
}
```

#### Quick Look Support

```swift
class QuickLookPreviewProvider: QLPreviewProvider {
    override func providePreview(for request: QLFilePreviewRequest) async throws -> QLPreviewReply {
        let content = try String(contentsOf: request.fileURL)
        let html = MarkdownService().render(content)

        return QLPreviewReply(dataOfContentType: .html, contentSize: .zero) { reply in
            reply.write(html.data(using: .utf8)!)
            return nil
        }
    }
}
```

## Future Technical Roadmap

### Planned Improvements

1. **LibGit2 Integration**: Replace shell git with native library
2. **Incremental Parsing**: Parse only changed portions of documents
3. **Plugin System**: Allow third-party extensions
4. **WebAssembly Preview**: Faster preview rendering
5. **Differential Sync**: More efficient sync algorithm
6. **Machine Learning**: AI-powered writing suggestions
7. **iOS App**: Companion app for mobile editing
8. **Cloud Sync**: Optional cloud backup and sync

### Technical Debt

Areas for future improvement:

- Refactor GitService for better testability
- Improve error handling consistency
- Add comprehensive logging
- Performance profiling and optimization
- Increase test coverage to 90%+
- Documentation generation from code comments

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
