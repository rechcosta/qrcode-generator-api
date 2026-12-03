# QR Code Generator API

REST API that turns any text or URL into a QR Code image, stores it on **AWS S3**, and returns a public link to it. Runs in Docker with a single command.

<a href="https://img.shields.io/badge/Java-21-0D1117?style=for-the-badge&logo=openjdk&logoColor=F89820&labelColor=0D1117#gh-dark-mode-only"><img src="https://img.shields.io/badge/Java-21-0D1117?style=for-the-badge&logo=openjdk&logoColor=F89820&labelColor=0D1117" alt="Java"></a><a href="https://img.shields.io/badge/Java-21-FFFFFF?style=for-the-badge&logo=openjdk&logoColor=E76F00&labelColor=FFFFFF#gh-light-mode-only"><img src="https://img.shields.io/badge/Java-21-FFFFFF?style=for-the-badge&logo=openjdk&logoColor=E76F00&labelColor=FFFFFF" alt="Java"></a>
<a href="https://img.shields.io/badge/Spring_Boot-3.5.13-0D1117?style=for-the-badge&logo=springboot&logoColor=6DB33F&labelColor=0D1117#gh-dark-mode-only"><img src="https://img.shields.io/badge/Spring_Boot-3.5.13-0D1117?style=for-the-badge&logo=springboot&logoColor=6DB33F&labelColor=0D1117" alt="Spring Boot"></a><a href="https://img.shields.io/badge/Spring_Boot-3.5.13-FFFFFF?style=for-the-badge&logo=springboot&logoColor=6DB33F&labelColor=FFFFFF#gh-light-mode-only"><img src="https://img.shields.io/badge/Spring_Boot-3.5.13-FFFFFF?style=for-the-badge&logo=springboot&logoColor=6DB33F&labelColor=FFFFFF" alt="Spring Boot"></a>
<a href="https://img.shields.io/badge/AWS_S3-Storage-0D1117?style=for-the-badge&logo=amazons3&logoColor=569A31&labelColor=0D1117#gh-dark-mode-only"><img src="https://img.shields.io/badge/AWS_S3-Storage-0D1117?style=for-the-badge&logo=amazons3&logoColor=569A31&labelColor=0D1117" alt="AWS S3"></a><a href="https://img.shields.io/badge/AWS_S3-Storage-FFFFFF?style=for-the-badge&logo=amazons3&logoColor=569A31&labelColor=FFFFFF#gh-light-mode-only"><img src="https://img.shields.io/badge/AWS_S3-Storage-FFFFFF?style=for-the-badge&logo=amazons3&logoColor=569A31&labelColor=FFFFFF" alt="AWS S3"></a>
<a href="https://img.shields.io/badge/Docker-Containerized-0D1117?style=for-the-badge&logo=docker&logoColor=2496ED&labelColor=0D1117#gh-dark-mode-only"><img src="https://img.shields.io/badge/Docker-Containerized-0D1117?style=for-the-badge&logo=docker&logoColor=2496ED&labelColor=0D1117" alt="Docker"></a><a href="https://img.shields.io/badge/Docker-Containerized-FFFFFF?style=for-the-badge&logo=docker&logoColor=2496ED&labelColor=FFFFFF#gh-light-mode-only"><img src="https://img.shields.io/badge/Docker-Containerized-FFFFFF?style=for-the-badge&logo=docker&logoColor=2496ED&labelColor=FFFFFF" alt="Docker"></a>
<a href="https://img.shields.io/badge/Maven-3.9+-0D1117?style=for-the-badge&logo=apachemaven&logoColor=C71A36&labelColor=0D1117#gh-dark-mode-only"><img src="https://img.shields.io/badge/Maven-3.9+-0D1117?style=for-the-badge&logo=apachemaven&logoColor=C71A36&labelColor=0D1117" alt="Maven"></a><a href="https://img.shields.io/badge/Maven-3.9+-FFFFFF?style=for-the-badge&logo=apachemaven&logoColor=C71A36&labelColor=FFFFFF#gh-light-mode-only"><img src="https://img.shields.io/badge/Maven-3.9+-FFFFFF?style=for-the-badge&logo=apachemaven&logoColor=C71A36&labelColor=FFFFFF" alt="Maven"></a>

---

## What this API does

You send a piece of text. You get back a URL pointing to a PNG image of that text encoded as a QR Code.

The image is **not** returned in the response body. It is uploaded to an S3 bucket first, and only the public link comes back. This is deliberate: a link can be pasted into an email, embedded in a web page, or printed, and it keeps working even when this API is offline. Returning raw bytes would tie every future use of the image to the API being up.

---

## How it works

```
1.  Client                POST /qrcode  { "text": "https://example.com" }
                                 │
                                 ▼
2.  QrCodeController      Reads the JSON body into a QrCodeGenerateRequest record
                          and hands the raw string to the service layer.
                                 │
                                 ▼
3.  QrCodeGeneratorService  Asks ZXing to encode the string into a 200x200
                            bit matrix, then renders that matrix as PNG bytes
                            in memory — nothing is ever written to local disk.
                                 │
                                 ▼
4.  StoragePort            The service does not know what S3 is. It only knows
    (interface)            an interface with one method: uploadFile(...).
                                 │
                                 ▼
5.  S3StorageAdapter       The concrete implementation. Generates a random UUID
                           as the object key, uploads the PNG through the AWS
                           SDK v2, and builds the public URL of the object.
                                 │
                                 ▼
6.  Client                200 OK  { "url": "https://bucket.s3.region.amazonaws.com/..." }
```

### Why the `StoragePort` interface exists

The service layer depends on an **abstraction**, not on Amazon. `QrCodeGeneratorService` imports `StoragePort` and never imports a single AWS class.

That means swapping S3 for Google Cloud Storage, MinIO, Azure Blob, or even the local filesystem is one new class implementing the same interface — the generation logic stays untouched. It also makes the service testable without any network access: a fake implementation of `StoragePort` is enough to unit-test QR Code generation.

This is the ports-and-adapters idea applied at a small scale: `ports/` holds what the application *needs*, `infrastructure/` holds *how* a specific vendor provides it.

---

## Stack

| | Technology | Version | Role in this project |
|---|---|---|---|
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="24"/> | **Java** | 21 | Base language — records are used for the request/response DTOs |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg" width="24"/> | **Spring Boot** | 3.5.13 | Dependency injection, embedded server, configuration binding |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg" width="24"/> | **Spring Web** | — | Exposes the REST endpoint and handles JSON serialization |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/google/google-original.svg" width="24"/> | **Google ZXing** | 3.5.2 | Encodes the text into a QR Code matrix and renders it as PNG |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-plain-wordmark.svg" width="24"/> | **AWS SDK for Java v2** | 2.24.12 | Uploads the generated image to an S3 bucket |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="24"/> | **Docker** | 24+ | Multi-stage build and isolated execution |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/maven/maven-original.svg" width="24"/> | **Maven** | 3.9+ | Build lifecycle and dependency management |

---

## Project structure

```
src/main/java/com/rechcosta/qrcode/generator/
├── controller/
│   └── QrCodeController.java          Receives POST /qrcode, delegates, maps the result to HTTP
├── dto/
│   ├── QrCodeGenerateRequest.java     Incoming payload:  { "text": "..." }
│   └── QrCodeGenerateResponse.java    Outgoing payload:  { "url": "..." }
├── service/
│   └── QrCodeGeneratorService.java    Business logic: encode with ZXing, delegate the upload
├── ports/
│   └── StoragePort.java               Storage contract the service depends on
├── infrastructure/
│   └── S3StorageAdapter.java          AWS S3 implementation of that contract
└── Application.java                   Spring Boot entry point
```

The dependency direction is always inward: `controller → service → port`. Infrastructure plugs into the port from the outside, so no business class ever depends on a vendor SDK.

---

## Prerequisites

- Docker and Docker Compose installed
- An AWS account with an **S3 bucket already created**
- The bucket configured so that **objects are publicly readable** (public writes must stay blocked)
- An IAM credential pair with the `s3:PutObject` permission on that bucket

---

## Configuration

Create a `.env` file at the project root. It is already listed in `.gitignore` and **must never be committed**:

```env
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=us-east-1
AWS_BUCKET_NAME=your-bucket-name
```

Credentials are read by the AWS SDK straight from the environment — nothing is hardcoded anywhere in the source. `AWS_REGION` and `AWS_BUCKET_NAME` are injected into Spring through `application.properties`.

---

## Running with Docker

```bash
docker compose up --build
```

The API becomes available at `http://localhost:8080`.

The `docker-compose.yml` used by that command:

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    env_file:
      - .env
```

`env_file` passes the variables into the running container at startup, which is why credentials never need to be baked into the image itself.

### Running without Docker

```bash
export $(cat .env | xargs)
./mvnw spring-boot:run
```

---

## API reference

### `POST /qrcode`

**Request**

| Field | Type | Description |
|---|---|---|
| `text` | string | Any string — a URL, plain text, structured data |

```json
{
  "text": "https://github.com/rechcosta"
}
```

**Response — `200 OK`**

```json
{
  "url": "https://your-bucket.s3.us-east-1.amazonaws.com/f47ac10b-58cc-4372-a567-0e02b2c3d479"
}
```

The URL points directly at the PNG stored on S3 and opens in any browser.

**Response — `500 Internal Server Error`**

Returned when QR Code generation or the S3 upload fails — invalid credentials, a bucket that does not exist, or a network failure reaching AWS.

### Quick test with cURL

```bash
curl -X POST http://localhost:8080/qrcode \
  -H "Content-Type: application/json" \
  -d '{"text":"https://github.com/rechcosta"}'
```

---

## Security notes

- AWS credentials live only in the environment, never in the source and never in an image layer
- `.env` is git-ignored
- The bucket grants **public read on objects only**; public write stays disabled
- Uploads happen exclusively through an IAM credential scoped to the single permission the app needs: `s3:PutObject`
