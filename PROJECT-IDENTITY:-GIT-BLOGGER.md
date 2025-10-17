
Purpose: Personal GitHub account management (Mac) with mobile blog posting (iPhone)

Platform: Universal app - macOS + iOS in one project

Language: Swift/SwiftUI

Started: October 17, 2025

-----

CORE CONCEPT

Mac App:

- Full GitHub account management via API (repos, wiki, portfolio, blog)
- Comprehensive access to as much of GitHub account as API allows
- Heavy integration and maintenance
- User-controlled file storage locations (internal HDD or NAS)
- Settings stored in human-readable JSON format

iPhone App:

- Lightweight blog posting
- Rich text WYSIWYG editor (similar to GitHub issue editor)
- Inline photo picker
- Blog post tagging and sections
- Support for multiple simultaneous blogs (personal, business, portfolio)
- Lite maintenance and upkeep

-----

TECHNICAL APPROACH

GitHub Integration:

- GitHub API for primary operations
- Local backup copies of all content
- User chooses where backups are stored
- No sandbox restrictions - full filesystem access

File Storage:

- MacBook: Internal HDD
- Mac Mini: NAS (home server)
- User-configurable storage locations
- JSON settings files alongside content
- No database lock-in

Distribution:

- Self-distributed via GitHub repository
- NOT App Store sandboxed
- Open source for others to use

-----

THIS IS NOT

- InkwellBinary (clock app)
- InkwellJournal (journal app)
- NiteGard (BBS system)

-----

DEVELOPMENT PHILOSOPHY

MVP Scope: Build core functionality first, add features incrementally

Decision Making: Determine core vs future features as we design and build

Testing Environment: Three devices with different use patterns

- iPhone: Lite use and upkeep
- MacBook: Medium use and upkeep
- Mac Mini: Home server heavy integration

-----

NEXT STEPS

Define core v1.0 features
Design architecture for universal app
Plan GitHub API integration strategy
Establish file storage system