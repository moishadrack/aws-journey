# Projects

Each project gets its own GitHub repo (or a folder here). Recommended structure for every project:

```
project-name/
├── README.md          # what it does, architecture, how to deploy, cost estimate
├── architecture.md    # or a mermaid/diagram in the README
├── src/               # code (Lambda functions, website files, etc.)
├── infrastructure/    # CloudFormation or Terraform templates
├── scripts/           # deployment scripts (AWS CLI)
└── docs/              # screenshots, lessons learned
```

## Planned projects

| # | Project | AWS services | IT Support link | Status |
|---|---|---|---|---|
| 1 | Static website hosting | S3, CloudFront, Route 53 | File shares / DNS | |
| 2 | Dynamic web app | EC2, RDS, ELB, Auto Scaling | Servers, patching, capacity | |
| 3 | Help desk ticketing dashboard | Lambda, API Gateway, DynamoDB | Ticketing / SLAs | |
| 4 | Log monitoring & alerting | CloudWatch, S3, EventBridge, SNS | "Check the logs" at scale | |
| 5 | Serverless web app with login | Amplify, Cognito | User accounts / access control | |

## Guidelines

- Every project README must have: what it does, architecture, how to deploy, cost estimate.
- Keep the infrastructure reproducible with CloudFormation or Terraform - not just screenshots.
- Add a GitHub Actions CI/CD workflow to at least one project.
- Screenshots from temporary lab environments go in `docs/` so the project is still understandable later.
