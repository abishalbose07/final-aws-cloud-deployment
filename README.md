# Final AWS Cloud Deployment Project

## Architecture

```text
Users → API Gateway → Lambda → RDS (private subnet)
                 ↘ CloudWatch logs
Static website → S3 / CloudFront
IAM roles enforce least privilege
```

## AWS services used

1. **Amazon S3** — static frontend files.
2. **AWS Lambda + API Gateway** — serverless API.
3. **Amazon RDS** — managed relational database in private subnets.
4. **IAM** — roles and least-privilege permission policies.
5. **CloudWatch** — logs and monitoring.

## Security

- RDS is private; only Lambda/approved application security groups access it.
- Lambda receives a narrow execution role.
- Secrets are stored outside source code.
- CloudWatch is used for troubleshooting and alarm visibility.

## Deliverables to record yourself

- Short demo video showing the website/API working.
- AWS console screenshots with sensitive values hidden.
- A live link after you deploy the frontend.

LinkedIn post: “I completed my final AWS Cloud Deployment Project: a secure serverless architecture using S3, API Gateway, Lambda, RDS, IAM, and CloudWatch. #AWS #CloudArchitecture #Serverless #DevOps #CodomaxDigitalSolutions”
