# User Guide

This comprehensive guide covers all aspects of using Git-Blogger, from basic operations to advanced workflows.

## Table of Contents

1. [Interface Overview](#interface-overview)
2. [Working with Repositories](#working-with-repositories)
3. [Creating and Editing Posts](#creating-and-editing-posts)
4. [Git Operations](#git-operations)
5. [Media Management](#media-management)
6. [Post Organization](#post-organization)
7. [Markdown Reference](#markdown-reference)
8. [Keyboard Shortcuts](#keyboard-shortcuts)
9. [Advanced Workflows](#advanced-workflows)
10. [Settings and Preferences](#settings-and-preferences)

## Interface Overview

### Main Window Layout

Git-Blogger's interface is divided into four main areas:

```
┌─────────────────────────────────────────────────────┐
│ Toolbar: [New] [Commit] [Push] [Pull] [Settings]   │
├──────────┬──────────────────────────────────────────┤
│          │                                          │
│ Sidebar  │  Editor Pane                            │
│          │                                          │
│ - Posts  │  Your markdown content here...          │
│ - Drafts │                                          │
│ - Tags   │                                          │
│          │──────────────────────────────────────────│
│          │  Preview Pane                           │
│          │                                          │
│          │  Rendered output shown here...          │
│          │                                          │
├──────────┴──────────────────────────────────────────┤
│ Status Bar: [Branch: main] [Changes: 2] [Words: 350]│
└─────────────────────────────────────────────────────┘
```

### Sidebar

The sidebar provides quick access to:

- **Posts**: All published blog posts
- **Drafts**: Work-in-progress content
- **Categories**: Posts organized by category
- **Tags**: Posts organized by tags
- **Recent**: Recently edited posts
- **Search**: Full-text search across all content

Click any item to open it in the editor.

### Toolbar

Quick access buttons for common operations:

- **New Post** (⌘N): Create a new blog post
- **Save** (⌘S): Save current post
- **Commit** (⌘⇧S): Commit changes to git
- **Push** (⌘⇧P): Push commits to remote
- **Pull** (⌘⇧L): Pull changes from remote
- **Preview** (⌘⇧V): Toggle preview pane
- **Settings** (⌘,): Open preferences

### Status Bar

Displays important information:

- **Current Branch**: Active git branch
- **Sync Status**: Whether you're ahead/behind remote
- **File Status**: Modified, staged, or clean
- **Cursor Position**: Line and column numbers
- **Word Count**: Total words in current document
- **Reading Time**: Estimated reading time

## Working with Repositories

### Opening a Repository

**File → Open Repository** (⌘O)

1. Browse to your blog's git repository folder
2. Select the folder
3. Click "Open"

Git-Blogger will scan the repository and populate the sidebar with all markdown files.

### Creating a New Repository

**File → New Repository** (⌘⇧N)

1. Choose a location for your new blog
2. Enter a name for your blog
3. Optional: Configure initial settings
   - Default branch name
   - Initial directory structure
   - Add a sample post
4. Click "Create"

Git-Blogger creates:
- Git repository (`git init`)
- Directory structure (`posts/`, `drafts/`, `assets/`)
- `.gitignore` file
- Optional sample post

### Cloning a Remote Repository

**File → Clone Repository** (⌘⇧C)

1. Enter the repository URL:
   - HTTPS: `https://github.com/username/blog.git`
   - SSH: `git@github.com:username/blog.git`
2. Choose local destination folder
3. Authentication:
   - **HTTPS**: Enter username and password/token
   - **SSH**: Use your SSH keys (configured in preferences)
4. Click "Clone"

Git-Blogger clones the repository and opens it.

### Managing Multiple Repositories

**Window → Repository List** (⌘⇧O)

Git-Blogger supports working with multiple repositories:

1. Open multiple repository windows simultaneously
2. Switch between repositories using Window menu
3. Each repository maintains its own state
4. Recent repositories list for quick access

## Creating and Editing Posts

### Creating a New Post

**File → New Post** (⌘N)

1. Click "New Post" or press ⌘N
2. Fill in the metadata dialog:
   - **Title**: Post title (required)
   - **Date**: Publication date (defaults to today)
   - **Author**: Post author (defaults to your git identity)
   - **Categories**: Select or create categories
   - **Tags**: Add tags (comma-separated)
   - **Slug**: URL-friendly identifier (auto-generated from title)
3. Click "Create"

Git-Blogger creates a new markdown file with front matter:

```yaml
---
title: "My First Post"
date: 2025-11-07
author: "Your Name"
categories: [blog]
tags: [introduction, blogging]
slug: my-first-post
---

# My First Post

Start writing here...
```

### Front Matter

Front matter is metadata at the top of your post file. Git-Blogger supports:

#### YAML Front Matter (Default)
```yaml
---
title: "Post Title"
date: 2025-11-07
author: "Your Name"
categories: [tech, swift]
tags: [ios, macos, development]
draft: false
---
```

#### TOML Front Matter
```toml
+++
title = "Post Title"
date = 2025-11-07
author = "Your Name"
categories = ["tech", "swift"]
tags = ["ios", "macos", "development"]
draft = false
+++
```

#### JSON Front Matter
```json
{
  "title": "Post Title",
  "date": "2025-11-07",
  "author": "Your Name",
  "categories": ["tech", "swift"],
  "tags": ["ios", "macos", "development"],
  "draft": false
}
```

### Editing Content

The editor provides a rich markdown editing experience:

#### Basic Formatting

- **Bold**: Select text and press ⌘B or wrap in `**bold**`
- **Italic**: Select text and press ⌘I or wrap in `*italic*`
- **Code**: Select text and press ⌘K or wrap in `` `code` ``
- **Link**: Select text and press ⌘L, then enter URL
- **Heading**: Type `#` followed by space for heading

#### Inserting Elements

**Format Menu** provides quick insertion:

- **Heading**: ⌘1 through ⌘6 for H1-H6
- **List**: ⌘⇧L for unordered list, ⌘⇧O for ordered
- **Quote**: ⌘⇧Q for blockquote
- **Code Block**: ⌘⇧C for fenced code block
- **Horizontal Rule**: ⌘⇧H for horizontal divider
- **Table**: ⌘⇧T for table template

#### Live Preview

The preview pane updates in real-time as you type:

- **Toggle Preview**: ⌘⇧V
- **Sync Scrolling**: Preview scrolls with editor (default)
- **Preview Styles**: Matches your blog's actual appearance
- **Render Mode**: Choose GitHub Flavored Markdown, CommonMark, or custom

### Saving Posts

Git-Blogger distinguishes between saving and committing:

#### Save to Disk (⌘S)

Saves your post to the file system without creating a git commit:

1. Press ⌘S or File → Save
2. Changes are written to disk
3. File status shows as "Modified" in git
4. Useful for work-in-progress content

#### Auto-save

Enable in Preferences → General:

- Auto-saves every 30 seconds (configurable)
- Saves on focus loss
- Creates recovery copies for crash protection

### Drafts vs Published Posts

#### Mark as Draft

Posts marked as drafts are kept separate:

1. In front matter, set `draft: true`
2. Or move file to `drafts/` folder
3. Drafts appear in "Drafts" section of sidebar
4. Optionally exclude drafts from git commits

#### Publish a Draft

To publish a draft:

1. Set `draft: false` in front matter
2. Or move file from `drafts/` to `posts/`
3. Commit and push changes

## Git Operations

Git-Blogger wraps git functionality with an intuitive interface.

### Viewing Changes

**View → Changes** (⌘⇧D)

Shows all modified files:

- **Modified**: Files that have been edited
- **Added**: New files not yet committed
- **Deleted**: Files that have been removed
- **Renamed**: Files that have been moved or renamed

Click any file to see a visual diff:
- Green: Added lines
- Red: Removed lines
- Yellow: Modified lines

### Committing Changes

**File → Commit** (⌘⇧S)

1. Review changed files in the commit dialog
2. Select which files to include in the commit
3. Write a descriptive commit message:
   ```
   Add new post: "Getting Started with Swift"

   - Covers basic Swift syntax
   - Includes code examples
   - Adds related images to assets
   ```
4. Click "Commit"

**Commit Message Best Practices**:
- Use present tense ("Add feature" not "Added feature")
- Be descriptive but concise
- Explain why, not just what
- Reference issues if applicable

### Pushing to Remote

**File → Push** (⌘⇧P)

Pushes all local commits to the remote repository:

1. Press ⌘⇧P or click Push button
2. Git-Blogger pushes to configured remote (usually `origin`)
3. Authentication is handled automatically
4. Status bar shows sync status

**Auto-push** (optional): Enable in preferences to automatically push after each commit.

### Pulling from Remote

**File → Pull** (⌘⇧L)

Pulls changes from the remote repository:

1. Press ⌘⇧L or click Pull button
2. Git-Blogger fetches and merges remote changes
3. If conflicts occur, the conflict resolution dialog opens
4. Sidebar refreshes to show new/updated posts

### Branch Management

**Repository → Branches** (⌘⇧B)

#### Creating a Branch

1. Open Branches panel
2. Click "New Branch"
3. Enter branch name (e.g., `draft/new-feature-post`)
4. Choose base branch (usually `main`)
5. Click "Create"

#### Switching Branches

1. Open Branches panel
2. Select branch from list
3. Click "Switch"

**Quick Switch**: ⌘⇧B then start typing branch name

#### Merging Branches

1. Switch to target branch (e.g., `main`)
2. Open Branches panel
3. Select source branch to merge
4. Click "Merge"
5. Resolve any conflicts if prompted
6. Commit the merge

### Viewing History

**Repository → History** (⌘Y)

Displays commit history:

- **Commit Graph**: Visual representation of branch history
- **Commit Details**: Author, date, message
- **Changed Files**: Files modified in each commit
- **Diff View**: See exact changes for any commit

**Filter History**:
- By author
- By date range
- By file path
- By commit message text

### Conflict Resolution

When pulling or merging creates conflicts:

1. Git-Blogger opens the conflict resolution dialog
2. For each conflict, you see:
   - **Current**: Your local version
   - **Incoming**: Remote version
   - **Base**: Common ancestor version
3. Choose resolution:
   - Accept Current
   - Accept Incoming
   - Manual Edit
4. Mark conflict as resolved
5. Complete the merge

## Media Management

### Adding Images

#### Drag and Drop

1. Drag image file from Finder
2. Drop onto editor
3. Git-Blogger:
   - Copies image to assets folder
   - Generates markdown image syntax
   - Inserts at cursor position

```markdown
![Description](../assets/images/photo.jpg)
```

#### Image Dialog

**Insert → Image** (⌘⇧I)

1. Click "Choose File" and select image
2. Enter alt text (for accessibility)
3. Optional: Add title text
4. Click "Insert"

#### Image Organization

Configure in Preferences → Media:

- **Storage Location**: Where images are saved
  - `assets/images/` (default)
  - `static/images/`
  - Custom path
- **Naming Convention**:
  - Keep original filename
  - Use date prefix: `2025-11-07-photo.jpg`
  - Use hash: `a3f5e8b-photo.jpg`
- **Organization**:
  - Flat structure (all in one folder)
  - By post (separate folder per post)
  - By date (organize by year/month)

### Image Optimization

**Optional** automatic optimization:

- **Resize**: Maximum width/height
- **Compress**: JPEG quality level
- **Format Conversion**: Convert to WebP
- **Strip Metadata**: Remove EXIF data

Enable in Preferences → Media → Optimization

### Other Media

#### Videos

Embed videos using markdown:

```markdown
![Video Title](video.mp4)
```

Or embed from services:

```markdown
[![Video Thumbnail](thumbnail.jpg)](https://youtube.com/watch?v=VIDEO_ID)
```

#### Audio Files

```markdown
[Listen to Podcast](audio.mp3)
```

#### Documents

```markdown
[Download PDF](document.pdf)
```

### Media Library

**Window → Media Library** (⌘⇧M)

View all media in your repository:

- **Grid View**: Thumbnails of images
- **List View**: Detailed file information
- **Search**: Find media by filename
- **Filter**: By type, date, or usage
- **Actions**:
  - Preview
  - Rename
  - Delete
  - Copy markdown reference

## Post Organization

### Categories

Categories provide broad organization:

**Managing Categories**:

1. Select post in sidebar
2. Edit front matter categories array
3. Or use Category selector in metadata panel

```yaml
categories: [technology, programming, swift]
```

**Category View**: Sidebar → Categories shows all posts grouped by category

### Tags

Tags provide flexible cross-referencing:

**Adding Tags**:

1. Edit front matter tags array
2. Or use Tag field in metadata panel
3. Tags are comma-separated

```yaml
tags: [ios, macos, swiftui, tutorial]
```

**Tag Cloud**: Sidebar → Tags shows tag frequency

### Search

**Edit → Find** (⌘F)

#### Quick Search

1. Press ⌘F
2. Type search query
3. Results appear in sidebar
4. Click result to open post

#### Advanced Search

**Edit → Advanced Search** (⌘⇧F)

Search with filters:

- **Full-text**: Search post content
- **Title Only**: Search titles only
- **Tags**: Find posts with specific tags
- **Categories**: Filter by category
- **Date Range**: Limit by publication date
- **Author**: Find posts by author
- **Regex**: Use regular expressions

### Smart Collections

Create saved searches:

1. Perform an advanced search
2. Click "Save as Smart Collection"
3. Name the collection
4. Access from sidebar

**Examples**:
- "Recent Drafts": `draft:true AND modified:last-7-days`
- "Popular Tags": `tags:swift OR tags:ios`
- "This Month": `date:2025-11`

## Markdown Reference

### Headings

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

### Text Formatting

```markdown
**Bold text**
*Italic text*
***Bold and italic***
~~Strikethrough~~
`Inline code`
```

### Lists

**Unordered**:
```markdown
- Item 1
- Item 2
  - Nested item
  - Another nested item
- Item 3
```

**Ordered**:
```markdown
1. First item
2. Second item
   1. Nested item
   2. Another nested item
3. Third item
```

**Task Lists**:
```markdown
- [x] Completed task
- [ ] Incomplete task
- [ ] Another task
```

### Links

```markdown
[Link text](https://example.com)
[Link with title](https://example.com "Title text")
[Reference link][ref]

[ref]: https://example.com "Reference"
```

### Images

```markdown
![Alt text](image.jpg)
![Alt with title](image.jpg "Title text")
[![Linked image](image.jpg)](https://example.com)
```

### Code Blocks

**Inline**: `` `code` ``

**Fenced**:
````markdown
```swift
let greeting = "Hello, world!"
print(greeting)
```
````

**With line numbers**:
````markdown
```swift {linenos=true}
func greet(name: String) {
    print("Hello, \(name)!")
}
```
````

### Blockquotes

```markdown
> This is a blockquote
> It can span multiple lines
>
> > Nested blockquote
```

### Tables

```markdown
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
```

**Alignment**:
```markdown
| Left | Center | Right |
|:-----|:------:|------:|
| L    | C      | R     |
```

### Horizontal Rules

```markdown
---
***
___
```

### Footnotes

```markdown
Here's a sentence with a footnote.[^1]

[^1]: This is the footnote content.
```

### Emoji

```markdown
:smile: :heart: :rocket:
```

Renders as: 😊 ❤️ 🚀

## Keyboard Shortcuts

### File Operations

| Shortcut | Action |
|----------|--------|
| ⌘N | New Post |
| ⌘O | Open Repository |
| ⌘S | Save |
| ⌘⇧S | Commit Changes |
| ⌘⇧P | Push to Remote |
| ⌘⇧L | Pull from Remote |
| ⌘W | Close Post |
| ⌘Q | Quit |

### Editing

| Shortcut | Action |
|----------|--------|
| ⌘Z | Undo |
| ⌘⇧Z | Redo |
| ⌘X | Cut |
| ⌘C | Copy |
| ⌘V | Paste |
| ⌘A | Select All |
| ⌘F | Find |
| ⌘⇧F | Advanced Search |
| ⌘G | Find Next |
| ⌘⇧G | Find Previous |

### Formatting

| Shortcut | Action |
|----------|--------|
| ⌘B | Bold |
| ⌘I | Italic |
| ⌘K | Inline Code |
| ⌘L | Insert Link |
| ⌘⇧I | Insert Image |
| ⌘1-6 | Heading Level 1-6 |
| ⌘⇧L | Unordered List |
| ⌘⇧O | Ordered List |
| ⌘⇧Q | Blockquote |
| ⌘⇧C | Code Block |
| ⌘⇧T | Insert Table |
| ⌘⇧H | Horizontal Rule |

### View

| Shortcut | Action |
|----------|--------|
| ⌘⇧V | Toggle Preview |
| ⌘⇧B | Show Branches |
| ⌘⇧D | Show Changes |
| ⌘⇧M | Media Library |
| ⌘Y | Show History |
| ⌘, | Preferences |

### Navigation

| Shortcut | Action |
|----------|--------|
| ⌘P | Quick Open Post |
| ⌘⇧P | Command Palette |
| ⌘[ | Previous Post |
| ⌘] | Next Post |
| ⌘⇧[ | Navigate Back |
| ⌘⇧] | Navigate Forward |

## Advanced Workflows

### Editorial Workflow with Branches

For teams or careful editing:

1. **Create Feature Branch**:
   ```
   Create branch: draft/new-post
   ```

2. **Write Content**:
   - Write and edit on feature branch
   - Commit frequently
   - Don't worry about mistakes

3. **Review**:
   - Switch to `main` branch
   - Use **Compare Branches** to see all changes
   - Test rendering and links

4. **Publish**:
   - Merge feature branch to `main`
   - Push to remote
   - Delete feature branch

### Static Site Generator Integration

#### Jekyll

Place posts in `_posts/` folder with naming convention:

```
_posts/2025-11-07-post-title.md
```

Git-Blogger recognizes Jekyll structure automatically.

#### Hugo

Configure in preferences:

- **Content Directory**: `content/posts/`
- **Front Matter Format**: TOML
- **Date Format**: RFC3339

#### Gatsby

Gatsby works with markdown files in any structure. Configure:

- **Post Directory**: `content/blog/`
- **Front Matter Format**: YAML
- **Required Fields**: `title`, `date`, `description`

### Automation with Hooks

Use git hooks for automation:

#### Pre-commit Hook

`.git/hooks/pre-commit`:

```bash
#!/bin/bash
# Run spellcheck before committing
aspell check posts/*.md
```

#### Post-commit Hook

`.git/hooks/post-commit`:

```bash
#!/bin/bash
# Automatically push after commit
git push origin main
```

Make hooks executable:
```bash
chmod +x .git/hooks/*
```

### Batch Operations

Process multiple posts at once:

1. **Select Multiple Posts**:
   - ⌘-click to select individual posts
   - ⇧-click to select range
   - ⌘A to select all

2. **Batch Actions**:
   - Change category
   - Add/remove tags
   - Update front matter
   - Commit all at once

### Templates and Snippets

#### Creating Templates

1. Create `_templates` folder in repository
2. Add template files:
   ```markdown
   ---
   title: "{{title}}"
   date: {{date}}
   author: {{author}}
   tags: []
   ---

   # {{title}}

   Introduction paragraph...
   ```

3. Use template: File → New from Template

#### Snippet Library

**Edit → Snippets** (⌘⇧K)

Create reusable snippets:

- **Code blocks** with standard imports
- **Callout boxes** for notes/warnings
- **Image galleries**
- **Common phrases**

Assign triggers for quick insertion.

## Settings and Preferences

**Git-Blogger → Preferences** (⌘,)

### General

- **Default Author**: Your name for new posts
- **Default Post Directory**: Where posts are created
- **Filename Format**: How post files are named
- **Date Format**: Display format for dates
- **Open Last Repository**: Reopen on launch
- **Auto-save Interval**: How often to auto-save

### Git

- **User Name**: Git commit author name
- **User Email**: Git commit author email
- **Default Branch**: Usually `main` or `master`
- **Auto-commit on Save**: Commit automatically when saving
- **Auto-push on Commit**: Push automatically after committing
- **Commit Message Template**: Default commit message format
- **GPG Signing**: Sign commits with GPG key

### Editor

- **Theme**: Light, Dark, or Custom
- **Font**: Editor font family
- **Font Size**: Editor font size (10-24pt)
- **Line Height**: Spacing between lines
- **Tab Size**: Spaces per tab (2, 4, or 8)
- **Show Line Numbers**: Display line numbers
- **Wrap Lines**: Soft wrap long lines
- **Highlight Current Line**: Highlight cursor line
- **Spell Check**: Enable spell checking

### Preview

- **Preview Theme**: Rendering style
- **Syntax Highlighting**: Code highlighting theme
- **Live Update**: Update as you type
- **Sync Scrolling**: Sync editor and preview scroll
- **Base URL**: For relative link resolution
- **Custom CSS**: Inject custom styles

### Media

- **Image Directory**: Where images are stored
- **Naming Convention**: How images are named
- **Organization**: Flat, by-post, or by-date
- **Optimization**: Automatic image optimization
- **Max Width/Height**: Image resize limits
- **JPEG Quality**: Compression level (1-100)

### Keyboard Shortcuts

Customize all keyboard shortcuts:

1. Find action in list
2. Click current shortcut
3. Press new key combination
4. Click "Save"

**Reset to Defaults**: Restore all shortcuts to defaults

### Advanced

- **Repository Scan Depth**: How deep to search for markdown files
- **File Extensions**: Which extensions are considered markdown
- **Performance**: Cache size and refresh intervals
- **Debug Mode**: Enable logging for troubleshooting
- **Experimental Features**: Beta features

## Tips and Tricks

### Productivity Tips

1. **Use Quick Open** (⌘P): Fastest way to navigate between posts
2. **Command Palette** (⌘⇧P): Access any feature by name
3. **Learn Shortcuts**: Invest time learning keyboard shortcuts
4. **Templates**: Create templates for recurring post types
5. **Snippets**: Build a library of reusable content
6. **Auto-save**: Enable auto-save to never lose work
7. **Distraction-Free Mode**: Use fullscreen for focused writing

### Writing Tips

1. **Write First, Edit Later**: Get ideas down, polish afterwards
2. **Use Markdown**: Embrace markdown - it's faster than formatting buttons
3. **Preview Often**: Check how your post will actually look
4. **Commit Frequently**: Small commits are easier to manage
5. **Descriptive Commits**: Future you will thank you
6. **Use Branches**: For major rewrites or experimental content

### Organization Tips

1. **Consistent Naming**: Use consistent file naming conventions
2. **Meaningful Tags**: Don't over-tag; be selective
3. **Category Strategy**: Plan categories in advance
4. **Regular Pruning**: Archive or delete old drafts
5. **Media Organization**: Keep assets folder tidy

## Getting Help

If you need assistance:

1. **Built-in Help**: Help → Git-Blogger Help
2. **Markdown Guide**: Help → Markdown Reference
3. **Keyboard Shortcuts**: Help → Keyboard Shortcuts
4. **[Troubleshooting Guide](Troubleshooting)**: Common issues
5. **GitHub Issues**: [Report bugs](https://github.com/fluhartyml/Git-Blogger/issues)
6. **Email Support**: [michael@fluharty.com](mailto:michael@fluharty.com)

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
