# Commit Message Guide

This document defines the commit message conventions for this project.

## Format

All commit messages follow the format:

```
<type>(<scope>): <description>

[optional body]
```

## Components

### Type

The type indicates the kind of change being made:

- `feat` - New feature or functionality
- `fix` - Bug fix or correction
- `docs` - Documentation changes
- `style` - Formatting, whitespace (no code change)
- `refactor` - Code restructuring without behavior change
- `test` - Adding or updating tests
- `chore` - Maintenance tasks, dependencies

### Scope

The scope identifies the area of the project affected:

- `guide` - Thesis guide content
- `docs` - Documentation files
- `templates` - Template documents
- `workflow` - Process or tooling changes

### Description

The description is a concise summary of the change (under 50 characters):

- Use imperative mood ("add" not "added")
- Do not end with a period
- Be specific but concise

## Examples

### Adding new content
```
feat(guide): add phase 5 data presentation section
```

### Fixing documentation
```
fix(docs): correct citation format in chapter 7
```

### Refactoring structure
```
refactor(guide): reorganize quick reference cards by phase
```

### Updating templates
```
feat(templates): add project proposal checklist template
```

### Documentation changes
```
docs: update README with new repository structure
```

## Rules

1. **Be specific** - The message should clearly indicate what changed
2. **Be concise** - Keep the subject line under 50 characters
3. **Use imperative mood** - "Add feature" not "Added feature"
4. **Reference work items** - Include issue numbers if applicable

## When to Commit

- Commit after completing each phase of the thesis guide
- Commit documentation updates separately from content changes
- Commit template changes separately from main documents
- Commit fixes immediately after identifying the issue

## Bad Examples

### Too vague
```
fix: stuff
```

### Not descriptive
```
feat(guide): changes
```

### Wrong format
```
Updated the thesis guide document with new content about methods
```

## Good Examples

### Content addition
```
feat(guide): add methodology selection matrix to phase 3
```

### Documentation
```
docs(readme): add quick start section with navigation guide
```

### Template creation
```
feat(templates): create project proposal checklist template
```

### Bug fix
```
fix(guide): correct typo in objective quality checklist
```

## Reference

This commit guide is based on the Conventional Commits specification.