# CLAUDE.md - AI Assistant Guide for mixom

**Last Updated:** 2025-12-06
**Repository:** mixom/mixom
**Purpose:** This document provides comprehensive guidance for AI assistants working with this codebase.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Workflows](#development-workflows)
4. [Coding Conventions](#coding-conventions)
5. [Testing Guidelines](#testing-guidelines)
6. [Git Conventions](#git-conventions)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)

---

## Project Overview

### About mixom

[To be filled: Project description, purpose, and goals]

### Tech Stack

[To be filled as project develops]

- **Language(s):** TBD
- **Framework(s):** TBD
- **Build Tools:** TBD
- **Testing:** TBD
- **Package Manager:** TBD

### Key Dependencies

[To be filled: List major dependencies and their purposes]

---

## Repository Structure

```
mixom/
├── .git/                 # Git repository metadata
└── CLAUDE.md            # This file - AI assistant guidance
```

### Future Structure Expectations

As the project grows, typical structure might include:

```
mixom/
├── src/                 # Source code
├── tests/              # Test files
├── docs/               # Documentation
├── config/             # Configuration files
├── scripts/            # Build and utility scripts
├── package.json        # Project dependencies (if Node.js)
├── README.md           # User-facing documentation
└── CLAUDE.md          # AI assistant guidance
```

---

## Development Workflows

### Setting Up Development Environment

[To be filled: Steps to set up the project]

1. Clone the repository
2. Install dependencies
3. Configure environment variables
4. Run initial setup scripts

### Branch Strategy

- **Main/Master Branch:** Production-ready code
- **Feature Branches:** Named as `claude/<session-id>` for AI assistant work
- **Development Branch:** [To be determined]

### Code Review Process

[To be filled: PR review guidelines, approval requirements]

---

## Coding Conventions

### General Principles

1. **Simplicity First:** Avoid over-engineering. Only add what's necessary.
2. **Readability:** Code should be self-documenting. Add comments only for complex logic.
3. **Consistency:** Follow existing patterns in the codebase.
4. **Security:** Always validate external input. Avoid common vulnerabilities (XSS, SQL injection, etc.).

### Naming Conventions

[To be filled based on project language/framework]

- **Files:**
- **Variables:**
- **Functions/Methods:**
- **Classes:**
- **Constants:**

### Code Organization

[To be filled: Module organization, file structure patterns]

### Comments and Documentation

- Use comments sparingly - prefer self-explanatory code
- Document complex algorithms or business logic
- Keep comments up-to-date with code changes
- Use JSDoc/Docstrings for public APIs (if applicable)

---

## Testing Guidelines

### Test Structure

[To be filled when testing framework is chosen]

### Running Tests

```bash
# To be filled: Commands to run tests
```

### Writing Tests

[To be filled: Testing patterns, coverage requirements]

1. Write tests for new features
2. Update tests when modifying existing code
3. Ensure tests are isolated and repeatable
4. Aim for meaningful test coverage, not just high percentages

---

## Git Conventions

### Commit Messages

Follow conventional commit format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(auth): add user login functionality

Implement JWT-based authentication with secure token storage
and automatic refresh mechanism.

Closes #123
```

```
fix(api): handle null response from external service

Add proper error handling for edge case when service returns null
instead of expected data structure.
```

### Branch Naming

- Feature branches: `feature/<feature-name>`
- Bug fixes: `fix/<bug-description>`
- AI assistant branches: `claude/<session-id>`
- Experiments: `experiment/<experiment-name>`

### Pull Request Guidelines

1. Provide clear description of changes
2. Reference related issues
3. Include test results
4. Update documentation if needed
5. Ensure CI/CD passes

---

## Common Tasks

### Adding a New Feature

1. **Plan:** Understand requirements and design approach
2. **Branch:** Create feature branch from main
3. **Implement:** Write code following conventions
4. **Test:** Add and run tests
5. **Document:** Update relevant documentation
6. **Review:** Create PR and address feedback
7. **Merge:** Merge to main after approval

### Debugging Issues

1. **Reproduce:** Verify the issue can be consistently reproduced
2. **Isolate:** Narrow down the problematic code
3. **Research:** Check logs, error messages, and related code
4. **Fix:** Implement minimal fix addressing root cause
5. **Verify:** Test the fix thoroughly
6. **Prevent:** Consider adding tests to prevent regression

### Refactoring Code

1. **Understand:** Read and comprehend existing code
2. **Test:** Ensure existing tests pass before changes
3. **Small Steps:** Make incremental, testable changes
4. **Verify:** Run tests after each change
5. **No New Features:** Keep refactoring separate from feature work

---

## Troubleshooting

### Common Issues

[To be filled as common issues are discovered]

#### Issue: [Problem Description]

**Symptoms:**
- [Symptom 1]
- [Symptom 2]

**Solution:**
1. [Step 1]
2. [Step 2]

---

## AI Assistant Best Practices

### When Working on This Repository

1. **Always Read First:** Never propose changes to code you haven't read
2. **Use Tools Efficiently:** Leverage parallel tool calls when operations are independent
3. **Track Progress:** Use TodoWrite for multi-step tasks
4. **Minimal Changes:** Only modify what's necessary for the task
5. **Security Awareness:** Be vigilant about injection attacks, XSS, and other vulnerabilities
6. **No Over-Engineering:** Avoid adding features, abstractions, or error handling beyond requirements
7. **Clean Commits:** Create focused, well-described commits
8. **Test Before Commit:** Verify changes work as expected

### File Operations

- **Read** before editing
- **Edit** existing files rather than rewriting
- **Write** only for new files when absolutely necessary
- **Don't create** unnecessary documentation files

### Git Operations

- Always work on the designated branch: `claude/claude-md-miuvs8rqj7ty55rv-01C6hXVxVWVNZw7sivP4X1GX`
- Use `git push -u origin <branch-name>` for pushing
- Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s) on network failures
- Never force push to main/master

### Communication

- Be concise and direct
- Avoid emojis unless requested
- Focus on technical accuracy
- Provide objective guidance over validation

---

## Project Evolution

This document should be updated as the project grows. Key milestones to update:

- [ ] Initial project structure established
- [ ] Dependencies and tech stack finalized
- [ ] Testing framework configured
- [ ] CI/CD pipeline set up
- [ ] First production deployment
- [ ] Major architectural decisions

---

## Additional Resources

### Documentation

- [To be filled: Links to additional docs]

### External References

- [To be filled: Relevant external documentation]

### Team Contacts

- [To be filled: Contact information for project maintainers]

---

## Contributing

[To be filled: Guidelines for contributors]

### For AI Assistants

When making changes:
1. Read this document thoroughly
2. Understand the current project state
3. Follow established conventions
4. Update this document if you discover new patterns or conventions
5. Keep changes focused and minimal

### For Human Developers

[To be filled: Contribution guidelines for human developers]

---

**Note:** This is a living document. As the codebase evolves, this guide should be updated to reflect current practices, patterns, and conventions. AI assistants working on this repository should update this file when they discover new patterns or when significant changes are made to the project structure.
