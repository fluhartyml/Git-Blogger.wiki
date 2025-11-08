# Troubleshooting

This guide helps you diagnose and resolve common issues with Git-Blogger.

## Table of Contents

1. [Installation Issues](#installation-issues)
2. [Git Operations](#git-operations)
3. [File Operations](#file-operations)
4. [Editor Issues](#editor-issues)
5. [Performance Problems](#performance-problems)
6. [Sync Issues](#sync-issues)
7. [Build Issues](#build-issues)
8. [Getting Help](#getting-help)

## Installation Issues

### macOS Security Warning

**Problem**: "Git-Blogger can't be opened because it is from an unidentified developer"

**Solution**:
1. Open **System Preferences** → **Security & Privacy**
2. Click the **General** tab
3. Click **Open Anyway** next to the Git-Blogger message
4. Click **Open** in the confirmation dialog

**Alternative**:
```bash
# Remove quarantine attribute
xattr -d com.apple.quarantine "/Applications/Git Blogger.app"
```

### App Won't Launch

**Problem**: Git-Blogger crashes immediately on launch

**Solutions**:

1. **Check macOS Version**:
   - Requires macOS 11.0 or later
   - Check version: Apple Menu → About This Mac

2. **Reset Preferences**:
   ```bash
   # Delete preference file
   rm ~/Library/Preferences/com.fluharty.Git-Blogger.plist
   ```

3. **Check Console Logs**:
   - Open Console.app
   - Search for "Git Blogger"
   - Look for error messages

4. **Reinstall**:
   - Delete Git-Blogger.app
   - Empty trash
   - Download fresh copy
   - Reinstall

### Missing Permissions

**Problem**: Git-Blogger can't access files or repositories

**Solution**:
1. Open **System Preferences** → **Security & Privacy**
2. Click **Privacy** tab
3. Select **Full Disk Access**
4. Add Git-Blogger to the list
5. Restart Git-Blogger

## Git Operations

### Authentication Failed

**Problem**: "Authentication failed" when pushing or pulling

**Solutions**:

#### HTTPS Authentication

1. **Use Personal Access Token** (not password):
   - GitHub: Settings → Developer settings → Personal access tokens
   - Create token with `repo` scope
   - Use token instead of password

2. **Update Git Credentials**:
   ```bash
   # Remove old credentials
   git credential-osxkeychain erase
   host=github.com
   protocol=https

   # Git will prompt for credentials on next operation
   ```

3. **Configure Credential Helper**:
   ```bash
   git config --global credential.helper osxkeychain
   ```

#### SSH Authentication

1. **Generate SSH Key** (if you don't have one):
   ```bash
   ssh-keygen -t ed25519 -C "your.email@example.com"
   ```

2. **Add Key to SSH Agent**:
   ```bash
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   ```

3. **Add Public Key to GitHub**:
   - Copy public key: `cat ~/.ssh/id_ed25519.pub`
   - GitHub: Settings → SSH and GPG keys → New SSH key
   - Paste and save

4. **Test Connection**:
   ```bash
   ssh -T git@github.com
   ```

### Merge Conflicts

**Problem**: Merge conflicts when pulling or merging branches

**Solution**:

1. **Using Git-Blogger**:
   - Conflict resolution dialog appears automatically
   - For each conflict:
     - Review "Current" (your version)
     - Review "Incoming" (remote version)
     - Choose: Accept Current, Accept Incoming, or Manual Edit
   - Save and commit

2. **Using Command Line**:
   ```bash
   # View conflicted files
   git status

   # Edit files to resolve conflicts
   # Remove conflict markers: <<<<<<<, =======, >>>>>>>

   # Mark as resolved
   git add <file>

   # Complete merge
   git commit
   ```

3. **Aborting Merge**:
   ```bash
   git merge --abort
   ```

### Detached HEAD State

**Problem**: "You are in 'detached HEAD' state"

**Explanation**: You're not on a branch, but at a specific commit.

**Solution**:

1. **Create New Branch** (to keep work):
   ```bash
   git checkout -b new-branch-name
   ```

2. **Return to Branch** (discard changes):
   ```bash
   git checkout main
   ```

### Uncommitted Changes Blocking Pull

**Problem**: "Cannot pull: You have unstaged changes"

**Solutions**:

1. **Commit Changes**:
   ```bash
   git add .
   git commit -m "Save work in progress"
   git pull
   ```

2. **Stash Changes**:
   ```bash
   git stash
   git pull
   git stash pop
   ```

3. **Discard Changes** (careful!):
   ```bash
   git reset --hard
   git pull
   ```

### Push Rejected

**Problem**: "Updates were rejected because the remote contains work that you do not have locally"

**Solution**:

1. **Pull First**:
   ```bash
   git pull --rebase origin main
   git push
   ```

2. **If Conflicts**:
   - Resolve conflicts
   - Continue rebase: `git rebase --continue`
   - Push: `git push`

3. **Force Push** (only if you're certain!):
   ```bash
   # WARNING: This overwrites remote history
   git push --force-with-lease
   ```

### Repository Corruption

**Problem**: Git reports repository corruption

**Solution**:

1. **Verify Repository**:
   ```bash
   git fsck --full
   ```

2. **Recover from Backup**:
   - If you have remote: `git clone <url> <new-folder>`
   - Copy posts from corrupted repo to new clone

3. **Nuclear Option** - Reinitialize:
   ```bash
   # Backup your posts first!
   rm -rf .git
   git init
   git add .
   git commit -m "Reinitialize repository"
   git remote add origin <url>
   git push -u origin main --force
   ```

## File Operations

### File Not Found

**Problem**: "File not found" error when opening post

**Solutions**:

1. **Refresh Repository**:
   - File → Refresh Repository (⌘R)
   - Or close and reopen repository

2. **Check File Location**:
   - Verify file exists in Finder
   - Ensure file is in repository directory

3. **Check File Permissions**:
   ```bash
   ls -la /path/to/file
   # Should be readable by your user
   ```

4. **Repair File Path**:
   - If file was moved outside Git-Blogger
   - Use git to track the move:
     ```bash
     git add -A
     git commit -m "Update file locations"
     ```

### Save Failed

**Problem**: "Failed to save post" error

**Solutions**:

1. **Check Disk Space**:
   - Ensure adequate free space
   - Clean up if needed

2. **Check Permissions**:
   ```bash
   # Check if directory is writable
   ls -ld /path/to/posts

   # Fix permissions if needed
   chmod u+w /path/to/posts
   ```

3. **Check File Lock**:
   - Close other applications using the file
   - Check for `.swp` files (vim/emacs locks)

4. **Save As**:
   - Use File → Save As to save with new name
   - Delete problematic file
   - Rename new file

### Encoding Issues

**Problem**: Special characters display incorrectly

**Solutions**:

1. **Ensure UTF-8 Encoding**:
   - Git-Blogger uses UTF-8 by default
   - Convert files if needed:
     ```bash
     iconv -f ISO-8859-1 -t UTF-8 oldfile.md > newfile.md
     ```

2. **Check Git Configuration**:
   ```bash
   git config --global core.quotePath false
   git config --global i18n.commitEncoding utf-8
   git config --global i18n.logOutputEncoding utf-8
   ```

## Editor Issues

### Preview Not Updating

**Problem**: Preview pane doesn't update as you type

**Solutions**:

1. **Check Live Preview Setting**:
   - Preferences → Preview → Live Update
   - Ensure it's enabled

2. **Toggle Preview**:
   - ⌘⇧V to hide
   - ⌘⇧V to show again

3. **Restart Git-Blogger**

4. **Check Performance Settings**:
   - Preferences → Advanced → Preview Refresh Rate
   - Increase if set too low

### Syntax Highlighting Not Working

**Problem**: Markdown syntax not highlighted

**Solutions**:

1. **Check File Extension**:
   - Must be `.md`, `.markdown`, or `.mdown`
   - Rename if needed

2. **Check Editor Settings**:
   - Preferences → Editor → Syntax Highlighting
   - Ensure enabled

3. **Reset Editor Theme**:
   - Preferences → Editor → Theme
   - Switch to different theme
   - Switch back

### Slow Typing

**Problem**: Editor lags when typing

**Solutions**:

1. **Disable Live Preview**:
   - Preferences → Preview → Live Update: Off
   - Update preview manually with ⌘⇧V

2. **Reduce File Size**:
   - Split large posts into smaller files
   - Move images to separate files

3. **Close Other Applications**:
   - Free up system resources

4. **Check Activity Monitor**:
   - Look for high CPU usage
   - Report if Git-Blogger is using excessive resources

### Markdown Not Rendering Correctly

**Problem**: Markdown renders differently than expected

**Solutions**:

1. **Check Markdown Dialect**:
   - Preferences → Editor → Markdown Dialect
   - Switch between GitHub Flavored, CommonMark, etc.

2. **Check for Syntax Errors**:
   - Missing closing backticks
   - Incorrect heading levels
   - Unclosed code blocks

3. **Use Different Preview Style**:
   - Preferences → Preview → Preview Style
   - Try different rendering engines

4. **Test in External Tool**:
   - Copy markdown to online renderer
   - Compare output

## Performance Problems

### Slow Startup

**Problem**: Git-Blogger takes long time to launch

**Solutions**:

1. **Check Repository Size**:
   - Large repositories (1000+ posts) take longer
   - Consider splitting into multiple repositories

2. **Disable Auto-load Last Repository**:
   - Preferences → General → Open Last Repository: Off

3. **Clean Git Repository**:
   ```bash
   git gc --aggressive --prune=now
   ```

4. **Reset Derived Data**:
   ```bash
   rm -rf ~/Library/Caches/com.fluharty.Git-Blogger
   ```

### High Memory Usage

**Problem**: Git-Blogger uses excessive memory

**Solutions**:

1. **Close Unused Posts**:
   - Close tabs for posts you're not editing

2. **Disable Preview**:
   - Toggle off preview (⌘⇧V) when not needed

3. **Restart Git-Blogger**:
   - Quit and relaunch to clear memory

4. **Check for Memory Leak**:
   - If memory continually increases
   - Report issue with details

### Slow Search

**Problem**: Searching posts is slow

**Solutions**:

1. **Rebuild Search Index**:
   - Repository → Rebuild Index

2. **Limit Search Scope**:
   - Use Advanced Search filters
   - Search in specific categories/tags

3. **Reduce Repository Size**:
   - Archive old posts
   - Split into multiple repositories

## Sync Issues

### Behind Remote

**Problem**: Status shows "Behind remote by X commits"

**Solution**:
```bash
git pull origin main
```

Or in Git-Blogger: File → Pull (⌘⇧L)

### Ahead of Remote

**Problem**: Status shows "Ahead of remote by X commits"

**Solution**:
```bash
git push origin main
```

Or in Git-Blogger: File → Push (⌘⇧P)

### Diverged Branches

**Problem**: "Your branch and origin/main have diverged"

**Solutions**:

1. **Rebase** (preferred):
   ```bash
   git pull --rebase origin main
   git push
   ```

2. **Merge**:
   ```bash
   git pull origin main
   # Resolve conflicts if any
   git push
   ```

### Remote Connection Timeout

**Problem**: Operations timeout connecting to remote

**Solutions**:

1. **Check Internet Connection**

2. **Check Remote URL**:
   ```bash
   git remote -v
   # Ensure URL is correct
   ```

3. **Update Remote URL**:
   ```bash
   git remote set-url origin <new-url>
   ```

4. **Increase Timeout**:
   ```bash
   git config --global http.postBuffer 524288000
   git config --global http.lowSpeedLimit 0
   git config --global http.lowSpeedTime 999999
   ```

## Build Issues

### Build Failed in Xcode

**Problem**: Build errors when compiling from source

**Solutions**:

1. **Clean Build Folder**:
   - Product → Clean Build Folder (⌘⇧K)
   - Build again

2. **Update Xcode**:
   - Ensure you have latest Xcode
   - Check minimum version requirement

3. **Delete Derived Data**:
   ```bash
   rm -rf ~/Library/Developer/Xcode/DerivedData
   ```

4. **Reset Package Dependencies**:
   - File → Packages → Reset Package Caches
   - File → Packages → Update to Latest Package Versions

### Signing Issues

**Problem**: Code signing errors

**Solutions**:

1. **Select Development Team**:
   - Project settings → Signing & Capabilities
   - Select your team

2. **Automatic Signing**:
   - Enable "Automatically manage signing"

3. **Create Certificate**:
   - Xcode → Preferences → Accounts
   - Select team → Manage Certificates
   - Create certificate if needed

## Common Error Messages

### "Repository not found"

**Cause**: Invalid repository path or permissions issue

**Fix**:
1. Verify path exists
2. Check read permissions
3. Ensure it's a valid git repository (contains `.git` folder)

### "The file has been modified externally"

**Cause**: File changed outside Git-Blogger

**Fix**:
1. Click "Reload" to load external changes
2. Or click "Keep Current" to use your version
3. Or manually merge changes

### "Cannot create commit with empty message"

**Cause**: Tried to commit without message

**Fix**:
1. Enter a commit message
2. Or cancel the commit

### "Untracked files would be overwritten"

**Cause**: Pull would overwrite files not in git

**Fix**:
```bash
# Add files to git
git add .
git commit -m "Add untracked files"

# Or remove files
rm <file>

# Then pull
git pull
```

## Data Recovery

### Recover Deleted Post

If you accidentally deleted a post:

1. **Check Git History**:
   ```bash
   git log --all --full-history -- path/to/post.md
   ```

2. **Restore from Commit**:
   ```bash
   git checkout <commit-hash> -- path/to/post.md
   ```

3. **Restore from Trash**:
   - Check macOS Trash
   - Restore if available

### Recover Lost Commits

If commits are missing:

1. **Check Reflog**:
   ```bash
   git reflog
   ```

2. **Recover Commit**:
   ```bash
   git cherry-pick <commit-hash>
   ```

### Recover from Crash

If Git-Blogger crashed:

1. **Auto-saved Drafts**:
   - Check: `~/Library/Application Support/Git Blogger/AutoSave/`
   - Recover most recent auto-saves

2. **Temporary Files**:
   - Check: `/tmp/GitBlogger/`
   - May contain unsaved changes

## Diagnostic Tools

### Enable Debug Mode

1. Preferences → Advanced → Debug Mode
2. Restart Git-Blogger
3. Detailed logs written to:
   ```
   ~/Library/Logs/Git Blogger/
   ```

### Collect Diagnostic Info

For bug reports, collect:

1. **Version Info**:
   - Git-Blogger → About Git-Blogger
   - Note version number

2. **System Info**:
   ```bash
   sw_vers
   ```

3. **Git Version**:
   ```bash
   git --version
   ```

4. **Error Logs**:
   - Console.app → Search "Git Blogger"
   - Export logs

5. **Repository Info**:
   ```bash
   git status
   git log --oneline -10
   git remote -v
   ```

## Getting Help

If these solutions don't resolve your issue:

### Before Reporting

1. Update to latest version
2. Search existing [GitHub Issues](https://github.com/fluhartyml/Git-Blogger/issues)
3. Try on different repository (isolate issue)
4. Collect diagnostic information

### Reporting Issues

Create a [GitHub Issue](https://github.com/fluhartyml/Git-Blogger/issues/new) with:

- **Description**: What happened vs. what you expected
- **Steps to Reproduce**: Exact steps to trigger issue
- **Environment**:
  - Git-Blogger version
  - macOS version
  - Git version
- **Logs**: Relevant error messages or logs
- **Screenshots**: If applicable

### Getting Support

- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: Questions and discussions
- **Email**: [michael@fluharty.com](mailto:michael@fluharty.com)

### Emergency Recovery

If Git-Blogger is completely broken:

1. **Backup Your Work**:
   - Copy entire repository folder to safe location

2. **Access Posts Directly**:
   - Posts are plain markdown files
   - Edit with any text editor
   - Commit with git command line

3. **Reinstall Git-Blogger**:
   - Delete app
   - Download fresh copy
   - Reinstall

Your posts are safe in git - Git-Blogger is just an interface!

-----

[Portfolio](https://fluhartyml.github.io) • [GitHub](https://github.com/fluhartyml) • [Email](mailto:michael@fluharty.com) • [EULA](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

Licensed under GPL v3 - Share and share alike with attribution required

-----
