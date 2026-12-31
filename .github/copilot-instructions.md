# Instructions for AI agents

## Repository purpose and layout

This repository defines AWS infrastructure for the portfolio website and future applications. Shared account-level resources belong in `Foundation/`; application-specific resources belong in their own top-level application folder, such as `Portfolio/`. Deployment workflows live in `.github/workflows/`, and operating/architecture documentation lives in `docs/`.

Read [the infrastructure guide](../docs/infrastructure.md) before changing templates or deployment workflows.

## Change requirements

- **Every code change must update the relevant documentation in `docs/`.** This applies to CloudFormation templates and deployment workflows, including changes to parameters, outputs/exports, dependencies, and deployment order.
- Keep root `Readme.md` and this file in sync when repository structure or general contribution guidance changes.
- Keep resources in the folder matching their scope; avoid moving application-specific resources into `Foundation/`.
- Treat CloudFormation exported output names and imported values as cross-stack interfaces. Update all producers, consumers, and workflow parameters together when changing them.
- Preserve the existing deployment model unless the requested change calls for a deliberate update: workflows are manually dispatched, use the `AWS Production` environment and OIDC role assumption, and check out `main`.
- Do not add credentials or other secrets to templates, documentation, or workflow files. Refer to GitHub environment secrets/variables by name.
- Keep changes focused and follow the existing CloudFormation and workflow conventions.

## Validation and deployment safety

- Review the workflow inputs and stack dependencies alongside template edits.
- Validate template syntax and references with available tooling where practical; report validation that could not be run.
- Never trigger a production deployment unless explicitly requested. Describe any required GitHub environment configuration or deployment ordering in the documentation.
