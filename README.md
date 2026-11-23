# pdf-genie

<p align="center"><img src="assets/banner.png" alt="pdf-genie" width="720"></p>

`pdf-genie` is a Docker-packaged AWS Lambda function (Node.js 16) that downloads a document from a URL, converts it to PDF using headless LibreOffice, extracts PDF metadata and a 1280px JPEG thumbnail with Poppler (`pdfinfo` and `pdftocairo`), and uploads the results to S3. It builds on [javidlakha/unofunction](https://github.com/javidlakha/unofunction).

## Status and limitations

- Target format: only `"pdf"` is enabled in `handler.js`. Passing any other `convert_to` value returns HTTP 400.
- Thumbnail generation: `pdftocairo` runs with `-singlefile -scale-to 1280`, so only a single JPEG thumbnail is generated per document rather than one image per page.
- PDF inputs: if `media_url` already contains `.pdf`, LibreOffice conversion and PDF re-upload are skipped (`pdfLink` returns the original `media_url`), while metadata extraction and JPEG thumbnail upload still run.
- Authentication: every invocation expects an API Gateway event with `headers.Authorization` set to `Bearer <JWT>`. The verified JWT payload must contain `companyId`, which is used as the S3 key prefix.
- Password-protected files: detected from LibreOffice `stderr` (`source file could not be loaded`) and aborted without retrying.
- S3 URLs: `IMAGE_CLOUD_URL` is read in `config.js` but not used; returned URLs point directly to `https://<IMAGE_BUCKET_NAME>.s3.amazonaws.com/<companyId>/<key>`.

## Request and response

The handler expects an AWS API Gateway proxy event where `body` is a JSON-encoded string:

```json
{
  "headers": {
    "Authorization": "Bearer <JWT_TOKEN>"
  },
  "body": "{\"media_url\":\"https://example.com/sample.pptx\",\"convert_to\":\"pdf\",\"num_attempts\":3}"
}
```

Body fields:
- `media_url` (required): public URL of the source document.
- `convert_to` (optional, default `"pdf"`): target format. Currently only `"pdf"` is supported.
- `num_attempts` (optional, default `DEFAULT_ATTEMPTS` or `3`): retry count for LibreOffice cold-start failures.

Response (`200 OK` body):

```json
{
  "metaData": {
    "title": "Sample",
    "pages": "10"
  },
  "pdfLink": [
    "https://my-bucket.s3.amazonaws.com/company-123/1680000000000-abc123.pdf"
  ],
  "imageLinks": [
    "https://my-bucket.s3.amazonaws.com/company-123/1680000000000-def456.jpg"
  ]
}
```

## Environment variables

| Variable | Required | Description |
| --- | --- | --- |
| `JWT_SECRET` | Yes | Secret key used to verify the Bearer JWT (`companyId` required in payload). |
| `REGION` | Yes | AWS region for the S3 client. |
| `awsAccessKey` | Yes | AWS access key ID with S3 write permissions. |
| `awsSecretKey` | Yes | AWS secret access key. |
| `IMAGE_BUCKET_NAME` | Yes | S3 bucket where converted PDFs and thumbnails are uploaded. |
| `DEFAULT_ATTEMPTS` | No | Default conversion retry attempts (defaults to `3`). |
| `IMAGE_CLOUD_URL` | No | Defined in `config.js`, currently unused. |
| `LIBREOFFICE_PATH` | Set in image | `/opt/libreoffice/program/soffice.bin` |
| `PDF_CAIRO_PATH` | Set in image | `/usr/bin` |

## Run locally

Requires [Docker](https://www.docker.com/).

1. Build the image:

```bash
docker build -t pdf-genie:latest .
```

2. Run the container on x86_64:

```bash
docker run -p 9000:8080 \
  -e JWT_SECRET=your-secret \
  -e REGION=us-east-1 \
  -e awsAccessKey=your-key \
  -e awsSecretKey=your-secret-key \
  -e IMAGE_BUCKET_NAME=your-bucket \
  pdf-genie:latest
```

On Apple Silicon (M1/M2), add `--platform linux/amd64`:

```bash
docker run --platform linux/amd64 -p 9000:8080 \
  -e JWT_SECRET=your-secret \
  -e REGION=us-east-1 \
  -e awsAccessKey=your-key \
  -e awsSecretKey=your-secret-key \
  -e IMAGE_BUCKET_NAME=your-bucket \
  pdf-genie:latest
```

3. Invoke the local Lambda endpoint:

```bash
curl -XPOST "http://localhost:9000/2015-03-31/functions/function/invocations" \
  -d '{"headers":{"Authorization":"Bearer <JWT_TOKEN>"},"body":"{\"media_url\":\"https://example.com/sample.docx\"}"}'
```

See the [AWS Lambda container image testing docs](https://docs.aws.amazon.com/lambda/latest/dg/images-test.html) for details.

## Self-hosting

`pdf-genie` runs in your own AWS account as an `x86_64` Lambda container image backed by an S3 bucket.

1. **Create an S3 bucket and IAM access keys.**
   The function authenticates to S3 using the `awsAccessKey` and `awsSecretKey` environment variables rather than the Lambda execution role. Create a bucket and an IAM user (or access key pair) with `s3:PutObject` permission on `arn:aws:s3:::<YOUR_BUCKET>/*`:

   ```bash
   aws s3api create-bucket \
     --bucket <YOUR_BUCKET> \
     --region <AWS_REGION>
   ```

2. **Create an ECR repository, build, and push the image.**
   Create a repository in Amazon ECR (you can also view the push commands in the ECR console under **View push commands**):

   ![Screenshot of View push commands on AWS ECR repo page](assets/ecr-push-commands.png "View push commands")

   Build the `linux/amd64` image and push it to ECR:

   ```bash
   aws ecr create-repository --repository-name pdf-genie --region <AWS_REGION>

   aws ecr get-login-password --region <AWS_REGION> | \
     docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com

   docker build --platform linux/amd64 -t pdf-genie:latest .
   docker tag pdf-genie:latest <AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/pdf-genie:latest
   docker push <AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/pdf-genie:latest
   ```

3. **Create the Lambda function from the container image.**
   In the AWS Lambda console, choose **Create function**, select **Container image**, pick the pushed ECR image URI, and set the architecture to `x86_64`.

   ![Screenshot of Create Container Image Lambda Function](assets/lambda-container-image.png "Create container image lambda function")

   Configure these environment variables on the function:

   ```text
   JWT_SECRET=<YOUR_JWT_SECRET>
   REGION=<AWS_REGION>
   awsAccessKey=<YOUR_IAM_ACCESS_KEY_ID>
   awsSecretKey=<YOUR_IAM_SECRET_ACCESS_KEY>
   IMAGE_BUCKET_NAME=<YOUR_BUCKET>
   DEFAULT_ATTEMPTS=3
   ```

4. **Raise memory and timeout above the Lambda defaults.**
   The default Lambda settings (128 MB memory, 3-second timeout) are too small for headless LibreOffice and Poppler. Raising both is required; as a suggested starting point (not a hard requirement), start with 1024 MB to 2048 MB of memory and a 30- to 60-second timeout, then adjust for your document sizes.

5. **Attach API Gateway or a Lambda Function URL.**
   Expose the function using an API Gateway proxy integration or a Lambda Function URL so that incoming HTTP requests pass `headers.Authorization` and a JSON-encoded `body` string directly to `handler.handler`.

6. **Issue caller JWTs containing `companyId`.**
   Sign tokens with `JWT_SECRET` and include a `companyId` field in the payload (`handler.js` rejects tokens without `companyId` with HTTP 401 and uses that value as the S3 key prefix):

   ```js
   const jwt = require("jsonwebtoken");
   const token = jwt.sign({ companyId: "company-123" }, process.env.JWT_SECRET, {
     expiresIn: "1h",
   });
   ```

### Before you expose it

- **JWT secret and SSRF surface:** `handler.js` downloads whatever URL is passed in `media_url` with no host allowlist. Use a strong `JWT_SECRET` and only issue tokens to trusted callers.
- **Explicit AWS keys:** The S3 client reads `awsAccessKey` and `awsSecretKey` from environment variables instead of the Lambda execution role. Scope that IAM user to `s3:PutObject` on `IMAGE_BUCKET_NAME` only.
- **S3 object readability:** Returned links use `https://<IMAGE_BUCKET_NAME>.s3.amazonaws.com/<companyId>/<key>` and `IMAGE_CLOUD_URL` is currently unused. Configure your bucket policy or downstream service according to how callers need to read the uploaded files.
- **Wildcard CORS headers:** Responses hardcode `Access-Control-Allow-Origin: *` alongside `Access-Control-Allow-Credentials: true`. Restrict origins at API Gateway or edit `handler.js` if you call this endpoint directly from a browser.

## Credits and license

Based on [javidlakha/unofunction](https://github.com/javidlakha/unofunction).

License: MIT
