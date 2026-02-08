# CLAUDE.md

This file provides guidance for AI assistants working with the ClaudeCapsuleer repository.

## Project Overview

ClaudeCapsuleer is a newly initialized project. The repository is in its early stages and does not yet contain source code, a build system, or tests. This document should be updated as the project evolves.

## Repository Structure

```
ClaudeCapsuleer/
├── CLAUDE.md          # AI assistant guidance (this file)
├── README.md          # Project readme
```

## Development Setup

No build system or dependencies are configured yet. Update this section when tooling is added.

## Commands

No commands are available yet. Document them here as they are introduced:

<!-- Example format:
- `npm install` — install dependencies
- `npm run build` — build the project
- `npm test` — run tests
- `npm run lint` — run linter
-->

## Code Style and Conventions

No code style or linting tools are configured yet. When they are added, document the rules here.

## Testing

No test framework is configured yet. When tests are added, document:
- How to run the full test suite
- How to run individual tests
- Any test naming conventions

## Git Conventions

- The default remote is `origin`
- Commits are signed with SSH
- Use clear, descriptive commit messages
- Branch names for Claude Code sessions follow the pattern `claude/<description>`

### Repository Naming SoP

All repositories under the ClaudeCapsuleer umbrella follow this naming standard:

- **Prefix**: `ClaudeCapsuleer-` for all related projects
- **Format**: Kebab-case — `ClaudeCapsuleer-<ShortDescriptiveName>`
- **No spaces, no underscores, no trailing "project"**

Examples:
- `ClaudeCapsuleer` — this root/first repository
- `ClaudeCapsuleer-ImageAnalysis`
- `ClaudeCapsuleer-ChatBot`
- `ClaudeCapsuleer-DataPipeline`

When creating a new repository, always apply this convention.

## Key Architectural Decisions

Document significant design choices here as the project develops.

## Common Pitfalls

Document gotchas and non-obvious behaviors here as they are discovered.
