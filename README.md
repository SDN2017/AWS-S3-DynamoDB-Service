# S3 Upload Download App

A Spring Boot application for uploading and downloading files to Amazon S3, with a DynamoDB-backed `Product` CRUD API.

## Overview

- Java 17
- Spring Boot 3.5.13
- AWS SDK v2 for S3 and DynamoDB
- Uses AWS S3 for file storage and DynamoDB Enhanced Client for product persistence
- Exposes REST endpoints for file upload/download and product management

## Features

- `POST /upload` to upload a file to S3
- `GET /download/{filename}` to download a file from S3
- `POST /products` to create a DynamoDB-backed product
- `GET /products/{id}` to read a product
- `GET /products` to list all products
- `PUT /products` to update a product
- `DELETE /products/{id}` to delete a product

## Prerequisites

- Java 17 or later
- Maven (or use the bundled Maven wrapper)
- AWS credentials with access to S3 and DynamoDB
- An existing S3 bucket
- An existing DynamoDB table named `Product`

## Configuration

Application configuration is controlled through Spring profiles:

- `dev` profile: uses `DefaultCredentialsProvider` for AWS credentials
- `local` profile: uses static AWS credentials from properties

The default profile is set in `src/main/resources/application.properties`:

```properties
spring.application.name=s3-upload-download-app
server.port=8089
spring.profiles.active=dev
```

### Required properties

- `aws.bucket.name` — S3 bucket name
- `cloud.aws.region.static` — AWS region
- `cloud.aws.credentials.access-key` — AWS access key (local only)
- `cloud.aws.credentials.secret-key` — AWS secret key (local only)

> Note: Do not commit real AWS credentials. Replace any hard-coded credentials in `application-local.properties` with environment-specific values or secure secrets management.

## Build

From the project root:

```bash
./mvnw clean package
```

## Run

### Using the default `dev` profile

```bash
./mvnw spring-boot:run
```

### Using the `local` profile

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

### Run the packaged jar

```bash
java -jar target/s3-upload-download-app-0.0.1-SNAPSHOT.jar
```

## API Endpoints

### File storage

- `POST /upload`
  - Form field: `file`
  - Uploads a file to the configured S3 bucket

- `GET /download/{filename}`
  - Downloads a file by key from the S3 bucket

### Products

- `POST /products`
  - Creates a product
  - Example JSON:
    ```json
    {
      "id": "123",
      "name": "Example Product",
      "price": 29.99
    }
    ```

- `GET /products/{id}`
  - Retrieves a product by ID

- `GET /products`
  - Retrieves all products

- `PUT /products`
  - Updates an existing product

- `DELETE /products/{id}`
  - Deletes a product by ID

## Notes

- The app listens on port `8089` by default.
- The DynamoDB table is created externally and must be named `Product`.
- The `Product` model uses `id` as the DynamoDB partition key.
- The `local` profile is useful for local testing with hard-coded AWS credentials, while `dev` uses the default provider chain.

## Troubleshooting

- Ensure AWS credentials are valid and have permissions for S3 and DynamoDB.
- Verify the configured S3 bucket exists and is accessible in the configured region.
- Verify the DynamoDB table `Product` exists with `id` as the partition key.
# AWS-S3-DynamoDB-Service
