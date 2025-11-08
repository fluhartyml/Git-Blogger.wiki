# Git-Blogger Features

Git-Blogger combines the power of git version control with an intuitive blogging interface. This page details all major features and capabilities.

## Core Features

### Git Integration

#### Repository Management
- **Initialize New Repositories**: Create a new git-backed blog with one click
- **Open Existing Repositories**: Work with any git repository containing markdown files
- **Clone Remote Repositories**: Pull down blogs from GitHub, GitLab, Bitbucket, or any git service
- **Multiple Repository Support**: Work with multiple blog repositories simultaneously

#### Version Control Operations
- **Commit**: Create git commits with custom messages for your blog posts
- **Push/Pull**: Sync with remote repositories seamlessly
- **Branch Management**: Create, switch, and merge branches for draft workflows
- **History Viewing**: Browse commit history and see post evolution over time
- **Diff Viewer**: Visual diff tool to see exactly what changed between versions
- **Revert Changes**: Undo changes by reverting to previous commits
- **Conflict Resolution**: Built-in merge conflict resolution for collaborative editing

### Markdown Editor

#### Editing Experience
- **Syntax Highlighting**: Full markdown syntax highlighting for better readability
- **Live Preview**: Real-time rendering of your markdown as you type
- **Split View**: Side-by-side editor and preview panes
- **Distraction-Free Mode**: Fullscreen writing mode for focused content creation
- **Line Numbers**: Optional line numbers for easy reference
- **Word Count**: Real-time word and character counting
- **Auto-save**: Automatic draft saving to prevent data loss

#### Markdown Support
- **CommonMark**: Full CommonMark specification support
- **GitHub Flavored Markdown (GFM)**: Including tables, task lists, and strikethrough
- **Code Blocks**: Syntax highlighting for 100+ programming languages
- **Math Equations**: LaTeX/MathJax support for mathematical notation
- **Footnotes**: Proper footnote reference handling
- **Tables**: Visual table editor with markdown generation
- **Emoji**: Emoji shortcode support (:smile: → 😊)

### Post Management

#### Organization
- **Smart Post List**: Sortable, filterable list of all blog posts
- **Search**: Full-text search across all posts and metadata
- **Categories**: Organize posts into categories
- **Tags**: Flexible tagging system for cross-referencing
- **Drafts**: Separate drafts section for work-in-progress content
- **Archives**: Quick access to posts by date
- **Favorites**: Pin important posts for quick access

#### Metadata Management
- **Front Matter Editor**: Visual editor for YAML/TOML front matter
- **Custom Fields**: Define and manage custom metadata fields
- **Date Handling**: Flexible date formatting and scheduling
- **Slug Generation**: Automatic URL slug generation from titles
- **SEO Metadata**: Title tags, descriptions, and keywords
- **Social Media**: Open Graph and Twitter Card metadata

### Media Management

#### Image Handling
- **Drag and Drop**: Drop images directly into the editor
- **Auto-organization**: Automatically organize images in assets folder
- **Path Management**: Automatic relative path generation
- **Image Preview**: Hover preview of images in editor
- **Batch Import**: Import multiple images at once
- **Image Optimization**: Optional automatic image compression
- **Supported Formats**: JPEG, PNG, GIF, WebP, SVG

#### Other Media
- **Video Embeds**: Easy embedding of YouTube, Vimeo, and other video services
- **Audio Files**: Support for podcast and audio post attachments
- **Documents**: Link to PDFs and other documents
- **Code Files**: Attach source code files with syntax highlighting

## Workflow Features

### Publishing

- **One-Click Publishing**: Commit and push with a single command
- **Scheduled Posts**: Set future publication dates
- **Draft to Published**: Easy promotion of drafts to published status
- **Unpublish**: Revert published posts back to drafts
- **Batch Operations**: Publish or update multiple posts simultaneously

### Templates

- **Post Templates**: Create reusable post templates
- **Variable Substitution**: Templates with date, author, and custom variables
- **Category Templates**: Different templates for different post types
- **Quick Start**: Generate new posts from templates instantly
- **Template Library**: Built-in collection of common blog post formats

### Automation

- **Auto-commit**: Optional automatic commits on save
- **Auto-push**: Automatically push commits to remote
- **Filename Generation**: Automatic filename generation based on date and title
- **Backup**: Automatic local backup creation
- **Hook Scripts**: Run custom scripts before/after git operations

## Developer Features

### Customization

- **Themes**: Light and dark editor themes, plus custom theme support
- **Syntax Highlighting Themes**: Multiple code highlighting styles
- **Custom CSS**: Inject custom CSS into the preview pane
- **Keyboard Shortcuts**: Fully customizable keyboard shortcuts
- **Command Palette**: Quick access to all commands (⌘⇧P)

### Integration

- **Static Site Generators**: Optimized for Jekyll, Hugo, Gatsby, 11ty, and others
- **CI/CD Compatibility**: Works seamlessly with GitHub Actions, GitLab CI, etc.
- **API Support**: Scriptable interface for automation
- **Export**: Export posts to HTML, PDF, or plain text
- **Import**: Import from WordPress, Medium, Ghost, and other platforms

### Technical Features

- **Git Hooks**: Support for pre-commit, post-commit, and other git hooks
- **SSH Key Support**: Use SSH keys for authentication
- **GPG Signing**: Sign commits with GPG keys
- **Git LFS**: Large File Storage support for media assets
- **Submodules**: Work with git submodules for themes or shared content
- **Performance**: Fast operations even with thousands of posts

## Collaboration Features

### Multi-Author Support

- **Author Profiles**: Manage multiple author identities
- **Per-Post Authors**: Assign different authors to different posts
- **Co-authors**: Support for multiple authors on a single post
- **Author Switching**: Quick switch between author identities

### Editorial Workflow

- **Branch-Based Editing**: Use git branches for editorial review
- **Pull Request Integration**: Create PRs directly from Git-Blogger
- **Review Mode**: Review and comment on posts before publishing
- **Change Requests**: Request and track changes from contributors
- **Approval Workflow**: Multi-step approval process for teams

### Commenting and Notes

- **Inline Comments**: Add comments directly in post source
- **TODO Markers**: Track TODO items across all posts
- **Internal Notes**: Private notes that don't appear in published posts
- **Discussion Threads**: Comment threads on specific posts

## Productivity Features

### Quick Actions

- **Quick Open**: Fuzzy finder for posts (⌘P)
- **Command Palette**: Access all features via keyboard (⌘⇧P)
- **Recent Posts**: Quick access to recently edited posts
- **Smart Jump**: Jump to headings, links, and references
- **Go to Line**: Quick navigation within posts

### Shortcuts and Automation

- **Snippet Library**: Reusable text snippets and code blocks
- **Abbreviation Expansion**: Define text expansion abbreviations
- **Batch Find/Replace**: Search and replace across multiple posts
- **Regex Support**: Regular expression find and replace
- **Multi-cursor Editing**: Edit multiple locations simultaneously

### Analytics and Insights

- **Post Statistics**: Word count, reading time, character count
- **Writing Streaks**: Track your writing consistency
- **Productivity Graphs**: Visualize your blogging activity
- **Tag Clouds**: See your most-used tags and categories
- **Commit History**: Review your editing patterns

## Platform Features

### macOS Integration

- **Native UI**: Built with SwiftUI for true macOS look and feel
- **Touch Bar Support**: Quick actions on MacBook Pro Touch Bar
- **Spotlight Integration**: Search posts from macOS Spotlight
- **Quick Look**: Preview posts in Finder with Quick Look
- **Services Menu**: System-wide services for markdown conversion
- **Drag and Drop**: Full drag-and-drop support throughout the app

### Accessibility

- **VoiceOver Support**: Full screen reader compatibility
- **Keyboard Navigation**: Complete keyboard-only operation
- **High Contrast**: Support for high contrast modes
- **Dynamic Type**: Respects system font size settings
- **Reduced Motion**: Honors reduced motion preferences

## Future Features (Roadmap)

Features planned for future releases:

- **iOS Companion App**: Edit posts on iPhone and iPad
- **Cloud Sync**: Optional iCloud sync for settings and drafts
- **AI Writing Assistance**: Grammar checking and style suggestions
- **Link Checking**: Detect and report broken links
- **SEO Analysis**: Built-in SEO scoring and recommendations
- **Reading List**: Track posts you want to read
- **Translation Support**: Multi-language post management
- **Voice Dictation**: Enhanced dictation features
- **Markdown Extensions**: Plugin system for custom markdown features

## Feature Comparison

### Git-Blogger vs Traditional CMS

| Feature | Git-Blogger | Traditional CMS |
|---------|-------------|-----------------|
| **Version Control** | Native git integration | Limited or plugin-based |
| **Offline Editing** | Full offline capability | Usually requires connection |
| **Data Format** | Plain text markdown | Database storage |
| **Portability** | 100% portable | Vendor lock-in |
| **Speed** | Instant, local operations | Network-dependent |
| **Backup** | Every commit is a backup | Separate backup needed |
| **Collaboration** | Git-based workflows | Custom systems |
| **Learning Curve** | Requires git knowledge | Web interface only |

## Getting the Most from Git-Blogger

### Power User Tips

1. **Master Keyboard Shortcuts**: Learn the keyboard shortcuts - they dramatically speed up your workflow
2. **Use Templates**: Create templates for recurring post types
3. **Leverage Branches**: Use git branches for major rewrites or experimental content
4. **Automate**: Enable auto-commit and auto-push for streamlined publishing
5. **Customize**: Tailor the editor theme, fonts, and layout to your preferences
6. **Integrate**: Connect Git-Blogger with your existing git workflow and tools

### Best Practices

- **Commit Often**: Make small, focused commits with clear messages
- **Write Descriptive Commit Messages**: Help your future self understand changes
- **Use Tags**: Organize posts with meaningful tags for easy discovery
- **Backup Remote**: Always have a remote repository as backup
- **Review Before Publishing**: Use preview mode to check formatting
- **Keep Media Organized**: Use a consistent folder structure for assets

## Learn More

- **[User Guide](User-Guide)**: Detailed instructions for all features
- **[Technical Details](Technical-Details)**: Under-the-hood architecture
- **[Getting Started](Getting-Started)**: Installation and setup

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
