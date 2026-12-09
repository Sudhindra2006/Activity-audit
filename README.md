# EXPERIMENT 4: Asset-Oriented Risk Assessment of Storage Assets in AWS and Azure

## Objective

To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, and assess their likelihood, impact, and overall risk level.

## 1. Software / Cloud Services Required

- AWS Account
- Microsoft Azure Account
- Web Browser
- Internet Connection

### Cloud Services Used

| Cloud Platform | Storage Service |
|---|---|
| AWS | Amazon S3 |
| Microsoft Azure | Azure Blob Storage |

---

# PART A — AWS S3 STORAGE ASSESSMENT

## Step 1: Login to AWS

1. Open the [AWS Management Console](https://console.aws.amazon.com/).
2. Sign in using your AWS account.
3. Search for **S3**.
4. Select **Amazon S3**.

## Step 2: Select the S3 Bucket

1. Click **Buckets**.
2. Select the S3 bucket created in the previous experiment.
3. Record the following details:

   - Bucket name
   - AWS Region
   - Number and type of objects

**Screenshot:** S3 Bucket Overview
<img width="1917" height="1047" alt="Screenshot 2026-12-09 142952" src="https://github.com/user-attachments/assets/e702c0c1-0062-4af6-ac8e-663106c1a255" />





## Step 3: Check Block Public Access

1. Open the selected S3 bucket.
2. Navigate to the **Permissions** tab.
3. Locate **Block public access (bucket settings)**.
4. Check the **Block all public access** setting.

### Record

| Configuration | Assessment |
|---|---|
| ON | Secure configuration against public access |
| OFF | Potential public-access risk; requires further investigation |

**Screenshot:** Block Public Access Settings

<img width="1917" height="1047" alt="Screenshot 2026-12-09 143010" src="https://github.com/user-attachments/assets/263e84e7-9a21-41d3-af03-877833376134" />




## Step 4: Check Bucket Versioning

1. Select the **Properties** tab.
2. Locate **Bucket Versioning**.
3. Record its current status:

   - Enabled
   - Disabled

### Security Purpose

Versioning helps recover previous versions of objects after accidental deletion or modification.

**Screenshot:** Bucket Versioning

<img width="1917" height="936" alt="Screenshot 2026-12-09 143025" src="https://github.com/user-attachments/assets/d8a7eecf-ea32-43ec-975f-10a4de627ad2" />




## Step 5: Check Default Encryption

1. Stay in the **Properties** tab.
2. Locate **Default encryption**.
3. Record the encryption type.

### Possible Configurations

- SSE-S3
- SSE-KMS
- DSSE-KMS

### Security Purpose

Encryption protects stored data from unauthorized disclosure.

**Screenshot:** Default Encryption

<img width="1917" height="1040" alt="Screenshot 2026-12-09 143049" src="https://github.com/user-attachments/assets/3a2ef677-3578-421a-89cc-8b936c74f7b3" />



## Step 6: Check Bucket Policy

1. Navigate to the **Permissions** tab.
2. Locate the **Bucket policy** section.
3. Check whether a bucket policy exists.

### Record

- Policy exists
- No policy

> **Note:** A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

**Screenshot:** Bucket Policy Section

<img width="1917" height="1051" alt="Screenshot 2026-12-09 143258" src="https://github.com/user-attachments/assets/aa4f4f77-19d3-4978-9353-6082de1c5ffb" />



## Step 7: Check Object Ownership and ACL

1. In the **Permissions** tab, locate **Object Ownership**.
2. Record the current configuration.

### Common Secure Configuration: Bucket Owner Enforced

This configuration means:

- ACLs are disabled.
- Objects are owned by the bucket owner.
- Access is controlled using policies.

**Screenshot:** Object Ownership
<img width="1917" height="1050" alt="Screenshot 2026-12-09 143330" src="https://github.com/user-attachments/assets/14058556-5a17-4ec7-a552-a2d1930ee55b" />



## Step 8: Check Server Access Logging

1. Navigate to the **Properties** tab.
2. Locate **Server access logging**.
3. Record whether it is:

   - Enabled
   - Disabled

### Security Purpose

Logging helps investigate suspicious or unauthorized access to the bucket.

**Screenshot:** Server Access Logging

<img width="1531" height="223" alt="Screenshot 2026-12-09 143357" src="https://github.com/user-attachments/assets/5aa87834-6576-40c8-9a7c-82c4d3d46df9" />


---

## Conclusion

The experiment demonstrates how asset-oriented risk assessment can be performed on cloud storage services. By examining AWS S3 configurations and identifying potential vulnerabilities, security risks can be evaluated based on their likelihood and impact.

Implementing appropriate security controls, such as access restrictions, encryption, versioning, and logging, helps protect cloud storage assets against unauthorized access, data loss, and other security threats.
