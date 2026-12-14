# EC2 Deployment and CI/CD Guide

The CI/CD workflow deploys to EC2 only after its security gate, tests, image scan, and artifact verification succeed.

## 1. Important Security Action

Do not commit credentials or keep them in repository files. Rotate any credentials that were committed or exposed:

- AWS_ACCESS_KEY and AWS_SECRET_ACCESS_KEY
- OPENAI_API_KEY

After rotation, keep real values only in GitHub Secrets and on the server .env file.

## 2. One-Time EC2 Setup

Connect to the instance:

```bash
ssh -i "RightRoute.pem" ubuntu@ec2-16-171-64-56.eu-north-1.compute.amazonaws.com
```

From your local machine, copy and run bootstrap script:

```bash
scp -i "RightRoute.pem" scripts/bootstrap-ec2.sh ubuntu@ec2-16-171-64-56.eu-north-1.compute.amazonaws.com:/tmp/bootstrap-ec2.sh
ssh -i "RightRoute.pem" ubuntu@ec2-16-171-64-56.eu-north-1.compute.amazonaws.com "bash /tmp/bootstrap-ec2.sh"
```

Open inbound security group rules for:

- Port 22 (SSH)
- Port 8001 (API)

## 3. Configure GitHub Secrets

In GitHub repo settings, add these secrets:

### Required for deployment target

- EC2_HOST = ec2-16-171-64-56.eu-north-1.compute.amazonaws.com
- EC2_USER = ubuntu
- EC2_SSH_KEY = full private key content from RightRoute.pem

### Required for app runtime

- AWS_REGION
- AWS_ACCESS_KEY
- AWS_SECRET_ACCESS_KEY
- OPENAI_API_KEY

### Optional

- AWS_S3_BUCKET
- PORT (defaults to 8001)

## 4. Production Security Gate

The workflow runs the following checks before it builds or deploys:

- Gitleaks scans Git history for exposed credentials.
- Bandit scans Python code for high-severity issues.
- pip-audit and Trivy check Python dependencies for known vulnerabilities.
- Trivy scans source and configuration for secrets and misconfiguration.
- ClamAV scans repository files for known malware signatures.
- Trivy scans the built production image for high and critical vulnerabilities and secrets.

Any failed check stops the build and deployment. The image is built once, scanned, checksummed, and verified on EC2. EC2 refuses an unknown or mismatched image architecture instead of rebuilding an unscanned image. The container runs as a non-root user, and the server `.env` file is written with owner-only permissions.

The workflow cannot protect itself from being removed in a direct push. In GitHub branch rules for `main`, require pull requests and the `Pre-deployment security gate` and `CI checks and image package` status checks. Disable force pushes and rule bypass so changes to the deployment workflow cannot skip the gate.

## 5. CI/CD Flow

Workflow file: `.github/workflows/ci-cd-ec2.yml`

Pull requests to `main` run the security gate and CI checks. A push to `main` deploys only after all checks pass:

1. Run the production security gate.
2. Install Python dependencies and run syntax, unit, and regression checks.
3. Build and scan the Docker image on the GitHub runner.
4. Export the image with a SHA-256 checksum.
5. Transfer the compose file and scanned image to EC2 over SCP.
6. Verify the checksum, load the image, and restart Docker Compose.
7. Run a health check on the API root endpoint.

This means EC2 does not need direct git access to your private repository.
It also avoids out-of-memory failures from building large Docker images on small EC2 instances.

## 6. Verify Deployment

After a successful workflow run:

- API root: http://<EC2_HOST>:8001/
- Swagger docs: http://<EC2_HOST>:8001/docs

## 7. Troubleshooting

If deployment fails:

- Check GitHub Actions logs for CI and SSH deploy steps
- On EC2, inspect container logs:

```bash
cd /opt/right-route-ocr
docker compose ps
docker compose logs --tail=200
```

If deployment fails at file sync, verify EC2_HOST, EC2_USER, and EC2_SSH_KEY secrets.
