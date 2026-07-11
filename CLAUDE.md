# CLAUDE.md - Project Context & Conventions

## Project Overview

**FlyRank** - A frontend AI engineer demonstration project showcasing modern web development practices integrated with AI-assisted development workflows.

## Technology Stack

### Frontend
- **Runtime**: Node.js v24.15.0+
- **Package Manager**: npm v11.12.1+
- **Language**: JavaScript/TypeScript
- **Code Editor**: Visual Studio Code

### Development Tools
- **Version Control**: Git 2.54.0+
- **AI Assistant**: Claude (integrated in VS Code)

## Code Conventions

### Git Commit Format
We follow **Conventional Commits** format:
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting, missing semicolons, etc.)
- `refactor:` - Code refactoring without feature/fix changes
- `perf:` - Performance improvements
- `test:` - Test additions or modifications
- `chore:` - Build process, dependencies, tooling changes

**Example:**
```
feat(auth): add user authentication module

Implement JWT-based authentication with login and logout endpoints.
- Add auth middleware
- Create login/logout routes
- Add password encryption

Closes #42
```

### File Organization
```
flyrank/
├── src/                  # Source code
│   ├── components/       # React/UI components
│   ├── utils/            # Utility functions
│   └── index.js          # Entry point
├── public/               # Static assets
├── docs/                 # Documentation
├── README.md             # Project readme
├── CLAUDE.md             # This file
├── LICENSE               # MIT License
├── .gitignore            # Git ignore rules
└── package.json          # Dependencies
```

### Code Style
- Use 2-space indentation
- Use meaningful variable names
- Write clear comments for complex logic
- Keep functions small and focused
- Use ESLint for code linting (when configured)

## AI Development Workflow

This project integrates with Claude for:
1. **Code generation** - Creating boilerplate and complex functions
2. **Code review** - Critiquing implementation and suggesting improvements
3. **Documentation** - Writing clear README and API docs
4. **Debugging** - Helping diagnose and fix issues
5. **Refactoring** - Improving code quality and maintainability

## Branch Strategy

- `main` - Production-ready code
- `develop` - Development branch for features
- `feature/*` - Feature branches (e.g., `feature/auth`)
- `fix/*` - Bug fix branches (e.g., `fix/login-issue`)

## Getting Help

For AI-assisted development in VS Code, use the Copilot Chat panel to:
- Ask for code explanations
- Request refactoring suggestions
- Get bug fixes
- Review documentation

---

Last Updated: 2026-07-11
Author: rachakondaruthvikchary
