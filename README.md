# level-4-week-5-assignment

A simple static site for deployment with AWS CloudFront.

## Files
- `index.html`: The main page of the static site.
- `LICENSE`: MIT License.
- `README.md`: This file.

## Deployment to CloudFront

1. Create an S3 bucket in AWS.
2. Enable static website hosting on the S3 bucket (set index.html as the index document).
3. Upload the `index.html` file to the S3 bucket.
4. Create a CloudFront distribution:
   - Origin: Your S3 bucket.
   - Set the default root object to `index.html`.
5. Update the CloudFront distribution's origin to point to the S3 static website endpoint.
6. Invalidate the CloudFront cache after uploading files.

For detailed steps, refer to AWS documentation.