# Contributing to Yivic Laravel Foundation

Thank you for your interest in contributing to Yivic Laravel Foundation.

This guide establishes development conventions and contribution workflows
to maintain code quality, consistency, and long-term maintainability.

## Getting Started

1. Fork the repository if you are an external contributor.
2. Clone the repository to your local development environment.
3. Switch to the `develop` branch.
4. Create a dedicated branch for your changes.
5. Follow the project's coding conventions.
6. Submit a pull request targeting `develop`.

## Branching Strategy

The project uses a structured branching workflow.

| Branch | Purpose |
| --- | --- |
| `main` | Stable, release-ready versions. |
| `develop` | Active development and feature integration. |
| `feat/*` | New features and modules. |
| `fix/*` | Bug fixes and corrections. |
| `hotfix/*` | Urgent production fixes. |
| `refactor/*` | Code and architecture improvements. |
| `docs/*` | Documentation improvements. |
| `test/*` | Testing improvements. |
| `chore/*` | Maintenance and configuration. |
| `release/*` | Release preparation and stabilization. |

Development branches should generally be created from `develop`.

## Coding Standards

Contributions should follow these principles:

- Follow established Laravel and PHP coding conventions.
- Follow PSR-4 autoloading and PSR-12 coding standards where applicable.
- Maintain a modular and extensible architecture.
- Apply separation of concerns and single responsibility principles.
- Prefer dependency injection over tightly coupled implementations.
- Avoid unnecessary code duplication.
- Preserve backward compatibility whenever possible.
- Write clear, readable, and maintainable code.
- Document public APIs and complex implementation decisions.

## Commit Message Conventions

The project follows the Conventional Commits specification.

### Format

    <type>(<scope>): <description>

### Commit Types

| Type | Purpose |
| --- | --- |
| `feat` | Introduce new functionality. |
| `fix` | Correct a defect. |
| `docs` | Update documentation. |
| `style` | Make formatting-only changes. |
| `refactor` | Improve existing code without changing behavior. |
| `perf` | Improve performance. |
| `test` | Add or update tests. |
| `build` | Update build configuration or dependencies. |
| `ci` | Update continuous integration workflows. |
| `chore` | Perform general maintenance. |
| `revert` | Revert a previous change. |

### Examples

    feat(auth): implement authentication module
    fix(database): correct transaction handling
    refactor(core): simplify service registration
    docs: update installation instructions
    test(auth): add authentication tests
    chore: update development configuration

See https://www.conventionalcommits.org/ for more information.

## Pull Request Guidelines

Before submitting a pull request:

- Ensure the changes are focused on a specific task.
- Use a descriptive pull request title.
- Explain the purpose and scope of the changes.
- Reference related issues when applicable.
- Test the changes before submission.
- Include regression tests when applicable.
- Update relevant documentation.
- Avoid unrelated modifications.
- Ensure no sensitive information is included.
- Target the `develop` branch unless otherwise specified.

### Pull Request Template

    ## Overview

    Describe the purpose of the pull request.

    ## Changes

    - Describe the implemented changes.

    ## Testing

    Describe how the changes were verified.

    ## Related Issues

    Reference related issues when applicable.

## Testing

Contributors should verify that their changes work as expected.

- Run the relevant automated tests when available.
- Add tests for new functionality where applicable.
- Include regression tests for bug fixes.
- Avoid disabling or weakening existing tests.
- Ensure existing functionality is not unintentionally affected.

Project-specific testing instructions will be documented as the
foundation evolves.

## Security Guidelines

Security is a fundamental requirement of Yivic Laravel Foundation.

- Never commit passwords, API keys, tokens, or other credentials.
- Keep sensitive configuration outside version control.
- Validate and sanitize untrusted input as appropriate.
- Follow the principle of least privilege.
- Use secure defaults for new features.
- Avoid weakening existing security mechanisms.
- Report security vulnerabilities privately rather than through public issues.

## Documentation

Documentation should remain consistent with the implementation.

- Write clear and concise explanations.
- Update documentation when public behavior changes.
- Provide examples where they improve understanding.
- Avoid documenting unimplemented functionality as completed.

## Code Review

All contributions are subject to review for:

- Correctness
- Security
- Code quality
- Maintainability
- Performance
- Architectural consistency
- Backward compatibility
- Test coverage

Changes may require revisions before they are accepted.

## Licensing

By contributing to this project, you agree that your contributions
will be licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.