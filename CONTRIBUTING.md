# Contributing Guidelines

## Commit Messages

This project follows the Conventional Commits specification combined with Jira work item references.

### Format

`<type>(<optional scope>): <Jira key> <description>`

### Commit Types

| Type | Description |
|---|---|
| feat | New functionality |
| fix | Bug fixes |
| chore | Maintenance and configuration |
| docs | Documentation changes |
| refactor | Code restructuring |
| test | Adding or updating tests |
| ci | CI/CD changes |
| build | Build system and dependency changes |
| perf | Performance improvements |
| style | Code formatting |

### Examples

- `chore: RPM-3 update .gitignore`
- `feat(docker): RPM-4 implement container monitoring`
- `fix(docker): RPM-5 handle connection timeout`

### Rules

- Include a valid Jira work item key.
- Write commit messages in English.
- Use the imperative mood.
- Keep descriptions concise and descriptive.
- Avoid unrelated changes within a single commit.

## Branch Naming

Use the following naming convention:

`<type>/<Jira key>-<description>`

Examples:

- `feature/RPM-4-container-monitoring`
- `fix/RPM-5-connection-timeout`
- `chore/RPM-3-repository-setup`