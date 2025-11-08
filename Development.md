# Development Guide

This guide covers everything you need to know to contribute to Git-Blogger, build from source, and understand the codebase.

## Table of Contents

1. [Getting the Source Code](#getting-the-source-code)
2. [Development Environment Setup](#development-environment-setup)
3. [Building from Source](#building-from-source)
4. [Project Structure](#project-structure)
5. [Architecture Overview](#architecture-overview)
6. [Coding Standards](#coding-standards)
7. [Testing](#testing)
8. [Contributing](#contributing)
9. [Release Process](#release-process)

## Getting the Source Code

### Clone the Repository

```bash
git clone https://github.com/fluhartyml/Git-Blogger.git
cd Git-Blogger
```

### Fork for Contributing

If you plan to contribute:

1. Fork the repository on GitHub
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR-USERNAME/Git-Blogger.git
   cd Git-Blogger
   ```
3. Add upstream remote:
   ```bash
   git remote add upstream https://github.com/fluhartyml/Git-Blogger.git
   ```

### Repository Structure

```
Git-Blogger/
├── Git Blogger.xcodeproj/       # Main Xcode project
├── Git Blogger/                 # Application source code
│   ├── App/                     # Application entry point
│   ├── Models/                  # Data models
│   ├── Views/                   # SwiftUI views
│   ├── ViewModels/              # View models
│   ├── Services/                # Business logic services
│   ├── Utilities/               # Helper functions and extensions
│   ├── Resources/               # Assets, localization
│   └── Info.plist              # App configuration
├── Git BloggerTests/            # Unit tests
├── Git BloggerUITests/          # UI tests
├── Git IssueTracker.xcodeproj/ # Issue tracker component
├── LICENSE                      # GPL v3 license
└── README.md                    # Project readme
```

## Development Environment Setup

### Required Tools

1. **macOS**: Version 12.0 (Monterey) or later
2. **Xcode**: Version 14.0 or later
   - Download from [Mac App Store](https://apps.apple.com/app/xcode/id497799835)
   - Or download from [Apple Developer](https://developer.apple.com/xcode/)
3. **Git**: Version 2.30 or later
   - Check version: `git --version`
   - Install via Homebrew: `brew install git`
4. **Command Line Tools**: Xcode command line tools
   ```bash
   xcode-select --install
   ```

### Optional Tools

- **SwiftLint**: For code linting
  ```bash
  brew install swiftlint
  ```
- **SwiftFormat**: For code formatting
  ```bash
  brew install swiftformat
  ```
- **Homebrew**: Package manager for dependencies
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```

### Xcode Setup

1. **Open Project**:
   ```bash
   open "Git Blogger.xcodeproj"
   ```

2. **Select Team** (for code signing):
   - Open project settings
   - Select "Git Blogger" target
   - Go to "Signing & Capabilities"
   - Select your development team

3. **Configure Build Settings**:
   - Build Configuration: Debug (for development)
   - Deployment Target: macOS 11.0
   - Swift Language Version: Swift 5

### Environment Configuration

Create a development configuration file (not committed to git):

**Git Blogger/Config/Development.xcconfig**:
```
// Development configuration
DEBUG_MODE = YES
ENABLE_LOGGING = YES
API_BASE_URL = http://localhost:3000
```

## Building from Source

### Build Steps

1. **Open Project**:
   ```bash
   cd Git-Blogger
   open "Git Blogger.xcodeproj"
   ```

2. **Select Scheme**:
   - Choose "Git Blogger" scheme from the scheme selector
   - Select "My Mac" as the destination

3. **Build**:
   - Product → Build (⌘B)
   - Or click the Build button in toolbar

4. **Run**:
   - Product → Run (⌘R)
   - Or click the Run button

### Build Configurations

Git-Blogger has three build configurations:

#### Debug

For active development:
- Optimizations disabled
- Debug symbols included
- Logging enabled
- Assertions enabled

Build:
```bash
xcodebuild -project "Git Blogger.xcodeproj" -scheme "Git Blogger" -configuration Debug
```

#### Release

For production builds:
- Full optimizations enabled
- Debug symbols stripped
- Logging minimal
- Assertions disabled

Build:
```bash
xcodebuild -project "Git Blogger.xcodeproj" -scheme "Git Blogger" -configuration Release
```

#### Test

For testing:
- Optimizations disabled
- Test coverage enabled
- Mock data injected

Build and test:
```bash
xcodebuild test -project "Git Blogger.xcodeproj" -scheme "Git Blogger"
```

### Command Line Build

Build from command line:

```bash
# Clean build folder
xcodebuild clean -project "Git Blogger.xcodeproj"

# Build
xcodebuild build -project "Git Blogger.xcodeproj" -scheme "Git Blogger" -configuration Debug

# Build and run
xcodebuild build -project "Git Blogger.xcodeproj" -scheme "Git Blogger" -configuration Debug
open build/Debug/Git\ Blogger.app
```

### Troubleshooting Build Issues

#### Signing Issues

Error: "Signing for 'Git Blogger' requires a development team"

**Solution**:
1. Open project settings
2. Select target
3. Go to Signing & Capabilities
4. Check "Automatically manage signing"
5. Select your team

#### Swift Version Issues

Error: "Compiling for macOS X.X, but module compiled with macOS Y.Y"

**Solution**:
1. Clean build folder (⌘⇧K)
2. Delete derived data:
   ```bash
   rm -rf ~/Library/Developer/Xcode/DerivedData
   ```
3. Rebuild

#### Dependency Issues

If third-party dependencies fail:

1. Update Swift Package Manager dependencies:
   - File → Packages → Update to Latest Package Versions
2. Reset package cache:
   - File → Packages → Reset Package Caches

## Project Structure

### Application Architecture

Git-Blogger follows MVVM (Model-View-ViewModel) architecture with SwiftUI.

```
Git Blogger/
├── App/
│   ├── GitBloggerApp.swift          # App entry point
│   └── AppDelegate.swift            # App delegate
├── Models/
│   ├── Post.swift                   # Post data model
│   ├── Repository.swift             # Repository model
│   ├── GitCommit.swift              # Git commit model
│   └── BlogMetadata.swift           # Front matter model
├── Views/
│   ├── MainWindow/
│   │   ├── MainWindowView.swift     # Main window
│   │   ├── SidebarView.swift        # Sidebar
│   │   └── ToolbarView.swift        # Toolbar
│   ├── Editor/
│   │   ├── EditorView.swift         # Markdown editor
│   │   ├── PreviewView.swift        # Preview pane
│   │   └── MetadataView.swift       # Front matter editor
│   ├── Repository/
│   │   ├── RepositoryView.swift     # Repository management
│   │   ├── BranchView.swift         # Branch management
│   │   └── CommitView.swift         # Commit dialog
│   └── Settings/
│       └── SettingsView.swift       # Preferences window
├── ViewModels/
│   ├── PostViewModel.swift          # Post logic
│   ├── RepositoryViewModel.swift    # Repository logic
│   ├── EditorViewModel.swift        # Editor logic
│   └── GitViewModel.swift           # Git operations
├── Services/
│   ├── GitService.swift             # Git integration
│   ├── MarkdownService.swift        # Markdown processing
│   ├── FileService.swift            # File operations
│   └── MetadataService.swift        # Front matter parsing
└── Utilities/
    ├── Extensions/                  # Swift extensions
    ├── Helpers/                     # Helper functions
    └── Constants.swift              # App constants
```

### Key Components

#### Models

**Post.swift**: Represents a blog post
```swift
struct Post: Identifiable, Codable {
    let id: UUID
    var title: String
    var content: String
    var metadata: BlogMetadata
    var filePath: URL
    var lastModified: Date
}
```

**Repository.swift**: Represents a git repository
```swift
class Repository: ObservableObject {
    let url: URL
    @Published var posts: [Post]
    @Published var branches: [GitBranch]
    @Published var currentBranch: GitBranch
}
```

#### Services

**GitService.swift**: Handles all git operations
```swift
class GitService {
    func commit(message: String, files: [URL]) throws
    func push(remote: String, branch: String) throws
    func pull(remote: String, branch: String) throws
    func createBranch(name: String) throws
    func switchBranch(name: String) throws
}
```

**MarkdownService.swift**: Markdown parsing and rendering
```swift
class MarkdownService {
    func parse(markdown: String) -> AttributedString
    func render(markdown: String) -> String
    func extractFrontMatter(from: String) -> BlogMetadata?
}
```

#### ViewModels

**PostViewModel.swift**: Business logic for posts
```swift
class PostViewModel: ObservableObject {
    @Published var post: Post
    @Published var isDirty: Bool

    func save() throws
    func delete() throws
    func exportHTML() -> String
}
```

## Architecture Overview

### Design Patterns

#### MVVM (Model-View-ViewModel)

- **Models**: Pure data structures
- **Views**: SwiftUI views (declarative UI)
- **ViewModels**: Business logic, state management

#### Dependency Injection

Services are injected via environment:

```swift
@main
struct GitBloggerApp: App {
    let gitService = GitService()
    let markdownService = MarkdownService()

    var body: some Scene {
        WindowGroup {
            MainWindowView()
                .environmentObject(gitService)
                .environmentObject(markdownService)
        }
    }
}
```

#### Repository Pattern

Data access abstracted through repositories:

```swift
protocol PostRepository {
    func fetchAll() -> [Post]
    func fetch(id: UUID) -> Post?
    func save(_ post: Post) throws
    func delete(_ post: Post) throws
}
```

### Data Flow

1. **User Action** → View
2. **View** → ViewModel (via binding or method call)
3. **ViewModel** → Service (business logic)
4. **Service** → External API/File System/Git
5. **Response** flows back through the same chain
6. **View** updates automatically (via `@Published` properties)

### Git Integration

Git operations are performed using:

1. **Native Git** (preferred): Shell out to git command
2. **LibGit2** (fallback): C library for git operations

**GitService** abstracts this:

```swift
enum GitBackend {
    case native  // Use git CLI
    case libgit2 // Use LibGit2 library
}

class GitService {
    var backend: GitBackend = .native

    func commit(message: String) throws {
        switch backend {
        case .native:
            try executeGitCommand("commit", "-m", message)
        case .libgit2:
            try libgit2Commit(message)
        }
    }
}
```

## Coding Standards

### Swift Style Guide

Git-Blogger follows the [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/).

#### Naming Conventions

**Types**: PascalCase
```swift
class PostViewModel { }
struct BlogMetadata { }
enum FileType { }
```

**Functions and Variables**: camelCase
```swift
func savePost() { }
var currentBranch: String
let defaultAuthor: String
```

**Constants**: camelCase
```swift
let maxImageSize = 1024
let defaultCommitMessage = "Update post"
```

**Enums**: PascalCase for enum name, camelCase for cases
```swift
enum PostStatus {
    case draft
    case published
    case archived
}
```

#### Code Organization

**Import Order**:
```swift
// System frameworks
import Foundation
import SwiftUI
import Combine

// Third-party frameworks
import MarkdownKit

// Internal modules
import GitBloggerCore
```

**Type Organization**:
```swift
class PostViewModel {
    // MARK: - Properties
    @Published var post: Post
    private let gitService: GitService

    // MARK: - Initialization
    init(post: Post, gitService: GitService) {
        self.post = post
        self.gitService = gitService
    }

    // MARK: - Public Methods
    func save() throws { }

    // MARK: - Private Methods
    private func validate() -> Bool { }
}
```

#### Documentation

Use Swift documentation comments:

```swift
/// Saves the current post to disk and optionally commits to git.
///
/// - Parameters:
///   - commit: Whether to create a git commit
///   - message: Optional commit message
/// - Throws: `FileError` if save fails, `GitError` if commit fails
/// - Returns: The saved post with updated metadata
func save(commit: Bool = false, message: String? = nil) throws -> Post {
    // Implementation
}
```

#### Error Handling

Define custom errors:

```swift
enum PostError: LocalizedError {
    case invalidMetadata
    case fileNotFound(URL)
    case saveFailed(Error)

    var errorDescription: String? {
        switch self {
        case .invalidMetadata:
            return "Post metadata is invalid"
        case .fileNotFound(let url):
            return "File not found: \(url.path)"
        case .saveFailed(let error):
            return "Failed to save: \(error.localizedDescription)"
        }
    }
}
```

Use proper error propagation:

```swift
func savePost() throws {
    guard isValid else {
        throw PostError.invalidMetadata
    }

    do {
        try fileService.write(post)
    } catch {
        throw PostError.saveFailed(error)
    }
}
```

### SwiftUI Best Practices

#### View Composition

Break large views into smaller components:

```swift
struct EditorView: View {
    var body: some View {
        VStack {
            EditorToolbar()
            EditorTextView()
            EditorStatusBar()
        }
    }
}
```

#### State Management

Use appropriate property wrappers:

```swift
struct PostView: View {
    @State private var isEditing = false       // Local state
    @Binding var post: Post                    // Passed from parent
    @ObservedObject var viewModel: PostViewModel // ViewModel
    @EnvironmentObject var gitService: GitService // Injected service
}
```

#### Performance

Extract subviews to avoid unnecessary redraws:

```swift
struct PostListView: View {
    let posts: [Post]

    var body: some View {
        List(posts) { post in
            PostRow(post: post)  // Separate view for row
        }
    }
}

struct PostRow: View {
    let post: Post
    var body: some View {
        // Row content
    }
}
```

### Testing Standards

#### Unit Test Structure

```swift
class PostViewModelTests: XCTestCase {
    var sut: PostViewModel!  // System Under Test
    var mockGitService: MockGitService!

    override func setUp() {
        super.setUp()
        mockGitService = MockGitService()
        sut = PostViewModel(gitService: mockGitService)
    }

    override func tearDown() {
        sut = nil
        mockGitService = nil
        super.tearDown()
    }

    func testSavePost_ValidPost_Succeeds() {
        // Given
        let post = Post.fixture()
        sut.post = post

        // When
        try? sut.save()

        // Then
        XCTAssertTrue(mockGitService.didSave)
    }
}
```

## Testing

### Test Structure

```
Git BloggerTests/
├── Models/
│   ├── PostTests.swift
│   └── RepositoryTests.swift
├── ViewModels/
│   ├── PostViewModelTests.swift
│   └── EditorViewModelTests.swift
├── Services/
│   ├── GitServiceTests.swift
│   └── MarkdownServiceTests.swift
├── Utilities/
│   └── ExtensionTests.swift
└── Mocks/
    ├── MockGitService.swift
    └── MockFileService.swift
```

### Running Tests

#### In Xcode

1. Product → Test (⌘U)
2. Or click the diamond next to individual tests

#### Command Line

```bash
# Run all tests
xcodebuild test -project "Git Blogger.xcodeproj" -scheme "Git Blogger"

# Run specific test
xcodebuild test -project "Git Blogger.xcodeproj" -scheme "Git Blogger" -only-testing:Git-BloggerTests/PostViewModelTests

# With coverage
xcodebuild test -project "Git Blogger.xcodeproj" -scheme "Git Blogger" -enableCodeCoverage YES
```

### Test Coverage

View coverage reports:

1. Run tests with coverage enabled
2. Product → Show Build Folder in Finder
3. Navigate to coverage report
4. Open in browser

Target coverage: **80%** or higher

### UI Testing

UI tests verify user workflows:

```swift
class EditorUITests: XCTestCase {
    let app = XCUIApplication()

    override func setUp() {
        super.setUp()
        app.launch()
    }

    func testCreateNewPost() {
        // Click New Post button
        app.buttons["New Post"].click()

        // Enter title
        app.textFields["Title"].typeText("Test Post")

        // Enter content
        app.textViews["Editor"].typeText("# Test\n\nContent")

        // Save
        app.buttons["Save"].click()

        // Verify post appears in list
        XCTAssertTrue(app.staticTexts["Test Post"].exists)
    }
}
```

### Continuous Integration

GitHub Actions workflow:

**.github/workflows/test.yml**:
```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run tests
        run: xcodebuild test -project "Git Blogger.xcodeproj" -scheme "Git Blogger"
      - name: Upload coverage
        uses: codecov/codecov-action@v2
```

## Contributing

### Contribution Workflow

1. **Find an Issue**: Browse [GitHub Issues](https://github.com/fluhartyml/Git-Blogger/issues)
2. **Fork and Clone**: Fork the repo and clone your fork
3. **Create Branch**: Create a feature branch
4. **Make Changes**: Implement your feature or fix
5. **Test**: Add tests and ensure all tests pass
6. **Commit**: Make atomic commits with clear messages
7. **Push**: Push to your fork
8. **Pull Request**: Open a PR with description

### Branch Naming

Use descriptive branch names:

- **Features**: `feature/markdown-table-editor`
- **Bugs**: `fix/crash-on-save`
- **Docs**: `docs/update-readme`
- **Refactor**: `refactor/git-service`

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add markdown table editor
fix: resolve crash when saving empty post
docs: update installation instructions
refactor: simplify git service implementation
test: add tests for metadata parser
```

### Pull Request Guidelines

**PR Description Template**:

```markdown
## Summary
Brief description of changes

## Motivation
Why is this change needed?

## Changes
- List of changes made
- With bullet points

## Testing
How was this tested?

## Screenshots
If UI changes, include screenshots

## Checklist
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No warnings or errors
- [ ] Code formatted with SwiftFormat
```

### Code Review Process

1. **Automated Checks**: CI must pass
2. **Review**: At least one maintainer review required
3. **Address Feedback**: Make requested changes
4. **Approval**: Maintainer approves PR
5. **Merge**: Squash and merge to main

## Release Process

### Version Numbering

Git-Blogger follows [Semantic Versioning](https://semver.org/):

- **Major** (X.0.0): Breaking changes
- **Minor** (1.X.0): New features, backwards compatible
- **Patch** (1.0.X): Bug fixes

### Release Checklist

1. **Update Version**:
   - Update version in Xcode project
   - Update `Info.plist`
   - Update changelog

2. **Test**:
   - Run full test suite
   - Manual testing of key features
   - Test on multiple macOS versions

3. **Build Release**:
   ```bash
   xcodebuild -project "Git Blogger.xcodeproj" -scheme "Git Blogger" -configuration Release
   ```

4. **Create Archive**:
   - Product → Archive
   - Export app as Mac App
   - Notarize with Apple

5. **Create Release**:
   - Tag version: `git tag v1.2.0`
   - Push tag: `git push --tags`
   - Create GitHub release
   - Attach `.dmg` file

6. **Announce**:
   - Update website
   - Post to social media
   - Notify users

### Beta Testing

Beta versions use `-beta` suffix:

- Version: `1.2.0-beta.1`
- Distributed via TestFlight or direct download
- Gather feedback before stable release

## Resources

### Documentation

- [Swift Documentation](https://swift.org/documentation/)
- [SwiftUI Documentation](https://developer.apple.com/documentation/swiftui)
- [Git Documentation](https://git-scm.com/doc)
- [Markdown Spec](https://spec.commonmark.org/)

### Tools

- [Xcode](https://developer.apple.com/xcode/)
- [SwiftLint](https://github.com/realm/SwiftLint)
- [SwiftFormat](https://github.com/nicklockwood/SwiftFormat)

### Community

- [GitHub Discussions](https://github.com/fluhartyml/Git-Blogger/discussions)
- [Issue Tracker](https://github.com/fluhartyml/Git-Blogger/issues)
- [Email](mailto:michael@fluharty.com)

## Getting Help

Questions about development:

1. Check existing documentation
2. Search GitHub Issues
3. Ask in GitHub Discussions
4. Email: [michael@fluharty.com](mailto:michael@fluharty.com)

Thank you for contributing to Git-Blogger!

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
