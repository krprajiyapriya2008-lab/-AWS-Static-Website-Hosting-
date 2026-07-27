# AWS Static Website Hosting

Terraform project that provisions a static website on AWS: S3 (storage) →
CloudFront (CDN/HTTPS) → Route 53 (custom domain, optional) → ACM
(certificate, optional). Includes a sample site and a GitHub Actions
deploy pipeline.

## Structure

```
aws-static-site/
├── terraform/
│   ├── providers.tf          # AWS provider (+ us-east-1 alias for ACM)
│   ├── variables.tf          # All configurable inputs
│   ├── main.tf                # S3, CloudFront, ACM, Route 53
│   ├── outputs.tf             # Site URL, bucket name, nameservers, etc.
│   ├── github-oidc.tf         # Optional: IAM role for GitHub Actions (no static keys)
│   └── terraform.tfvars.example
├── site/
│   ├── index.html
│   ├── error.html
│   └── style.css
└── .github/workflows/deploy.yml
```

## 1. Deploy the infrastructure

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
# edit terraform.tfvars — set bucket_name, and domain settings if using one

terraform init
terraform plan
terraform apply
```

**Without a custom domain:** leave `use_custom_domain = false`. Your site
will be live at the `cloudfront_domain_name` output (a `*.cloudfront.net`
URL) within a few minutes.

**With a custom domain:** set `use_custom_domain = true` and fill in
`domain_name`. If your domain isn't already in Route 53, apply once, then
copy the `route53_name_servers` output to your registrar (GoDaddy,
Namecheap, etc.) and wait for propagation before the ACM cert can validate.

## 2. Upload the site content

The Terraform config creates the bucket but doesn't upload files (that's
what the CI/CD pipeline or a manual sync is for):

```bash
aws s3 sync ../site s3://<bucket_name> --delete
aws cloudfront create-invalidation --distribution-id <distribution_id> --paths "/*"
```

Both values are in `terraform output`.

## 3. Set up CI/CD (optional but recommended)

The workflow at `.github/workflows/deploy.yml` deploys automatically on
push to `main`, using OIDC federation instead of long-lived AWS keys.

**a. Create the IAM role:**
In `terraform.tfvars`, set:
```hcl
create_github_oidc_role = true
github_repo              = "your-username/your-repo-name"
```
Re-run `terraform apply`, then copy the `github_deploy_role_arn` output.

**b. Add GitHub repo secrets** (Settings → Secrets and variables → Actions):
| Secret | Value |
|---|---|
| `AWS_DEPLOY_ROLE_ARN` | the `github_deploy_role_arn` output |
| `AWS_REGION` | your `aws_region`, e.g. `us-east-1` |
| `S3_BUCKET_NAME` | your `bucket_name` |
| `CLOUDFRONT_DISTRIBUTION_ID` | the `cloudfront_distribution_id` output |

From then on, any push touching `site/**` on `main` auto-deploys.

## Notes on the design choices

- **S3 bucket is private.** CloudFront reads it via Origin Access Control
  (OAC), not a public bucket policy — safer than the classic "public
  website bucket" tutorial pattern.
- **ACM cert is always in us-east-1**, even if your bucket/other resources
  are elsewhere — this is a hard CloudFront requirement, not a choice.
- **No long-lived AWS keys in CI.** The GitHub Actions role uses OIDC
  federation, scoped to `refs/heads/main` on your specific repo.
- **Cache invalidation is manual/CI-triggered**, not automatic — CloudFront
  caches for up to 1 hour (`default_ttl`) unless you invalidate after a
  deploy, which the pipeline does for you.

## Common pitfalls this avoids

| Pitfall | How this project avoids it |
|---|---|
| Public S3 bucket with world-writable policy | Bucket is private; only CloudFront (via OAC) can read it |
| ACM cert requested in the wrong region | Hardcoded `us-east-1` provider alias for the cert resource |
| Stale content after deploy | CI pipeline invalidates CloudFront cache on every push |
| Long-lived CI credentials | OIDC role assumption, no stored AWS access keys |

## Tearing it down

```bash
aws s3 rm s3://<bucket_name> --recursive   # empty the bucket first
terraform destroy
```
