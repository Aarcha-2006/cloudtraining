AWS S3 Photo Gallery and Secure Photo Upload

Project Overview

This project demonstrates how to build a photo gallery using Amazon Web Services (AWS). It allows visitors to view photos hosted in Amazon S3.

The project is being extended with a secure photo upload feature using AWS serverless services.

Technologies Used

- Amazon S3
- AWS Lambda
- Amazon API Gateway
- Python (Boto3)
- HTML
- CSS
- JavaScript

Architecture

1. Photos are stored in an Amazon S3 bucket.
2. The website displays photos using HTML and JavaScript.
3. AWS Lambda generates temporary presigned upload URLs.
4. API Gateway connects the website to Lambda.
5. Photos are uploaded directly to a private S3 bucket.

Security

- Private S3 upload bucket.
- Block Public Access enabled.
- Temporary presigned URLs.
- AWS credentials are not exposed in browser code.

Learning Outcomes

- Understanding Amazon S3.
- Learning serverless architecture.
- Working with AWS Lambda and API Gateway.
- Understanding presigned URLs and CORS.

Project: AWS Cloud Computing Practice
