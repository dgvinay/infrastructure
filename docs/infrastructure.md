# Infrastructure layout and deployment

This repository provisions AWS resources using CloudFormation templates (CFTs). Templates are grouped by the scope of the resources they create, and GitHub Actions workflows deploy them as named CloudFormation stacks.

## Repository layout

| Path | Responsibility |
| --- | --- |
| `Foundation/` | Shared, account-level resources used by more than one application. |
| `Portfolio/` | Resources specific to the portfolio application. These may import outputs exported by foundation stacks. |
| `.github/workflows/` | Manually triggered GitHub Actions workflows that deploy the templates. |
| `docs/` | Architecture, placement, and operating documentation. |

Keep application-specific resources in that application's folder; do not put them in `Foundation/` just because they are infrastructure. Put a resource in `Foundation/` only when it is intentionally shared. Add a separate top-level application folder and deployment workflow as other applications are introduced.

## Current templates and stack dependencies

### Foundation

`Foundation/certificate.yaml` creates an AWS Certificate Manager certificate for `*.dvinay.in`, using DNS validation for the root domain. Its `HostedZoneId` parameter is supplied by the foundation deployment workflow. It exports the certificate ARN as `<stack-name>-CertificateArn`, where the stack name comes from the `DOMAIN_CERTIFICATE_STACK_NAME` repository environment variable.

### Portfolio

The production portfolio deployment runs two templates in order:

1. `Portfolio/portfolio-s3.yaml` creates the portfolio S3 bucket. The bucket name is the AWS account ID prefixed to the `PortfolioCodeBucketName` parameter. Public access is blocked. The stack exports its bucket name, ARN, and domain name using the stack name plus `PortfolioBucketName`, `PortfolioBucketArn`, and `PortfolioBucketDomainName`.
2. `Portfolio/cloudfront-distribution.yaml` creates the CloudFront origin access control and distribution, grants the distribution read access to the S3 bucket, and creates the Route 53 alias record for `www.dvinay.in`. It imports the S3 outputs from the first stack and the certificate ARN from the foundation certificate stack. It uses the supplied hosted zone IDs for Route 53 and CloudFront.

The exported output names and stack-name parameters form cross-stack contracts. If changing an output/export or parameter name, update every importer and the relevant workflow in the same change.

### Portfolio staging

Staging uses separate infrastructure from production and requires its own CloudFront distribution: CloudFront distributions each have their own origin, aliases, and cache configuration, and the staging hostname must not share the production distribution configuration. `Portfolio/portfolio-s3.stage.yaml` creates a separate private S3 bucket for staging files. `Portfolio/cloudfront-distribution.stage.yaml` creates a separate origin access control, distribution, S3 bucket policy, and Route 53 alias for `stage.dvinay.in`. The staging templates use unique export names and do not modify or reuse the production S3 bucket or distribution.

The staging distribution imports the shared certificate ARN exported by the foundation certificate stack. Its `*.dvinay.in` certificate covers the one-label hostname `stage.dvinay.in`; deploy the certificate stack first if it has not already been deployed. The separate distribution is deployed after the staging bucket because it imports that stack's outputs.

CloudFront requires its ACM viewer certificate to be in `us-east-1`. CloudFormation exports can only be imported by stacks in the same account and region, so the shared certificate and staging stacks must be deployed in the same AWS account and in `us-east-1`; configure the `AWS Staging` environment's `AWS_REGION` accordingly.

## Deployment

Deployments are started manually with GitHub Actions `workflow_dispatch`:

- **Foundation Infrastructure Deployment** (`.github/workflows/foundation.yml`) deploys `Foundation/certificate.yaml`.
- **Portfolio Infrastructure Deployment** (`.github/workflows/portfolio.yml`) deploys the S3 stack, then the CloudFront/Route 53 stack.
- **Portfolio Staging Infrastructure Deployment** (`.github/workflows/portfolio-stage.yml`) deploys the staging S3 stack, then the staging CloudFront/Route 53 stack.

The foundation and production portfolio workflows check out `main`, use the `AWS Production` GitHub environment, obtain AWS credentials through GitHub OIDC by assuming the `ASSUME_ROLE_ARN` secret, and use the `AWS_REGION` environment variable. The staging workflow follows the same deployment model but uses the separate `AWS Staging` GitHub environment, with its own OIDC role and settings. The workflows pass stack names and other settings using repository environment variables and secrets. The workflow action creates or updates the named CloudFormation stack and allows empty changesets.

Deploy the foundation certificate before either portfolio distribution, because both import its exported certificate ARN. Each portfolio workflow preserves its S3-before-CloudFront order. Since the workflows explicitly check out `main`, changes on another branch are not what these workflows deploy; merge changes to `main` before triggering a deployment.

Configure the `AWS Production` environment with the values expected by the workflows:

| Kind | Name | Used for |
| --- | --- | --- |
| Secret | `ASSUME_ROLE_ARN` | AWS role assumed through OIDC. |
| Secret | `HOSTED_ZONE_ID` | Hosted zone for certificate DNS validation and the portfolio Route 53 record. |
| Secret | `CLOUDFRONT_HOSTEDZONE_ID` | CloudFront alias target hosted zone ID. |
| Variable | `AWS_REGION` | AWS region used by the deployment credentials and stacks. |
| Variable | `DOMAIN_CERTIFICATE_STACK_NAME` | Foundation certificate stack name and portfolio import reference. |
| Variable | `PORTFOLIO_S3_STACK_NAME` | Portfolio S3 stack name and CloudFront import reference. |
| Variable | `PORTFOLIO_CODE_BUCKET` | Suffix used to construct the S3 bucket name. |
| Variable | `PORTFOLIO_DISTRIBUTION_NAME` | Portfolio distribution origin identifier parameter. |

Configure the `AWS Staging` environment with an AWS role restricted to staging resource changes and the following settings:

| Kind | Name | Used for |
| --- | --- | --- |
| Secret | `ASSUME_ROLE_ARN` | Staging AWS role assumed through OIDC. |
| Secret | `HOSTED_ZONE_ID` | Hosted zone for the staging Route 53 record. |
| Secret | `CLOUDFRONT_HOSTEDZONE_ID` | CloudFront alias target hosted zone ID. |
| Variable | `AWS_REGION` | AWS region used by the deployment credentials and stacks. |
| Variable | `DOMAIN_CERTIFICATE_STACK_NAME` | Shared foundation certificate stack name and import reference. |
| Variable | `PORTFOLIO_STAGE_S3_STACK_NAME` | Staging S3 stack name and distribution import reference. |
| Variable | `PORTFOLIO_STAGE_CODE_BUCKET` | Suffix used to construct the staging S3 bucket name. |
| Variable | `PORTFOLIO_STAGE_DISTRIBUTION_NAME` | Staging distribution origin identifier parameter. |
| Variable | `PORTFOLIO_STAGE_CLOUDFRONT_STACK_NAME` | Staging CloudFront and Route 53 stack name. |

## Making infrastructure changes

1. Place each template in the folder matching its resource scope.
2. Update the associated workflow if the template, parameters, stack name, or deployment ordering changes.
3. Preserve and verify CloudFormation exports/imports and update all dependent stacks when a cross-stack contract changes.
4. Update this documentation and the root README whenever infrastructure code, workflow behavior, or repository layout changes. Documentation updates are mandatory for every code change.
5. Before deployment, review the CloudFormation change set and confirm the target AWS account, region, stack, and environment settings.
