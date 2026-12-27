# Cloud Storage Misconfiguration & Hardening (AWS S3)

A hands-on cloud security lab demonstrating the risks of publicly exposed object storage and the step-by-step remediation process using AWS S3 best practices. Built and tested locally using the **Floci AWS Emulator** and **AWS CLI**.

## Objectives
1. Deploy an intentionally insecure S3 bucket containing simulated sensitive data.
2. Validate unauthenticated external exposure.
3. Remediate the bucket with least-privilege policies, Block Public Access, encryption, versioning, and access logging.
4. Verify every control via AWS CLI and document the before/after security posture.

## Before vs. After Security Posture

| Security Control | Before (Insecure) | After (Hardened) |
| :--- | :--- | :--- |
| **Block Public Access** | Disabled | All 4 flags enabled (`BlockPublicAcls`, `IgnorePublicAcls`, `BlockPublicPolicy`, `RestrictPublicBuckets`) |
| **Bucket Policy** | None / Unprotected | `DenyInsecureTransport` (denies all `s3:*` where `aws:SecureTransport == false`) |
| **Encryption at Rest** | None | SSE-S3 (`AES256`) default encryption |
| **Versioning** | Disabled | Enabled |
| **Server Access Logging** | Disabled | Enabled → `corp-audit-logs-lab` (`s3-access-logs/`) |
| **Management-Plane Audit** | Unreviewed | Recorded in Floci UI **Activity** log |

## Project Structure

```text
cloud-storage-hardening/
├── README.md
├── policies/
│   ├── secure-policy.json
│   └── logging.json
├── sample-data/
│   ├── salaries.csv
│   └── customer_pii.csv
└── screenshots/
    ├── 01-before-exposed.png
    ├── 02-floci-storage-buckets.png
    ├── 03-cli-env-setup.png
    ├── 04-block-public-access-and-policy.png
    ├── 05-versioning-and-audit-bucket.png
    ├── 06-verify-public-access-block.png
    ├── 07-verify-policy-encryption-versioning.png
    └── 08-verify-server-access-logging.png
```

## Lab Walkthrough & Key Commands

### 1. Environment Setup (Windows PowerShell)
```powershell
\$env:AWS_ENDPOINT = "http://localhost:4566"
\$env:AWS_ACCESS_KEY_ID = "test"
\$env:AWS_SECRET_ACCESS_KEY = "test"
\$env:AWS_DEFAULT_REGION = "us-east-1"
```

### 2. Misconfiguration & Exposure ("Before")
- Created bucket `corp-confidential-data-lab` in Floci UI.
- Uploaded simulated sensitive files: `salaries.csv` and `customer_pii.csv`.
- Verified unauthenticated access by visiting:
  `http://localhost:4566/corp-confidential-data-lab/customer_pii.csv.txt`
- **Result:** All customer PII rows rendered directly in the browser (`200 OK`) with no authentication.

![Before Public Exposure](screenshots/01-before-exposed.png)

### 3. Hardening & Remediation ("After")

- **Block Public Access:**
  ```powershell
  aws --endpoint-url \$env:AWS_ENDPOINT s3api put-public-access-block `
    --bucket corp-confidential-data-lab `
    --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
  ```
- **Enforce TLS/HTTPS Only (`policies/secure-policy.json`):**
  ```powershell
  aws --endpoint-url \$env:AWS_ENDPOINT s3api put-bucket-policy `
    --bucket corp-confidential-data-lab `
    --policy file://policies/secure-policy.json
  ```
- **Default Encryption (AES-256):**
  ```powershell
  aws --endpoint-url \$env:AWS_ENDPOINT s3api put-bucket-encryption `
    --bucket corp-confidential-data-lab `
    --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
  ```
- **Versioning:**
  ```powershell
  aws --endpoint-url \$env:AWS_ENDPOINT s3api put-bucket-versioning `
    --bucket corp-confidential-data-lab `
    --versioning-configuration Status=Enabled
  ```
- **Server Access Logging (`policies/logging.json`):**
  ```powershell
  aws --endpoint-url $env:AWS_ENDPOINT s3 mb s3://corp-audit-logs-lab
  aws --endpoint-url $env:AWS_ENDPOINT s3api put-bucket-logging `
    --bucket corp-confidential-data-lab `
    --bucket-logging-status file://policies/logging.json
  ```

### 4. Verification
All five controls were verified using `aws s3api get-*` commands:
- `get-public-access-block` — All 4 flags set to `true`
- `get-bucket-policy` — `DenyInsecureTransport` policy attached
- `get-bucket-encryption` — `AES256` default encryption active
- `get-bucket-versioning` — `Status: "Enabled"`
- `get-bucket-logging` — Logging enabled to `corp-audit-logs-lab` (`s3-access-logs/`)

> **Local Emulator Note:** Floci persists and returns all S3 security configurations via the AWS API, while its local HTTP gateway (`http://localhost:4566`) does not enforce bucket policies or Block Public Access on direct browser GET requests. On production AWS S3, the exact same configuration returns `403 Forbidden (AccessDenied)`.

## Evidence & Screenshots

### Floci Storage Buckets
![Floci Storage Buckets](screenshots/02-floci-storage-buckets.png)

### CLI Setup & Hardening Execution
![CLI Env Setup](screenshots/03-cli-env-setup.png)
![Block Public Access and Policy](screenshots/04-block-public-access-and-policy.png)
![Versioning and Audit Bucket](screenshots/05-versioning-and-audit-bucket.png)

### Post-Hardening Verification
![Verify Block Public Access](screenshots/06-verify-public-access-block.png)
![Verify Policy, Encryption, and Versioning](screenshots/07-verify-policy-encryption-versioning.png)
![Verify Server Access Logging](screenshots/08-verify-server-access-logging.png)