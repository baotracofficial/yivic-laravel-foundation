# Yivic Laravel Foundation

Yivic Laravel Foundation — A modular, scalable, and extensible foundation for building enterprise-grade web applications.

## Key Features

- **Modular Architecture** – Organized by feature/module so components stay decoupled, reusable, and easy to maintain across projects.
- **Performance Optimized** – Designed to support faster bootstrapping, cleaner service loading, and scalable growth.
- **Developer Experience** – Consistent conventions and structure designed to speed up building new sites on top of the Yivic ecosystem.
- **Extensible by Design** – Easy to plug in custom packages, themes, or project-specific modules without touching the core.

## Purpose

Instead of rebuilding common setup and architectural patterns for every new Laravel site, `yivic-laravel-foundation` serves as the standardized starting point and shared backbone for Yivic.

## Branching Strategy

The project follows a structured branching workflow to maintain stability, consistency, and development efficiency.

| Branch | Purpose |
| --- | --- |
| `main` | Stable, release-ready versions. |
| `develop` | Active development and feature integration. |
| `feat/*` | New features and modules. |
| `fix/*` | Bug fixes and corrections. |
| `hotfix/*` | Urgent fixes for production releases. |
| `refactor/*` | Code and architecture improvements. |
| `docs/*` | Documentation improvements. |
| `test/*` | Automated tests and testing improvements. |
| `chore/*` | Project maintenance and configuration. |
| `release/*` | Release preparation and stabilization. |

### Development Workflow

1. Create a development branch from `develop`.
2. Implement changes using clear and descriptive commit messages.
3. Open a pull request targeting `develop`.
4. Review and validate changes before merging.
5. Prepare stable versions using a `release/*` branch.
6. Integrate stable releases into `main`.
7. Synchronize release changes back into `develop`.

Hotfix branches should be created from `main` and merged back into both `main` and `develop` to keep them synchronized.

## Status

Work in progress — foundational modules and conventions are being added iteratively.

## License

MIT License © 2026 [Trac Nguyen](https://github.com/baotracofficial)
