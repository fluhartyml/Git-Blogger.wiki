# Getting Started with Git-Blogger

This guide will help you install Git-Blogger, configure your first blog repository, and publish your first post.

## Prerequisites

Before installing Git-Blogger, ensure you have:

- **macOS 11.0 or later**: Git-Blogger is built specifically for macOS
- **Git installed**: Git-Blogger requires git to be available on your system
  - Check by running `git --version` in Terminal
  - If not installed, download from [git-scm.com](https://git-scm.com/) or install via Homebrew: `brew install git`
- **Git configured**: Your git identity should be set up
  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "your.email@example.com"
  ```
- **Disk Space**: Approximately 50MB for the application

## Installation

### Option 1: Download Release (Recommended)

1. Visit the [Git-Blogger Releases](https://github.com/fluhartyml/Git-Blogger/releases) page
2. Download the latest `.dmg` file
3. Open the downloaded `.dmg` file
4. Drag **Git-Blogger.app** to your Applications folder
5. Launch Git-Blogger from Applications or Spotlight

### Option 2: Build from Source

If you prefer to build from source or want to contribute:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/fluhartyml/Git-Blogger.git
   cd Git-Blogger
   ```

2. **Open in Xcode**:
   ```bash
   open "Git Blogger.xcodeproj"
   ```

3. **Build and run**:
   - Select the "Git Blogger" scheme
   - Choose your target Mac
   - Click Run (⌘R) or Product → Run

For detailed build instructions, see the [Development Guide](Development).

## First Launch

When you first launch Git-Blogger:

1. **Security Prompt**: macOS may display a security warning for apps from unidentified developers
   - Go to System Preferences → Security & Privacy → General
   - Click "Open Anyway" next to the Git-Blogger message

2. **Permissions**: Git-Blogger may request permissions for:
   - **File Access**: To read and write blog posts and git repositories
   - **Network**: For git operations (clone, push, pull)

3. **Welcome Screen**: You'll see the Git-Blogger welcome screen with options to:
   - Create a new blog repository
   - Open an existing repository
   - Clone a remote repository

## Setting Up Your First Blog

### Option A: Create a New Blog Repository

1. Click **"New Repository"** on the welcome screen
2. Choose a location for your blog (e.g., `~/Documents/my-blog`)
3. Enter your blog name (this will be the repository name)
4. Click **"Create"**

Git-Blogger will:
- Initialize a new git repository at the specified location
- Create a default directory structure
- Add a sample post to get you started
- Create a `.gitignore` file with sensible defaults

### Option B: Open an Existing Repository

If you already have a blog in a git repository:

1. Click **"Open Repository"** on the welcome screen
2. Navigate to your existing blog repository
3. Select the repository folder and click **"Open"**

Git-Blogger will detect your existing posts and display them in the post list.

### Option C: Clone a Remote Repository

To work with a blog hosted on GitHub, GitLab, or another git service:

1. Click **"Clone Repository"** on the welcome screen
2. Enter the repository URL (e.g., `https://github.com/username/blog.git`)
3. Choose a local destination folder
4. Enter your credentials if required
5. Click **"Clone"**

Git-Blogger will clone the repository and open it for editing.

## Repository Structure

Git-Blogger works best with a standard blog repository structure:

```
my-blog/
├── posts/              # Your blog posts (markdown files)
│   ├── 2025-11-07-first-post.md
│   └── 2025-11-06-hello-world.md
├── drafts/             # Unpublished drafts
│   └── work-in-progress.md
├── assets/             # Images, videos, and other media
│   └── images/
├── .git/               # Git repository data (managed by git)
└── .gitignore          # Files to ignore in version control
```

**Note**: Git-Blogger is flexible and works with various structures. The above is just a recommendation.

## Creating Your First Post

1. **New Post**: Click the **"New Post"** button (⌘N) or File → New Post
2. **Enter Metadata**: Fill in the post details:
   - **Title**: Your post title
   - **Date**: Publication date (defaults to today)
   - **Slug**: URL-friendly version of the title (auto-generated)
   - **Categories/Tags**: Optional organization metadata
3. **Write Content**: Use the markdown editor to write your post
   - Markdown syntax highlighting is provided
   - Live preview shows rendered output
4. **Add Images**: Drag and drop images directly into the editor
   - Images are automatically copied to your assets folder
   - Proper markdown image syntax is inserted

## Saving and Committing

Git-Blogger treats saves and commits as separate operations:

### Save Draft

- **⌘S** or File → Save
- Saves your post to the file system without committing to git
- Useful for work-in-progress content

### Commit Changes

- **⌘⇧S** or File → Commit Changes
- Opens the commit dialog:
  - Review changed files
  - Write a commit message
  - Optionally commit multiple posts at once
- Creates a git commit with your changes

### Push to Remote

- **⌘⇧P** or File → Push to Remote
- Pushes all local commits to your remote repository (e.g., GitHub)
- Ensures your blog is backed up and published

## Configuration

Access Git-Blogger preferences (⌘,) to configure:

### General Settings

- **Default Author**: Your name for post metadata
- **Default Directory**: Where new posts are created
- **Date Format**: How dates are formatted in filenames

### Git Settings

- **Auto-commit on Save**: Automatically commit when saving (optional)
- **Commit Message Template**: Default commit message format
- **Auto-push**: Automatically push after committing (optional)

### Editor Settings

- **Theme**: Light or dark editor theme
- **Font**: Editor font family and size
- **Markdown Dialect**: GitHub Flavored, CommonMark, etc.
- **Preview Style**: How the preview pane is rendered

### Repository Settings

- **Default Branch**: Usually `main` or `master`
- **Remote Name**: Usually `origin`
- **Remote URL**: Your remote repository URL

## Next Steps

Now that you're set up, explore these guides:

- **[User Guide](User-Guide)**: Learn all of Git-Blogger's features in depth
- **[Features](Features)**: Discover what Git-Blogger can do
- **[Troubleshooting](Troubleshooting)**: Solutions to common issues

## Quick Tips

- **Keyboard Shortcuts**: Learn them! Git-Blogger is designed for keyboard efficiency
- **Markdown Reference**: Press **⌘?** for a quick markdown syntax guide
- **Template Posts**: Create a `_templates` folder for post templates
- **Git Integration**: Use your favorite git GUI alongside Git-Blogger
- **Backup**: Your git repository is your backup - push regularly!

## Getting Help

If you encounter issues:

1. Check the [Troubleshooting Guide](Troubleshooting)
2. Review [GitHub Issues](https://github.com/fluhartyml/Git-Blogger/issues)
3. Email support: [michael@fluharty.com](mailto:michael@fluharty.com)

Happy blogging!

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
