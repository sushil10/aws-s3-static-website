# AWS S3 Static Website

This project demonstrates how to deploy a static website on **Amazon S3** with versioning and bucket policies.

## Features
- Static hosting with `index.html` and `error.html`
- Versioning enabled
- Public bucket policy for read-only access
- Rollback capability using object versions

## Steps
1. Create an S3 bucket (unique name).
2. Enable **versioning** under *Properties*.
3. Upload `index.html` and `error.html`.
4. Enable **Static Website Hosting** under *Properties*.
   - Index document: `index.html`
   - Error document: `error.html`
5. Attach the policy from `bucket-policy.json` (replace `YOUR_BUCKET_NAME`).
6. Access via the **website endpoint** in the console.

## Resume Bullet
> Deployed a static website on Amazon S3 with versioning and public-read bucket policies; configured static hosting and rollback using object versions; documented setup in GitHub.
