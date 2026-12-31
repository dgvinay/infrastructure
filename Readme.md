# Infrastructure

This repository contains AWS CloudFormation templates and GitHub Actions workflows for the shared infrastructure and hosted applications. The infrastructure is organized by scope:

- [`Foundation/`](Foundation/) contains account-level resources shared by applications.
- [`Portfolio/`](Portfolio/) contains resources used by the portfolio website and depends on foundation resources.
- [`.github/workflows/`](.github/workflows/) contains manually triggered deployment workflows.
- [`docs/`](docs/) describes the architecture, template placement, and deployment process.

See [Infrastructure layout and deployment](docs/infrastructure.md) before changing or deploying a template.

## Documentation requirement

Every infrastructure or workflow change must include a corresponding update to the documentation in `docs/`. Keep this README and the agent guidance in [`.github/copilot-instructions.md`](.github/copilot-instructions.md) aligned with any changes to repository structure or contribution practices.
